---
title: "Build game server images on the host that runs them"
status: accepted
date: 2026-12-16
---

# Build game server images on the host that runs them

## Context and problem statement

`deamen.games.rsdw_server` runs a RuneScape: Dragonwilds dedicated server from the `fedora-rsdw` image in [image_builder](https://github.com/deamen/image_builder). That image contains the server files, about 5 GB, downloaded from Steam with SteamCMD. Jagex's EULA licenses its software for personal use and says not to copy it or share it with anyone, so a public image would redistribute the server. The server also has to stay on the same version as the game clients, which update often.

Where should the image come from, and how does it keep up with game updates?

## Decision drivers

- Don't redistribute the game's server files.
- Keep the server on the clients' version without manual work.
- No registry credentials on the game server host if they can be avoided.
- The server runs on a single host.

## Considered options

- Build the image on the host that runs it, and rebuild when Steam has a new build
- Publish the image with the server files to a private registry from CI
- Publish a public image without the server files, and download the server into a volume at start

## Decision outcome

Chosen option: "Build the image on the host that runs it, and rebuild when Steam has a new build".

- The role clones `image_builder` and builds the image as the rootless user that runs the server. The image is never pushed.
- The build labels the image with the installed Steam build (`rsdw.steam.buildid`). A user timer runs `update_fedora-rsdw.sh`, which asks Steam for the public branch's build and rebuilds when it differs, or when the image is older than a set number of days so OS updates get in.
- After a rebuild, `podman auto-update` restarts the server on the new image (`AutoUpdate=local` in its quadlet).
- The server still runs a SteamCMD update on every start, as a fallback.

### Consequences

- Good, because the server files never leave the host.
- Good, because no registry or credentials are needed, and game updates are picked up within the timer's interval.
- Good, because the image is a complete, tested unit: the server never starts on files that were half updated at runtime.
- Bad, because each host builds its own image, which needs about 12 GB of free container storage during a build and pulls the server from Steam on every rebuild.
- Bad, because the role needs a checkout of `image_builder` and build tools on the host.

## Pros and cons of the other options

### Publish the image with the server files to a private registry from CI

- Good, because hosts only pull.
- Bad, because it still copies the server files to a third party, and needs a private repository, CI and host registry credentials, and CI disk space for a 6 GB image.

### Publish a public image without the server files

- Good, because the image is small and can be built and published by the existing CI.
- Bad, because the server is installed or updated at runtime in a volume, so starts are slow after an update and a failed download leaves the server down or out of date.
