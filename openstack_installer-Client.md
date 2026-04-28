Debian OpenStack Installer V2 offers a simple and intuitive CLI with three main commands:

### 1. `deploy`

Starts the full OpenStack deployment on the current node.

**Sintax**:

```bash
openstack_installer deploy [options]
```

**Main Arguments**:

* `--allinone` : Generate an automatic configuration on the system and automatically starts the deployment.
* `--config-file <path>` : Start deployment from an existing configuration file
* `--install-cinder {yes,no}` : Installs the Cinder (Block Storage) service if set to `yes`.
* `--install-horizon {yes,no}` : Install Horizon (Dashboard) if set to `yes`.
* `--lvm-image-size-in-gb <size>` : LVM image size for Cinder.
* `--neutron-driver {ovs,ovn}` : Network driver to use for Neutron.
* `--generate-only` : Generate the configuration automatically without starting the deployment.

**Example**:

```bash
openstack_installer deploy --allinone --generate-only
```

This command generates a precompiled configuration file without deploying. You can then start the deployment using:

```bash
openstack_installer deploy --config-file openstack-config-xxxx.yaml
```

---

### 2. `generate-config`

Generates an empty template configuration file

**Syntax**:

```bash
openstack_installer generate-config FILE_PATH
```


**Example**:

```bash
openstack_installer generate-config ~/openstack-config.yaml
```

> ⚠️ **Note:** `deploy --allinone --generate-only` creates a precompiled configuration file for the current system, while `generate-config` creates an empty file that you must compile manually.

---

### 3. `launch`

Allows you to quickly launch an OpenStack instance using the default image, flavor, and network.

**Syntax**:

```bash
openstack_installer launch [options]
```

**Main Arguments**:

* `--name <name>` : Name of the instance.
* `--image <image>` : Image to use (default: `cirros`).
* `--flavor <flavor>` : Flavor to use (default: `m1.tiny`).
* `--network <network>` : Internal network to use (default: `internal`).
* `--keypair <keypair>` : SSH key to log into the instance.  
  Leave empty to let the utility generate a new keypair automatically.
* `--password <password>` : Password for the administrator user (for compatible Linux/Windows images only).
* `--network <network>` : Public network to use for floating IP (default: `public`).

**Example**:

```bash
openstack_installer launch --name test-instance --password MySecret123
```

