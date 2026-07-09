# Configuration File Reference

The configuration file is a YAML file that controls every aspect of the OpenStack deployment. It can be generated automatically with:

```bash
deploystack deploy --allinone --generate-only
```

Or as an empty template to fill in manually with:

```bash
deploystack generate-config ~/openstack-config.yaml
```

Once ready, start the deployment with:

```bash
deploystack deploy --config-file <path>
```

---

## Table of Contents

- [passwords](#passwords)
- [network](#network)
- [neutron](#neutron)
  - [Open vSwitch bridge architecture](#open-vswitch-bridge-architecture)
- [cinder](#cinder)
- [compute](#compute)
- [optional_services](#optional_services)
- [openstack](#openstack)

---

## `passwords`

All passwords used during deployment. All fields must be filled in before starting the deployment.

| Key | Description |
|---|---|
| `ADMIN_PASSWORD` | Password for the OpenStack `admin` user. |
| `SERVICE_PASSWORD` | Shared password for internal OpenStack services (Nova, Neutron, Cinder, etc.). |
| `RABBITMQ_PASSWORD` | Password for the RabbitMQ message broker. |
| `DATABASE_PASSWORD` | Password for the MariaDB/MySQL OpenStack services databases. |
| `DEMO_PASSWORD` | Password for the `demo` user. |

**Example:**

```yaml
passwords:
  ADMIN_PASSWORD: "MyAdminSecret"
  SERVICE_PASSWORD: "MyServiceSecret"
  RABBITMQ_PASSWORD: "MyRabbitSecret"
  DATABASE_PASSWORD: "MyDBSecret"
  DEMO_PASSWORD: "MyDemoSecret"
```

---

## `network`

Host network configuration. These values are automatically populated when using `--allinone`, as the tool auto-detects the active network interface.

| Key | Description |
|---|---|
| `HOST_IP` | IP address of the host machine (e.g. `192.168.1.100`). |
| `HOST_IP_NETMASK` | Netmask of the host network (e.g. `255.255.255.0`). |
| `HOST_IP_CIDR` | Host IP in CIDR notation (e.g. `192.168.1.100/24`). |
| `HOST_IP_GATEWAY` | The host's IP address gateway  (e.g. `192.168.1.1`)|
| `HOST_DNS_SERVERS` | The host's DNS server(s) (e.g. `8.8.8.8`). |
| `HOST_MGMT_INTERFACE` | Name of the host’s management network interface (e.g., `ens33`, `eth0`). |

**Example:**

```yaml
network:
  HOST_IP: "192.168.1.100"
  HOST_IP_NETMASK: "255.255.255.0"
  HOST_IP_CIDR: "192.168.1.100/24"
  HOST_IP_GATEWAY: "192.168.1.1"
  HOST_DNS_SERVERS:
  - 8.8.8.8
  - 8.8.4.4

  HOST_MGMT_INTERFACE: "eth0"
```

> ⚠️ **Warning:**  
> If `HOST_MGMT_INTERFACE` is different from `OVN_PUBLIC_BRIDGE_INTERFACE` or `OVS_PUBLIC_BRIDGE_INTERFACE`, a dual-NIC setup will be automatically configured.

---

## `neutron`

Neutron network service configuration. Supports two drivers: **OVS** (Open vSwitch) and **OVN** (Open Virtual Network).

| Key | Values | Description |
|---|---|---|
| `DRIVER` | `ovs`, `ovn` | Network driver to use for Neutron. |

### `neutron.ovs` — OVS-specific settings

Used only when `DRIVER` is set to `ovs`.

| Key | Default | Description |
|---|---|---|
| `CREATE_BRIDGES` | `yes` | Automatically create OVS bridges during deployment. |
| `PUBLIC_BRIDGE_INTERFACE` | — | Physical network interface to attach to the public bridge (auto-detected with `--allinone`). |
| `PUBLIC_BRIDGE` | `br-ex` | Name of the OVS bridge for the external/public network. |
| `INTERNAL_BRIDGE` | `br-internal` | Name of the OVS bridge for the internal flat tenant network. Not used with OVN. |
| `TUNNEL_BRIDGE` | `br-tun` | Name of the OVS bridge used for tunnel-based tenant networks (VXLAN/GRE). Required when using tunneling; not used for flat or VLAN networks. |

### `neutron.ovn` — OVN-specific settings

Used only when `DRIVER` is set to `ovn`.

| Key | Default | Description |
|---|---|---|
| `CREATE_BRIDGES` | `yes` | Automatically create OVS/OVN bridges during deployment. |
| `OVN_NB_PORT` | `6641` | Port for the OVN Northbound database. |
| `OVN_SB_PORT` | `6642` | Port for the OVN Southbound database. |
| `OVN_PUBLIC_BRIDGE_INTERFACE` | — | Physical interface to attach to the OVN public bridge. |
| `OVN_PUBLIC_BRIDGE` | `br-ex` | Name of the bridge for the external network. |
| `OVN_ENCAP_TYPE` | `geneve` | Encapsulation type: `geneve` or `vxlan`. |
| `OVN_L3_SCHEDULER` | `leastloaded` | L3 scheduling algorithm: `leastloaded` or `chance`. |
| `ENABLE_DISTRIBUTED_FLOATING_IP` | `no` | Enable distributed floating IPs (DVR-like with OVN). |

### `neutron.tenant_network` — Tenant network settings

Common to both OVS and OVN.

| Key | Default | Description |
|---|---|---|
| `TYPE` | `geneve` | Tenant network type. OVN supports `geneve`, `vxlan`, `flat` ; OVS supports `vxlan`, `vlan`, `flat`. |
| `VNI_RANGE` | `1:65536` | Range of VNI (Virtual Network Identifier) values. |

### `neutron.provider_networks` — Provider networks

Defines the physical network mappings for Neutron. Each entry represents a provider network that Neutron will make available to instances.

| Key | Required | Description |
|---|---|---|
| `name` |  Yes | Logical name of the provider network (e.g. `public`, `internal`). |
| `type` |  Yes | Network type. Supported values: `flat`, `vlan`, `local`. |
| `bridge` |  Required if `type != local` | OVS bridge to attach this network to (e.g. `br-eth2`). Must be omitted or ignored for `local` networks. |
| `subnet` |  Optional | Subnet definition for this network. See [subnet parameters](#provider-network-subnet-parameters) below. |

#### Provider network subnet parameters

When `subnet` is defined, the following keys are supported:

| Key | Required | Description |
|---|---|---|
| `cidr` | Yes | Network address in CIDR notation (e.g. `192.168.1.0/24`). |
| `gateway` | Optional | Gateway IP address. Must be within the CIDR. |
| `range.start` | Optional | First IP of the allocation pool. Must be within the CIDR and less than `range.end`. |
| `range.end` | Optional | Last IP of the allocation pool. Must be within the CIDR and greater than `range.start`. |
| `dns` | Optional | List of DNS server IP addresses. |
| `allow_dhcp` | Optional | Enable DHCP on this subnet. Accepted values: `yes` / `no` / `true` / `false`. Default: `yes`. |
| `is_external` | Optional | Mark this network as external (used for floating IPs). Default: `no`. |
| `attach_external_router` | Optional | Automatically attach this subnet to the external router. Default: `no`. |

> If `is_external: yes` and `attach_external_router: yes`, DeployStack automatically configures the internal router's external gateway to this network, making the floating IP addresses immediately operational.

**Example — minimal flat network (no subnet):**

```yaml
provider_networks:
  - name: public
    bridge: br-ex
    type: flat
```

**Example — flat network with full subnet (floating IP pool):**

```yaml
provider_networks:
  - name: test-network
    bridge: br-eth2
    type: flat
    subnet:
      cidr: 192.168.10.0/24
      gateway: 192.168.10.1
      range:
        start: 192.168.10.200
        end: 192.168.10.250
      dns:
        - 1.1.1.1
        - 8.8.8.8
      allow_dhcp: yes
      is_external: yes
      attach_external_router: yes
```

**Example — isolated local network:**

```yaml
provider_networks:
  - name: isolated
    type: local
    subnet:
      cidr: 192.168.99.0/24
      gateway: 192.168.99.1
      range:
        start: 192.168.99.10
        end: 192.168.99.100
      allow_dhcp: true
```

**Example — multiple provider networks:**

```yaml
provider_networks:
  - name: test-network
    bridge: br-eth2
    type: flat
    subnet:
      cidr: 192.168.10.0/24
      gateway: 192.168.10.1
      range:
        start: 192.168.10.200
        end: 192.168.10.250
      dns:
        - 1.1.1.1
        - 8.8.8.8
      allow_dhcp: yes
      is_external: yes
      attach_external_router: yes

  - name: test
    bridge: br-enp0s9
    type: flat
    subnet:
      cidr: 192.168.175.0/24
      gateway: 192.168.175.2
      range:
        start: 192.168.175.20
        end: 192.168.175.200
      dns:
        - 1.1.1.1
      is_external: yes
      attach_external_router: yes

  - name: isolated
    type: local
    subnet:
      cidr: 192.168.99.0/24
      gateway: 192.168.99.1
      range:
        start: 192.168.99.10
        end: 192.168.99.100
      allow_dhcp: true
```

> **ℹ️ Note:** Provider networks mapped to the default bridges (`br-ex` and `br-internal`) must not include a `subnet` section. These networks are configured automatically by DeployStack using the values defined under `public_network: PUBLIC_SUBNET_*` and `tenant_network:`. Adding a `subnet` block here will be ignored or may cause conflicts.

> **ℹ️ Note:** Each provider network supports a single subnet. This reflects standard OpenStack networking practice — a provider network maps to a physical segment (flat or VLAN), which typically corresponds to a single address space.

> **ℹ️ Note:** If the OVS driver is used with `tenant_network.TYPE: vxlan`, DeployStack creates the standard OpenStack bridges `br-int`, `br-tun`, and `br-ex`. The optional `br-internal` bridge is not created because VXLAN tenant networks do not require a dedicated internal flat-network bridge.

### `neutron.bridges` — Additional OVS bridges

Defines extra OVS bridges to create during deployment, beyond the default (`br-ex`, `br-int`, `br-internal`, `br-tun`) . Useful when you have multiple provider networks mapped to different physical interfaces.

| Key | Required | Description |
|---|---|---|
| `name` |  Yes | Name of the OVS bridge to create (e.g. `br-test`). |
| `port` |  Yes | Physical network interface to attach to this bridge (e.g. `ens38`). |

**Example:**

```yaml
neutron:
  bridges:
    - name: br-eth2
      port: eth2
    - name: br-enp0s9
      port: enp0s9
```

> **Note:** The default OVS bridges (`br-int`, `br-tun`, `br-internal`) are automatically created and managed by Neutron (OVS agent or OVN) and must NOT be listed under `neutron.bridges`.

> The public/external bridge (`br-ex` or `neutron.ovs.PUBLIC_BRIDGE` / `neutron.ovn.OVN_PUBLIC_BRIDGE`) is handled separately and should not be included here.

> Only custom provider bridges (e.g. `br-test`, `br-storage`, etc.) must be defined in this section.

> ⚠️ **Warning:** Each bridge listed here will have its port's IP configuration migrated to the bridge itself. Make sure the specified interface is not the management interface (`HOST_MGMT_INTERFACE`), or you risk losing network connectivity to the host.

### Open vSwitch Bridge Architecture

When using the **OVS** Neutron driver, DeployStack may create several Open vSwitch bridges depending on the selected tenant network type:

| Bridge        | Purpose                                                                                                           |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| `br-int`      | OpenStack integration bridge. Connects virtual machine ports, routers, DHCP agents, and other Neutron components. |
| `br-tun`      | Tunnel bridge used for VXLAN and GRE tenant networks.                                                             |
| `br-ex`       | External/provider network bridge used for floating IPs and external connectivity.                                 |
| `br-internal` | Optional provider bridge for internal flat networks.                                                              |

> **Note:** `br-int` is the standard OpenStack integration bridge and is always required when using the OVS driver.

> **Note:** When `tenant_network.TYPE` is set to `vxlan`, DeployStack does not create the optional `br-internal` bridge. VXLAN tenant traffic is handled through the standard OpenStack OVS architecture using `br-int` and `br-tun`, making an additional internal flat-network bridge unnecessary.

### `neutron.public_network` - External provider network settings

Defines the external provider network that Neutron will use to allocate floating IPs. This must match your actual physical network.

| Key | Description |
|---|---|
| `PUBLIC_SUBNET_CIDR` | CIDR of the public subnet (e.g. `192.168.1.0/24`). |
| `PUBLIC_SUBNET_RANGE_START` | First IP of the floating IP pool (e.g. `192.168.1.200`). |
| `PUBLIC_SUBNET_RANGE_END` | Last IP of the floating IP pool (e.g. `192.168.1.250`). |
| `PUBLIC_SUBNET_GATEWAY` | Gateway of the public subnet (e.g. `192.168.1.1`). |
| `PUBLIC_SUBNET_DNS_SERVERS` | DNS server(s) for instances (e.g. `8.8.8.8`). |

**Example:**

```yaml
public_network:
  PUBLIC_SUBNET_CIDR: "192.168.1.0/24"
  PUBLIC_SUBNET_RANGE_START: "192.168.1.200"
  PUBLIC_SUBNET_RANGE_END: "192.168.1.250"
  PUBLIC_SUBNET_GATEWAY: "192.168.1.1"
  PUBLIC_SUBNET_DNS_SERVERS: 
  - 8.8.8.8
```

---

### `default_security_group` — Rules for the default security group

**`defaults.remote_ip_prefix`** — Source CIDR applied to all rules. `0.0.0.0/0` allows access from any IP.

**`services`** — List of predefined services with their rules:

| Service | Port | Protocol | Default |
|---|---|---|---|
| `ssh` | 22 | TCP | enabled |
| `icmp` | — | ICMP | enabled |
| `http` | 80 | TCP | disabled |
| `https` | 443 | TCP | disabled |

Setting `enabled: true` on a service automatically creates the corresponding ingress rule in the security group. Services with `enabled: false` are ignored but can be enabled by modifying the configuration before deployment.

> Only SSH and ICMP are enabled by default for security reasons. HTTP and HTTPS are included as a reference for web scenarios, but must be explicitly enabled.

**Example:**

```yaml
default_security_group:
    defaults:
      remote_ip_prefix: "0.0.0.0/0"

    services:
      ssh:
        enabled: true
        port: 22
        protocol: tcp

      icmp:
        protocol: icmp
        enabled: true

      http:
        enabled: false
        port: 80
        protocol: tcp

      https:
        enabled: false
        port: 443
        protocol: tcp
```

---

## `cinder`

Block storage configuration for the Cinder service. Uses LVM as the backend.

> **Note:** Cinder is only deployed if `optional_services.INSTALL_CINDER` is set to `yes`.

### `cinder.lvm`

| Key | Default | Description |
|---|---|---|
| `VOLUME_GROUP` | `cinder-volumes` | Name of the LVM volume group |
| `TARGET_IP_ADDRESS` | — | IP address of the iSCSI target (defaults to `network.HOST_IP` if empty) |
| `VOLUME_CLEAR` | `zero` | Volume clearing strategy: `zero`, `shred`, `none` |
| `VOLUME_CLEAR_SIZE` | `1` | Amount of data to clear in MB (`0` = entire volume) |
| `PHYSICAL_VOLUME` | — | Path to a real block device (e.g. `/dev/sdb`). Leave empty to use loopback. |
| `CINDER_VOLUME_LVM_PHYSICAL_PV_LOOP_PATH` | `/dev/loop0` | Loopback device path. Used only if `PHYSICAL_VOLUME` is not set. |
| `CINDER_VOLUME_LVM_IMAGE_FILE_PATH` | `/var/lib/cinder/cinder-volumes.img` | Path of the loopback image file on disk. |
| `CINDER_VOLUME_LVM_IMAGE_SIZE_IN_GB` | `5` | Size of the loopback image in GB. Ignored if `PHYSICAL_VOLUME` is set. |

**Example (loopback):**

```yaml
cinder:
  lvm:
    PHYSICAL_VOLUME: ""
    CINDER_VOLUME_LVM_PHYSICAL_PV_LOOP_PATH: "/dev/loop0"
    CINDER_VOLUME_LVM_IMAGE_FILE_PATH: "/var/lib/cinder/cinder-volumes.img"
    CINDER_VOLUME_LVM_IMAGE_SIZE_IN_GB: "20" 

    TARGET_IP_ADDRESS: ""  # defaults to network.HOST_IP
    VOLUME_CLEAR: zero
    VOLUME_CLEAR_SIZE: 1
    VOLUME_GROUP: cinder-volumes
```

**Example (physical volume):**

```yaml
cinder:
  lvm:
    PHYSICAL_VOLUME: "/dev/sdb"

    TARGET_IP_ADDRESS: ""  # defaults to network.HOST_IP
    VOLUME_CLEAR: zero
    VOLUME_CLEAR_SIZE: 1
    VOLUME_GROUP: cinder-volumes
```

---

## `compute`

Nova compute configuration.

| Key | Default | Description |
|---|---|---|
| `NOVA_COMPUTE_VIRT_TYPE` | `kvm` | Virtualization type. Use `kvm` on bare metal, `qemu` inside a virtual machine (nested virtualization). |
| `CPU_ALLOCATION_RATIO` | `4.0` | Overcommit ratio for vCPUs (e.g. `4.0` means 4 vCPUs per physical core). |
| `RAM_ALLOCATION_RATIO` | `1.5` | Overcommit ratio for RAM. |
| `DISK_ALLOCATION_RATIO` | `1.5` | Overcommit ratio for disk. |

---

## `optional_services`

Controls which optional OpenStack services are installed.

| Key | Default | Description |
|---|---|---|
| `INSTALL_CINDER` | `no` | Install the Cinder block storage service. |
| `INSTALL_HORIZON` | `yes` | Install the Horizon web dashboard. |

> **Coming soon:** Heat (Orchestration), Octavia (Load Balancer), Barbican (Key Manager).

---

## `openstack`

General OpenStack deployment settings.

| Key | Default | Description |
|---|---|---|
| `OPENSTACK_RELEASE` | `caracal` | OpenStack release to deploy. |
| `REGION_NAME` | `RegionOne` | Name of the OpenStack region. |

---

*For issues or contributions, visit the [project repository](https://github.com/St3vSoft/DeployStack).*