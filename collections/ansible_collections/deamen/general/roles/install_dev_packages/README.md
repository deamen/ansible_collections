install_dev_packages
=========

Install general development packages.

Requirements
------------

On EL hosts, EPEL must be enabled: ``chezmoi`` is packaged in Fedora and EPEL, not in the base repositories.


Role Variables
--------------

| Variable           | Description                                                       |
|--------------------|-------------------------------------------------------------------|
| dev_packages       | Development tools, e.g. chezmoi, git, gh, jq.                     |
| essential_packages | Basic tools missing from minimal images, e.g. tar, gzip, procps-ng. |


Dependencies
------------


Example Playbook
----------------


License
-------

GPL-3.0-or-later

Author Information
------------------

Song Tang <stang@mmz.au>
