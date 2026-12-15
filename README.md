percona-repositories
====================

RPM and DEB files for Percona repositories

Supported systems
-----------------

* RHEL and derivatives, Amazon Linux (dnf): `/etc/yum.repos.d`
* Debian and Ubuntu (apt): `/etc/apt/sources.list.d`
* SLES 15 and 16, openSUSE Leap 16 (zypper): `/etc/zypp/repos.d`

On SUSE systems the repositories live in a `zypp/` tree next to the RHEL
`yum/` one, with the same layout and the OS directory `sles15`, `sles16` or
`leap16` in place of the RHEL version (for example
`prel/zypp/release/sles16/RPMS/noarch`).  zypper asks to trust
the Percona key on the first `zypper refresh`; for non-interactive use run
`zypper --gpg-auto-import-keys refresh`.
