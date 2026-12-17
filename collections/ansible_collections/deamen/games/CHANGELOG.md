# Deamen Games Collection Release Notes

**Topics**

- <a href="#v1-1-0">v1\.1\.0</a>
    - <a href="#minor-changes">Minor Changes</a>
- <a href="#v1-0-1">v1\.0\.1</a>
    - <a href="#bugfixes">Bugfixes</a>
- <a href="#v1-0-0">v1\.0\.0</a>
    - <a href="#release-summary">Release Summary</a>
    - <a href="#minor-changes-1">Minor Changes</a>
    - <a href="#new-roles">New Roles</a>

<a id="v1-1-0"></a>
## v1\.1\.0

<a id="minor-changes"></a>
### Minor Changes

* rsdw\_server \- add <code>rsdw\-backup</code>\, which archives the world \(<code>SaveGames/</code>\) and <code>DedicatedServer\.ini</code> to <code>rsdw\_backup\_dir</code> before every server start and from the hourly <code>rsdw\-backup\.timer</code>\, only when the world changed\. Add <code>rsdw\-revert</code>\, which restores the world from an archive or a copy of the data directory such as a Btrfs snapshot\. New variables <code>rsdw\_backup\_dir</code>\, <code>rsdw\_backup\_keep</code> and <code>rsdw\_backup\_on\_calendar</code>\.

<a id="v1-0-1"></a>
## v1\.0\.1

<a id="bugfixes"></a>
### Bugfixes

* rsdw\_server \- open UDP 7777 and 8888 in firewalld\'s default zone unless <code>rsdw\_firewalld\_zone</code> is set\. The ports were always opened in <code>public</code>\, so they stayed closed on hosts whose interfaces are in another zone\, such as Fedora Server\'s <code>FedoraServer</code>\.

<a id="v1-0-0"></a>
## v1\.0\.0

<a id="release-summary"></a>
### Release Summary

Initial release of the <code>deamen\.games</code> collection\, which holds roles and playbooks to build and run game servers with rootless podman\.

<a id="minor-changes-1"></a>
### Minor Changes

* Add the <code>deploy\_rsdw\_server</code> playbook\, which runs the <code>rsdw\_server</code> role on the <code>rsdw\_servers</code> group\.

<a id="new-roles"></a>
### New Roles

* deamen\.games\.rsdw\_server \- Build and run a RuneScape Dragonwilds dedicated server with rootless podman\.
