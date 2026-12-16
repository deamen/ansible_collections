# Ansible Collection - deamen.games

Build and run game servers with rootless podman.

## Included content

- **`rsdw_server` role:** builds and runs a RuneScape: Dragonwilds dedicated server as the `podman` user. The image is
  built on the host and rebuilt when Steam has a new server build. See
  [its README](roles/rsdw_server/README.md).
- **`deploy_rsdw_server` playbook:** runs `rsdw_server` on the `rsdw_servers` group.

## Using this collection

```bash
ansible-galaxy collection install deamen.games
ansible-playbook deamen.games.deploy_rsdw_server
```

The game server images contain the games' server files, which may not be redistributed, so they are built on the host
that runs them and never pushed to a registry. See `docs/decisions/0002-games-build-server-images-on-host.md` in the
source repository.
