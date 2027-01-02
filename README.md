sa-epel
=======

Helper role to install [EPEL](https://docs.fedoraproject.org/en-US/epel/) on
redhat based systems

[![Build Status](https://github.com/softasap/sa-epel/workflows/CI/badge.svg?event=push)](https://github.com/softasap/sa-epel/actions?query=workflow%3ACI)

Enables EPEL on RHEL-family hosts via the distro's own `epel-release`
package (from the `extras` repository on EL9 — no manual URL/key dance, and
no `dnf config-manager` side effects). On non-EL hosts (Debian, Ubuntu,
Alpine, ...) the role is a guarded no-op: every task is skipped, nothing is
installed or changed.

The legacy guard (`ansible_distribution in ["CentOS", "RedHat"]`) predated
Rocky/Alma and silently did nothing on those distributions — the guard is
now family-based (`ansible_os_family == 'RedHat'`).

Example of usage:

Simple

```YAML
  roles:
    - {
        role: "sa-epel"
      }
```

Molecule testing
----------------

Default scenario (libvirt/KVM, local): `make molecule-libvirt`
(= `MOLECULE_TEST_ROLE=sa-epel poetry run molecule test -s default`) on
`generic/rocky9`. Acceptance: `dnf repoinfo epel` shows the repo enabled and
a real EPEL-only package (`pwgen`, absent from BaseOS/AppStream) installs
and runs — proving EPEL actually delivers packages. Docker scenario (CI):
`make molecule-docker` — geerlingguy ubuntu2404/ubuntu2604 containers with
the safe cgroup-v2 recipe; acceptance there is the graceful no-op: converge
completes with zero changes, no EPEL repo artifacts and no epel-release
package on the non-EL image.
