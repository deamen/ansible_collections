---
title: "deamen.patching design"
status: implemented
date: 2026-12-06
decisions: []
---

# deamen.patching design

## Summary

`deamen.patching` patches RHEL 9/10 and Fedora 41+ hosts with dnf or dnf5 in a fixed sequence of phases, reboots when needed, checks the host afterwards and records a run summary for every host, including hosts that fail. Service-specific work plugs in through profiles and hooks, so the collection stays generic. Rolling order across hosts is left to the playbook; [`examples/patch_hosts.yml`](../examples/patch_hosts.yml) shows the recommended pattern.

This document explains how the parts fit together and why. For usage and variables, see the [collection README](../README.md) and the role READMEs, which this document links to instead of repeating.

## Context and goals

Patching a fleet by hand, or with a bare `dnf update` and `reboot`, leaves gaps: services stopped and never started again, hosts rebooted into an old kernel, failures discovered hours later, and no record of what changed.

Goals:

- Patch one host safely: check it before changing anything, update, reboot only when needed, and confirm it came back healthy.
- Always leave a record: a summary per host, whatever the outcome, and a fleet report per run.
- Let each site add its own service steps (drain, failover, version locks, monitoring downtime) without forking the collection.
- Make a failed run recoverable: service steps get a chance to undo their changes even when the update fails.

Non-goals:

- Coordinating hosts with each other. Batch sizes, ordering, canaries and when to stop belong to the playbook.
- Managing repositories, subscriptions or mirrors.
- Debian, Ubuntu or other package managers. The role fails before any change on them.
- Check mode. Report-only mode replaces it.

## Quality goals and constraints

In priority order:

1. **Safety.** Fail before changing anything when the host is not fit to patch: free space, a running package transaction, a broken rpm database, or an unsupported platform.
2. **Recoverability.** Extension cleanup runs after a failed update; the summary is written after any failure.
3. **Observability.** Every host ends with a `patching_summary` that names its status and, on failure, the step that failed.
4. **Predictability.** The phase order is fixed. Profiles and hooks add work inside phases but cannot reorder them.
5. **Genericity.** No site-specific logic in the collection: profiles, hooks and variables carry it.

Constraints: plain Ansible with `ansible.builtin` only, no agents on managed hosts, and no collection dependencies (`dependencies: {}` in `galaxy.yml`).

## Proposed design

### System context

```mermaid
flowchart LR
    op([Operator]) -->|runs playbook| ctl[Ansible controller]
    ctl -->|SSH, become| host[Managed hosts<br/>RHEL 9/10, Fedora 41+]
    host -->|dnf / dnf5| repo[(Package repositories)]
    ctl -->|profile tasks via delegate_to| svc[Load balancers, cluster leaders,<br/>monitoring hosts]
    ctl -->|writes| rep[(Summaries and fleet report<br/>on the controller)]
```

The collection runs entirely from the controller. Profiles may delegate tasks to other systems; the collection itself only talks to the managed hosts.

### Building blocks

| Component | Responsibility |
|---|---|
| [`install_system_updates`](../roles/install_system_updates/README.md) | Patch the hosts of the current play batch: the phases, reboot, checks and the per-host summary |
| [`patching_fleet_report`](../roles/patching_fleet_report/README.md) | Run on `localhost` after all patching plays; aggregate every host's `patching_summary` into counts, a table and report files |
| [`patching_profile_example`](../roles/patching_profile_example/README.md) | Starter profile that documents the profile contract; copied into site collections, not run in production |
| Profiles (site-owned roles) | All patching steps for one service, one task file per phase; listed in `patching_profiles` |
| Hooks (site-owned task files) | Quick one-off steps per phase; listed in `patching_<phase>_hooks` |
| Playbook (site-owned) | Rolling order: `serial`, `order`, canary, cluster ordering, stop-on-first-failure, final report play |

