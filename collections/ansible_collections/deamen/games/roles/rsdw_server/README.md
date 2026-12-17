rsdw_server
===========

Builds and runs a RuneScape: Dragonwilds dedicated server with rootless podman,
as the `podman` user.

- **User and storage:** `deamen.podman.install_podman` creates `rsdw_user`
  (`podman_user.name`), enables lingering, and moves its container storage
  when `podman_user.graphroot` is set. The image is about 6 GB and a rebuild
  needs about 12 GB free, so a graphroot off the root filesystem is
  recommended.
- **Image:** built on the host from
  [image_builder](https://github.com/deamen/image_builder)'s
  `container/fedora/buildah_fedora-rsdw.sh`. It is never pushed to a registry,
  because it contains Jagex's server files.
- **Updates:** the `rsdw-image-update.timer` user timer runs
  `update_fedora-rsdw.sh` every 2 hours. It rebuilds the image when Steam's
  public build ID differs from the image's `rsdw.steam.buildid` label, or when
  the image is older than `rsdw_image_max_age_days`, then runs
  `podman auto-update`, which restarts the server on the new image
  (`AutoUpdate=local`). The server also runs a SteamCMD update on every start,
  as a fallback.
- **Server:** the quadlet `~/.config/containers/systemd/rsdw.container` runs as
  the user service `rsdw.service`, with `StopTimeout=70` so the server gets its
  60s save window.
- **Data:** `rsdw_data_dir` is mounted at `/opt/jagex/rsdw_data` and holds
  `Config/LinuxServer/DedicatedServer.ini`, `SaveGames/` and `Logs/`. It is
  owned by the image's `rsdw` user (UID 1000) as mapped on the host:
  subuid start + 999.
- **Config:** only the keys in `rsdw_server_settings` and the passwords are set
  in `[/Script/Dominion.DedicatedServerSettings]`. The ini is never templated:
  the server adds its own keys (`ServerGuid`, `PlatformPolicy`) and they are
  kept. The server writes the file back when it stops, so the role stops it
  before changing the file.
- **Backups:** `~/.local/bin/rsdw-backup` archives `SaveGames/` and
  `DedicatedServer.ini` to `rsdw_backup_dir`. It runs before every server start
  (`ExecStartPre`, so also before the restart after an image update) and from
  `rsdw-backup.timer` (`rsdw_backup_on_calendar`). It only writes an archive
  when the world changed, waits until no autosave is in progress, and keeps the
  newest `rsdw_backup_keep`. It reads the files through `podman unshare`,
  because they belong to the container's user.
- **Revert:** `~/.local/bin/rsdw-revert` restores `SaveGames/` from an archive,
  or from any copy of `rsdw_data_dir` such as a Btrfs snapshot. It stops the
  server, backs up the current world first (`pre-revert`), and starts the
  server again if it was running. It doesn't restore `DedicatedServer.ini`,
  which this role manages.
- **Firewall:** UDP 7777 (game) and 8888 (beacon) are opened in
  `rsdw_firewalld_zone`, or in firewalld's default zone when it is not set.

Requirements
------------

- Fedora with firewalld. SELinux is supported.
- `become: true`: most tasks need root, and the user's tasks run with
  `become_user`.

Role Variables
--------------

See `meta/argument_specs.yml` for all options. Required:

```yaml
rsdw_server_settings:
  DefaultWorldName: my-world
  OwnerId: "<Player ID from the in-game Settings menu>"
  ServerName: my-server
```

Optional, from vault: `rsdw_admin_password` and `rsdw_world_password`.

Dependencies
------------

- `deamen.podman.install_podman`, included by the role.
- Collections: `community.general` (`ini_file`), `ansible.posix`
  (`firewalld`).

Example Playbook
----------------

`deamen.games.deploy_rsdw_server` targets the `rsdw_servers` group:

```yaml
- name: Deploy the RuneScape Dragonwilds dedicated server
  hosts: rsdw_servers
  become: true

  tasks:
    - name: Deploy the RuneScape Dragonwilds dedicated server
      ansible.builtin.include_role:
        name: deamen.games.rsdw_server
```

With the user's storage on a dedicated volume:

```yaml
podman_user:
  gid: 5000
  graphroot: /var/lib/containers/podman/storage
  group: podman
  name: podman
  uid: 5000
```

The first run builds the image, which pulls about 5 GB from Steam.

Operations
----------

As `rsdw_user` (`sudo machinectl shell podman@`):

```bash
systemctl --user status rsdw.service
journalctl --user -u rsdw.service
systemctl --user start rsdw-image-update.service                # check for an update now
~/image_builder/container/fedora/update_fedora-rsdw.sh --force  # rebuild now
rsdw-backup                                   # back up the world now
rsdw-revert                                   # list the backups
rsdw-revert rsdw-20261217T173002-timer.tar.gz # revert to one, asks first
rsdw-revert /srv/data/.snapshots/dragonwilds.20261218T0000  # from a snapshot
```

To undo a revert, revert to the `pre-revert` archive it wrote.

License
-------

GPL-3.0-or-later

Author Information
------------------

Song Tang <stang@mmz.au>
