# Deamen Games Collection Release Notes

**Topics**

- <a href="#v1-0-0">v1\.0\.0</a>
    - <a href="#release-summary">Release Summary</a>
    - <a href="#minor-changes">Minor Changes</a>
    - <a href="#new-roles">New Roles</a>

<a id="v1-0-0"></a>
## v1\.0\.0

<a id="release-summary"></a>
### Release Summary

Initial release of the <code>deamen\.games</code> collection\, which holds roles and playbooks to build and run game servers with rootless podman\.

<a id="minor-changes"></a>
### Minor Changes

* Add the <code>deploy\_rsdw\_server</code> playbook\, which runs the <code>rsdw\_server</code> role on the <code>rsdw\_servers</code> group\.

<a id="new-roles"></a>
### New Roles

* deamen\.games\.rsdw\_server \- Build and run a RuneScape Dragonwilds dedicated server with rootless podman\.