The split between the role and the playbook is deliberate: one role invocation cannot see or control other batches, so fleet-level policy lives where Ansible can express it, in plays.

### Key flows

#### One host

```mermaid
flowchart TD
    start([include_role]) --> skip{patching_skip?}
    skip -->|yes| sumskip[summary: skipped] --> endh([end_host])
    skip -->|no| plat[platform] --> pre[preflight] --> exc[excludes]
    exc --> ro{report-only?}
    ro -->|yes| rep[list pending updates] --> sumro[summary: report_only] --> endh
    ro -->|no| pu[pre_update] --> dl[download] --> up[update]
    up --> po[post_update] --> rb[reboot] --> pr[post_reboot and checks]
    pr --> sum[summary]
```

The phases are steps of one `block` in [`tasks/main.yml`](../roles/install_system_updates/tasks/main.yml), with a `rescue` that records the failed step and an `always` that writes the summary. Before each step the role sets `patching_step`, so the rescue knows where it failed without inspecting task results.

Extension steps (`excludes`, `pre_update`, `post_update`, `post_reboot`) go through [`run_extensions.yml`](../roles/install_system_updates/tasks/run_extensions.yml): profiles first, in `patching_profiles` order, then hooks, in list order. The `excludes` phase calls profiles only, before anything changes, so a profile can hold packages back for the whole run.

#### Failed update

The download and install sit in their own `block` in [`tasks/update.yml`](../roles/install_system_updates/tasks/update.yml). Its `rescue` sets `patching_update_failed`, runs the `post_update` and `post_reboot` extensions so they can undo `pre_update` changes (start a stopped service, remove a version lock), and then fails. The outer rescue records the step and the `always` writes the summary. Failures before `pre_update` need no cleanup, because no extension has changed anything yet.

#### Fleet run

[`examples/patch_hosts.yml`](../examples/patch_hosts.yml) shows the pattern:

1. Standalone hosts: `serial: [1, "25%"]` for a canary and then batches, with `order: sorted` for a repeatable sequence.
2. Cluster nodes: a discovery play sorts them with `group_by`, then replicas and the leader are patched in separate plays with `serial: 1`.
3. [`tasks/patch_host.yml`](../examples/tasks/patch_host.yml) wraps the role: it skips the host, with a recorded reason, when any earlier host's summary says `failed`, and rescues the role's failure so the playbook keeps running.
4. A final play on `localhost` runs `patching_fleet_report` and then fails the run if any host failed or was unreachable.

### Run state

The role keeps its state in host facts, initialised at the start of every run:

| Fact | Purpose |
|---|---|
| `patching_step` | Current step, read by the rescue |
| `patching_failed_step` | Step that failed, or `none` |
| `patching_update_failed` | Download or install failed; extensions use it to choose cleanup over normal work |
| `patching_updates_installed`, `patching_reboot_required`, `patching_rebooted` | Drive the reboot decision and the post-reboot checks |
| `patching_kernel_before` | Compared with the running kernel after the reboot |
| `patching_effective_excludes` | Site and profile excludes, used by download, install and report |
| `patching_summary` | Final record, read by the fleet report in a later play |

Host facts survive into later plays even when the host failed, which is what lets the fleet report include failed hosts.

### Deployment

Nothing is installed on the controller beyond Ansible and the collection. On managed hosts the role installs `dnf-plugins-core` or `dnf5-plugins` (for `needs-restarting`) and `procps-ng`, except in report-only mode. Per-host summaries are written to `patching_summary_dir` on the controller (default `{{ playbook_dir }}/patching_reports`) when `patching_summary_write` is set. The fleet report always writes its JSON and Markdown files to the same directory.

### Network

