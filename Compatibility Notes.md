# Compatibility Notes

This page collects **compatibility notes, known issues, and workarounds** identified during OpenStack deployments with DeployStack.

The notes are organized by:

- **OpenStack release** — issues specific to a particular OpenStack release.
- **Distribution / host** — issues related to the operating system, host platform, or specific components.

Each entry describes the **observed symptom**, the **root cause**, the **fix applied or automated by DeployStack**, and any **manual action required**, where applicable.

## When to consult this page

Refer to this page:

- before deploying a new OpenStack environment, to check for known compatibility issues;
- when troubleshooting a deployment failure;
- when upgrading the OpenStack release or the underlying operating system;
- when using a specific host platform or configuration mentioned in the notes.

The relevant sections are also linked from the **Deployment Guide** where a known compatibility issue may affect the deployment.

## OpenStack Releases

### Ubuntu 24.04 Noble — python3-openstackclient Package Compatibility

#### Problem

Ubuntu 24.04 (Noble) provides `python3-openstackclient` through the standard
APT repositories. However, the version available in Noble may be older than
the OpenStack client version required by OpenStack 2026.1 (Gazpacho).

Gazpacho uses a newer OpenStack client stack, including newer versions of:

- `python-openstackclient`
- `cliff`
- `osc-lib`
- `openstacksdk`

As a result, installing `python3-openstackclient` directly from APT may
result in an incompatible set of Python dependencies.

> **Important:** This is not a general incompatibility between Ubuntu 24.04
> and OpenStack 2026.1. The issue is specifically related to the versions of
> the OpenStack client and its dependencies provided by the Ubuntu
> repositories.

#### Symptoms

The issue may become visible when running the `openstack` CLI after
installing it from APT.

Typical symptoms include:

- `openstack` failing during startup
- Python import errors involving `cliff`, `osc_lib`, or related libraries
- dependency or version conflicts between `python-openstackclient` and
  `osc-lib`
- commands failing after APT and PyPI versions of the same Python packages
  have been mixed

Depending on the installed versions, errors may look like:

- `ImportError`
- `ModuleNotFoundError`
- `pkg_resources.DistributionNotFound`

#### Root Cause

The Ubuntu 24.04 repositories provide an OpenStack client stack based on
versions packaged for the Noble distribution:

```
Ubuntu 24.04
└── python3-openstackclient
    ├── python3-cliff
    ├── python3-osc-lib
    ├── python3-openstacksdk
    └── other OpenStack client libraries
```

OpenStack 2026.1 requires a newer client stack:

```
OpenStack 2026.1
└── python-openstackclient
    ├── newer cliff
    ├── newer osc-lib
    ├── newer openstacksdk
    └── OpenStack service clients
```

The problem occurs when the versions provided by Ubuntu are older than the
versions expected by the OpenStack release.

It can become particularly problematic when APT and PyPI packages are mixed.
Python may then load different versions of related libraries from different
locations, resulting in an inconsistent dependency tree.

#### DeployStack Fix

DeployStack does not rely on the Ubuntu-provided `python3-openstackclient`
package when a newer OpenStack client stack is required.

Instead, DeployStack installs the required `python-openstackclient` package
from PyPI using pip with the `--break-system-packages` option.

For example:

```bash
python3 -m pip install --break-system-packages python-openstackclient
```

The OpenStack client is installed directly into the system Python
environment. DeployStack does not create or use a Python virtual environment
for the OpenStack client.

The resulting setup is:

```
Ubuntu 24.04
    │
    └── System Python
            │
            ├── python-openstackclient (PyPI)
            ├── cliff
            ├── osc-lib
            ├── openstacksdk
            └── OpenStack service clients
```

The `--break-system-packages` option is required on Ubuntu 24.04 because
Python package installation into the system environment is otherwise
restricted by the distribution's externally-managed Python environment
policy.

> **Note:** Because the OpenStack client is installed into the system Python
> environment, care must be taken when mixing APT-managed Python packages
> with PyPI packages. DeployStack installs the required OpenStack client
> stack from PyPI to ensure that the versions required by the deployment are
> available.

#### Manual Action

No manual action is required when the deployment is performed through
DeployStack and the compatibility fix is applied automatically.

For troubleshooting, verify which OpenStack client installation is being
used:

```bash
which openstack
openstack --version
python3 -m pip show python-openstackclient
python3 -m pip show cliff
python3 -m pip show osc-lib
python3 -m pip show openstacksdk
```

Check whether an older APT version is also installed:

```bash
dpkg -l | grep -E 'python3-(openstackclient|cliff|osc-lib|openstacksdk)'
```

If both APT and PyPI packages are present, verify which Python packages are
actually being imported:

```bash
python3 -c "import openstackclient, cliff, osc_lib, openstack; print(openstackclient.__file__); print(cliff.__file__); print(osc_lib.__file__); print(openstack.__file__)"
```

The output should point to the system Python installation containing the
PyPI-provided packages.

#### Compatibility Summary

