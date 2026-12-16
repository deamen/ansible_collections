Install Podman Role
=========

Role for installing Podman and related packages on supported Linux distributions.

Requirements
------------

Nothing yet

Role Variables
--------------

The following variables can be used to customize this role. Default values are
defined in this role's `defaults/main.yml` and may vary by distribution:

- `podman_default_pkgs`:
  List of base Podman packages to install. The default is an OS-specific list
  of packages required to run Podman.

- `podman_docker_pkgs`:
  List of additional packages used to emulate Docker tooling (for example,
  providing a Docker-compatible CLI on top of Podman). Defaults are
  OS-specific.

- `podman_user`:
  User account under which Podman-related configuration may be applied
  (for example, setting up user-level containers or configuration files).
  The default is defined in `defaults/main.yml`. Keys: `name`, `group`,
  `uid`, `gid`, optional `shell` and `home`, and optional `graphroot`.

- `podman_user.graphroot`:
  Optional. Moves the user's rootless container storage to this directory,
  for example `/var/lib/containers/podman/storage` on a dedicated volume. The
  role creates it owned by the user, sets `graphroot` in the user's
  `~/.config/containers/storage.conf` (other settings in the file are kept),
  and, when SELinux is enabled, labels it like `/var/lib/containers/storage`
  with `semanage fcontext --equal` and `restorecon`. Set it before the user
  pulls any images: images in the old location are not moved. Skipped when
  running in a container.

- `emulate_docker`:
  Boolean flag that controls whether Docker emulation should be enabled
  (for example, installing Docker-compatible wrappers or packages). The
  default is `false` (see `defaults/main.yml`).

Example with the storage on a dedicated volume:

```yaml
podman_user:
  gid: 5000
  graphroot: /var/lib/containers/podman/storage
  group: podman
  name: podman
  uid: 5000
```

Dependencies
------------

- deamen.general.check_is_container

Example Playbook
----------------

```yaml
---
- hosts: all
  become: true

  tasks:
    - name: Install Podman
      ansible.builtin.import_role:
        name: deamen.podman.install_podman
```

License
-------

GPLv3

Author Information
------------------

https://github.com/deamen
