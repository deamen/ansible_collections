---
title: "Back up game worlds with tar as the rootless user"
status: accepted
date: 2026-12-17
---

# Back up game worlds with tar as the rootless user

## Context and problem statement

`deamen.games.rsdw_server` keeps the RuneScape: Dragonwilds world in `SaveGames/` under `rsdw_data_dir`, a host directory mounted into the container. The server autosaves every 5 minutes: it renames the world to `.sav.backup` and writes a new `.sav`. Its only copy of the world before that is the one `.sav.backup`. A game update restarts the server on a new build, which can change or break the world, so the world needs a copy from before every update as well as regular ones, and a way to put one back.

The files belong to the container's `rsdw` user as mapped on the host (subuid start + 999), not to the rootless user that runs the server, and `DedicatedServer.ini` is mode 0640. The host may also take Btrfs snapshots of the data directory, but those are set up outside this collection and need root.

How should the role back up the world, and how is a backup restored?

## Decision drivers

- A copy from just before every game update, without changes to the image or its update script.
- Everything runs as the rootless user, like the server and the image builds. No root cron jobs or sudo rules.
- A backup must not catch a half-written autosave.
- A crash loop or an idle server must not push the good backups out.
- Restoring must leave the files owned by the container's user.

## Considered options

- A tar archive written by the rootless user through `podman unshare`, run before every server start and from a timer
- Btrfs snapshots of the data directory before every start
- A helper container that mounts the data directory and writes a tarball, like the earlier Don't Starve Together backup script

## Decision outcome

Chosen option: "A tar archive written by the rootless user through `podman unshare`".

- `rsdw-backup` archives `SaveGames/` and `DedicatedServer.ini` to `rsdw_backup_dir`. Inside `podman unshare` the rootless user can read files owned by its subordinate IDs, and `tar --numeric-owner` keeps the container's UID.
- `rsdw.service` runs it as `ExecStartPre`, so every start backs up the world while the server is stopped. That includes the restart `podman auto-update` does after an image update. The `-` prefix keeps a failed backup from keeping the server down.
- `rsdw-backup.timer` backs up the running world. Before reading it, the script waits until no file has changed for 10 seconds, so it doesn't catch an autosave halfway.
- An archive is written only when a digest of the files differs from the newest archive's, and the newest `rsdw_backup_keep` are kept.
- `rsdw-revert` stops the server, writes a `pre-revert` archive, replaces `SaveGames/` through `podman unshare` and starts the server again. It takes a directory as well as an archive, so a Btrfs snapshot taken by the host works as a source. A lock shared with `rsdw-backup` keeps a backup from reading a half-restored world.

### Consequences

- Good, because the copy before an update needs no change to the image or to `update_fedora-rsdw.sh`.
- Good, because everything runs as the rootless user, and `rsdw_backup_dir` can be on a different disk from the data.
- Good, because the archives are small (the world is a few hundred KB), so hourly archives cost little.
- Bad, because the archives are separate from any snapshot schedule on the host: a host-wide backup has to include `rsdw_backup_dir` on its own.
- Bad, because `rsdw-revert` replaces the whole `SaveGames/` and doesn't restore `DedicatedServer.ini`, which the role manages. The archives hold a copy of the ini for reference.

## Pros and cons of the other options

### Btrfs snapshots of the data directory before every start

- Good, because they are instant and atomic.
- Bad, because they need the data directory to be a Btrfs subvolume, and taking and especially deleting snapshots as an unprivileged user needs mount options or root.
- Bad, because snapshots stay on the same disk as the data.

### A helper container that writes a tarball

- Good, because it needs nothing from the host but podman.
- Bad, because it pulls and runs a second image for a copy that `podman unshare` does directly.
- Bad, because the earlier script stopped the server and didn't start it again.