| Component | Ubuntu 24.04 / Noble | OpenStack 2026.1 / Gazpacho | Result |
|---|---|---|---|
| python-openstackclient | Older distribution version | Newer release required | Version mismatch |
| cliff | Distribution version | Newer version required | Potential incompatibility |
| osc-lib | Distribution version | Newer version/API may be required | Potential incompatibility |
| openstacksdk | Distribution version | Newer version required | Potential incompatibility |
| Ubuntu 24.04 | Supported | Supported | Compatible |
| DeployStack | PyPI-based client stack installed in system Python | Gazpacho requirements | Compatible |

#### References

- Ubuntu 24.04 Noble python3-openstackclient package
- OpenStack 2026.1 (Gazpacho) release information
- python-openstackclient release information
- Launchpad issue related to python-openstackclient and osc-lib

## Distribution / Host

### Ubuntu 26.04 Resolute

#### `nova-novncproxy` failure — Python 3.14 / eventlet incompatibility

**Problem**

Ubuntu 26.04 (Resolute) ships Python 3.14 as the system interpreter. The
`nova-novncproxy` service depends on `eventlet` for its cooperative
networking model, and the version of `eventlet` currently available is not
fully compatible with Python 3.14's runtime changes.

**Symptoms**

- `nova-novncproxy` fails to start or crashes shortly after startup;
- errors originating from `eventlet`'s monkey-patching or greenthread layer
  when running under Python 3.14;
- noVNC console access from Horizon fails even though other Nova services
  are healthy.

**Root Cause**

`eventlet` has not yet fully caught up with the internal changes introduced
in Python 3.14, causing incompatibilities in code paths used by
`nova-novncproxy`. Additionally, newer versions of `cryptography` pull in
build/runtime behavior that conflicts with this same environment.

**DeployStack Fix**

DeployStack isolates `nova-novncproxy` in a dedicated Python 3.12 virtual
environment rather than running it against the system Python 3.14
interpreter, and pins `cryptography<43.0` inside that environment to avoid
the conflicting dependency chain.

```
Ubuntu 26.04 (system Python 3.14)
    │
    └── nova-novncproxy venv (Python 3.12)
            ├── eventlet (compatible)
            └── cryptography<43.0
```

**Manual Action**

None required during a DeployStack-managed deployment. For manual
troubleshooting, confirm which interpreter `nova-novncproxy` is actually
running under and check the pinned `cryptography` version inside the venv.

---

#### Missing `network-vif-plugged` event — `neutron-api` `ProtectProc` hardening

**Problem**

On Ubuntu 26.04, instances can become stuck in a spawning state because the
`network-vif-plugged` event never reaches Nova.

**Symptoms**

- VM instances stuck in `spawning` / `Build` state;
- `VirtualInterfaceCreateException` in Nova logs;
- no corresponding `network-vif-plugged` event recorded despite the port
  being bound on the Neutron side.

**Root Cause**

The `neutron-api` systemd unit on Resolute has `ProtectProc` hardening
enabled, which restricts access to `/proc`. This blocks the mechanism
Neutron uses to notify Nova that a virtual interface has been plugged,
so the event is never emitted/received.

**OpenStack Gazpacho 2026.1** handles the Neutron API service differently than previous releases, running `neutron-server` as Apache2's WSGI, and `neutron-periodic-workers.service`, `neutron-rpc-server.service` as separate units - another point of divergence to check for when diagnosing event-related issues in this release.

**DeployStack Fix**

DeployStack applies a systemd override to the `neutron-api` unit to relax
the `ProtectProc` restriction, restoring the `/proc` access Neutron needs to
deliver `network-vif-plugged` events to Nova correctly.

**Manual Action**

None required during a DeployStack-managed deployment. If diagnosing
manually, check both `neutron-api.service` and `neutron-rpc-server.service`
status, and inspect the systemd unit's hardening settings (`ProtectProc`,
related `Protect*` directives).

---

### Debian 12

#### Horizon secret key — `fasteners` `makedirs` bug

**Problem**

Horizon fails around the generation/storage of its secret key when deployed
on Debian 12.

**Symptoms**

- Horizon fails to start or errors during secret key handling;
- failure traced to a directory-creation step in the `fasteners` library.

**Root Cause**

The version of `fasteners` involved does not pass `exist_ok=True` when
calling `makedirs`, so it raises an error if the target directory already
exists — a condition that Horizon's secret key handling on Debian 12 can
trigger.

**DeployStack Fix**

DeployStack works around the missing `exist_ok=True` behavior as part of its
Horizon setup on Debian 12, so the secret key directory is created without
triggering the `fasteners` failure.

**Manual Action**

None required during a DeployStack-managed deployment. For manual
troubleshooting, check the Horizon secret key directory path and whether it
pre-exists before `fasteners` attempts to create it.

## Entry Structure

Each compatibility note follows the same structure where applicable:

**Observed symptom → root cause → fix applied or automated by DeployStack → manual action required**

This structure makes it easier to determine whether an issue is already handled automatically by DeployStack or whether additional manual intervention is required.