| From | To | Port/protocol | Purpose |
|---|---|---|---|
| Controller | Managed hosts | SSH | Ansible connection |
| Managed hosts | Package repositories | HTTP/HTTPS | dnf metadata and packages |
| Managed hosts | `patching_post_reboot_ports` / `patching_post_reboot_urls` targets | As configured | Post-reboot checks run on the managed host, so they test what the host can reach (default target `127.0.0.1`) |
| Controller or delegate | Systems named in profiles | As the profile needs | Profile steps such as draining or monitoring downtime |

## Crosscutting concerns

| Concern | Approach |
|---|---|
| Identity and access | Ansible's connection user with `become: true` on managed hosts. Summary writing runs on the controller without `become` |
| Secrets | None in the collection. Profiles that need credentials use the site's own vault |
| Exposure and TLS | No listeners. URL checks validate certificates unless an entry sets `validate_certs: false` |
| Monitoring and alerting | Out of scope; a profile can set monitoring downtime. The run fails when any host failed or was unreachable, so a scheduler sees a failed job |
| Logging | Ansible output, plus the per-host summary and the fleet report |
| Backup and restore | Out of scope; snapshots before patching belong in a profile or the playbook |
| Patching and upgrades | The collection's purpose. Kernel verification checks the running kernel is the default and newest after a reboot |
| Timeouts | `patching_update_timeout` (default 3600 s) for download and install, 300 s for `needs-restarting`, `patching_reboot_timeout` (default 600 s) for the reboot, `patching_preflight_lock_timeout` (default 300 s) for other package transactions |
| Naming | Variables prefixed `patching_`; profiles prefix their own variables with the profile name |

## Testing

Molecule scenarios in [`extensions/molecule/`](../extensions/molecule/) run against Podman containers. Most scenarios use a Fedora image; `default` also runs on Rocky Linux 9:

| Scenario | Covers |
|---|---|
| `default` | Full run, hook order, summary |
| `profiles` | Profile phases, profile excludes, profiles before hooks |
| `report_only` | Pending updates listed, nothing installed |
| `skip` | Skipped host left untouched, summary records the reason |
| `preflight_failure` | Failed preflight stops before any change |
| `update_failure` | Failed update still runs `post_update` and `post_reboot` cleanup |
| `fleet_report` | Aggregation of summaries, including failed and missing hosts |

## Alternatives considered

- **Check mode for previews.** Not supported: `needs-restarting`, `dnf check` and `grubby` cannot run in check mode. Report-only mode lists pending updates instead.
- **Fleet report as a `run_once` task in the patching play.** With `serial`, `run_once` only sees the current batch and does not run when every host of the last batch failed. A final play on `localhost` sees every host.
- **Stopping the run with `max_fail_percentage: 0` or `any_errors_fatal`.** Either one ends the playbook, so the report play never runs, exactly when it is needed. The example rescues the failure, skips the remaining hosts with a recorded reason, and fails the run after the report.
- **Hooks only, without profiles.** Hooks are task files passed per run; profiles keep every phase of one service in one reusable role, including excludes, which hooks cannot contribute.

## Risks and open questions

- **Reboot path untested in CI.** Containers cannot reboot, so the molecule scenarios set `patching_reboot: never`. The reboot, the post-reboot kernel verification (`grubby`) and the post-reboot checks after a real reboot are only exercised on VMs or real hosts.
- **Narrow platform coverage in CI.** The README supports RHEL 9/10, but only the `default` scenario runs on an EL image (Rocky Linux 9), and none on EL 10. The failure, profile and report-only paths are tested on Fedora (dnf5) only, so the dnf (EL) side of those paths is untested.
- **dnf lock after a timeout.** A timed-out download or install fails the host, but the dnf process can keep running and hold the lock. The next run waits up to `patching_preflight_lock_timeout`, then fails in preflight.
- **Host lost during reboot.** If a host does not come back within `patching_reboot_timeout`, its `post_reboot` cleanup never runs and it has no summary; the fleet report lists it as unreachable. Cleanup is manual.
- **Summary only on the controller.** Summaries are files in `patching_summary_dir`; there is no built-in shipping to a central store.
