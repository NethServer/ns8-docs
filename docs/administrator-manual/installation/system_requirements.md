---
title: System requirements
sidebar_position: 1
---
# System requirements

NethServer 8 (NS8) can be deployed on a single node or across multiple nodes. In both cases it is called "cluster". A node can be either a physical or virtual machine. Deployment on container-based virtualization solutions, such as Proxmox LXC, is not supported.

Minimum hardware requirements for a single node installation:

- 2 vCPU/cores, x86-64 architecture
- 2GB RAM
- 40GB Solid-state drive

The above requirements must be increased to match users, applications, and load needs.

More nodes can be added later, and when adding a new node, it is recommended to use similar hardware and the same Linux distribution installed on the other nodes, as explained in the next section.

## Linux distribution {#supported-distros-section}

Install NS8 on a clean Linux server distribution, avoiding installation on
desktop systems or servers already running other services. If you must install
software not provided by NS8 or its applications, such as a monitoring tool or
a log or backup agent, first prepare a test installation with the required NS8
applications and verify that no port or resource conflicts exist. NS8 reserves
ports in the `20000-45000` range for applications and allocates them
dynamically. You can use ports below `20000` for additional software only
after checking that the installed applications do not already require them.

NS8 is compatible with [Rocky Linux](https://rockylinux.org/) 9 and RHEL 9 derivative distributions, such as AlmaLinux or CentOS Stream 9, as well as [Debian](https://www.debian.org/) 13.

Mixing different distributions or distribution versions across cluster nodes is allowed temporarily — for example, while migrating to a new distribution or upgrading to a new major release — but long-term mismatches can cause unpredictable update issues due to different release cycles, and must be avoided.

* You may find volunteer support in the NethServer community public forum for all compatible distributions.

* The [Nethesis Subscription](../about/subscription.md#subscription-section) (including the "Enterprise" plan) is available only for **Rocky Linux 9**.

Read the section [Operating system updates](../../tutorial/os_updates.md#neth-mirror) to keep the Linux distribution up to date and to learn more about the DNF repositories managed by Nethesis, which are enabled by default on Rocky Linux.

## Swap space {#swap-reqs}

Set up a swap partition or swap file. In most environments, **4 GB of swap space** provides a good balance between performance and resource usage. The decision to allocate more space depends on the system's memory workload.

The [Rocky Linux pre-built image](../installation/install.md#install_image-section) already provides a 4 GB swap file, `/swapfile`, configured as default.

To expand the available swap space, refer to chapter 15 of the official RHEL 9 documentation, [Getting started with swap](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_storage_devices/getting-started-with-swap_managing-storage-devices#recommended-system-swap-space_getting-started-with-swap). That chapter recommends the correct swap size and illustrates step-by-step procedures for swap files, partitions, and LVM volumes. It also applies to Debian systems. Its swap file examples use the same `/swapfile` name as the NS8 default: when adding another swap file, choose a different name to avoid overwriting it.

## Disk and partitions {#disk-partitions}

Disk performance depends on the system workload, but NS8 architecture generates high I/O load due to its container-based design. The main disk must be fast enough to sustain it: use an enterprise class solid-state drive (SSD). A typical symptom of an underestimated disk is service startup timeout.

NS8 has no special partitioning requirements. The [pre-built image](../installation/install.md#install_image-section) comes with a single root partition covering all data. If desired, `/home` can be mounted on a separate disk with the same speed requirements: application data is stored there by default, so a dedicated `/home` partition separates application data from the operating system. It is also possible to add an alternative home path at a later time, as described in [Attach a disk for new applications](../../tutorial/disk_usage.md#alt-home-section).

Applications that store large amounts of data can be configured to use an additional volume as described in [Configure additional volumes](software_center.md#additional-volumes-section). For additional volumes, spinning disks and iSCSI devices are suitable choices.

The supported local filesystems are XFS and EXT4. iSCSI and equivalent network block devices are also suitable, as they present as block devices that can be formatted locally. NFS is not supported: it manages the filesystem remotely and does not handle the user ID mapping that container applications require.

## Static IP address {#static-ip-reqs}

A working internet connection is necessary for the installation, configuration, and updating of the node. It is required also if an active [subscription](../about/subscription.md) is in place.

Assign a static IP address to the node. DHCP and any other dynamic IP discovery protocols are not allowed.

## Name resolution {#resolv-conf}

The node name resolver must be configured to use DNS servers that are not provided by NS8 itself. This is required because the `/etc/resolv.conf` file is inherited by application containers, which may use private network setups that can conflict with the node’s own DNS service.

The `/etc/resolv.conf` file should contain one or more `nameserver` lines specifying the IP addresses of DNS servers available to the node. These servers can be in the same LAN or on the public Internet. If the file is managed by tools such as `NetworkManager` or `cloud-init`, do not edit it directly. Instead, follow the configuration guidelines provided by those tools.

Avoid the following configurations:

- Do not use `nameserver 127.0.0.1` or any IP address assigned to the node itself. If the Linux distribution has installed a local DNS resolver service, refer to its documentation to disable or remove it.
- Do not use any NS8 application providing DNS service as the node name resolver, such as Samba Active Directory or DNSMasq. This can cause name resolution loops or prevent node updates.
- Do not mix DNS servers from different network scopes, for example, `1.1.1.1` (public, Cloudflare) and `192.168.1.1` (private). Doing so can lead to inconsistent DNS query results.

Application containers receive a copy of the `/etc/resolv.conf` file when they start, and do not see later changes to it. After you change the DNS servers of the node, [restart](modules.md#restart-application) the applications that use them. For example, restart [Mail](../applications/mail.md#mail-outbound-connections), because Postfix and Dovecot use the DNS servers of the node.

## Time synchronization {#time-sync}

The node clock must be kept synchronized with a reliable time source. A wrong
clock breaks TLS certificate validation, the issuance of Let's Encrypt
certificates, authentication protocols such as Kerberos, and the correct
ordering of logs and backups.

The supported Linux distributions enable an NTP client by default:
`chronyd` on Rocky Linux and other RHEL 9 derivatives, and
`systemd-timesyncd` on Debian. Without further configuration they use the
public NTP pool of the distribution, for example `2.rocky.pool.ntp.org` or
`debian.pool.ntp.org`, or the NTP servers advertised by DHCP. Keep the NTP
client enabled and make sure the node can reach the public NTP servers on UDP
port 123. If the network blocks them, configure the NTP client to use a local
NTP server instead.

To check the synchronization status, run:

```
timedatectl
```

The output must contain `System clock synchronized: yes` and
`NTP service: active`.

## DNS configuration {#dns-reqs}

To ensure network clients can connect to the node, its fully qualified domain name (FQDN) must resolve to a routable IP address via DNS. Register the FQDN with DNS record type A for IPv4 addresses and type AAAA for IPv6 addresses.

A correct FQDN and DNS setup is essential for TLS encryption to function properly. Once connected to the node, network clients verify the TLS certificate against the given FQDN.

To meet these requirements, follow these steps:

1.  **Determine your DNS provider**: Based on your node's purpose, DNS can be provided by a public internet service, a private network appliance, or a combination of both. Review and understand the documentation for your chosen DNS provider.
2.  **Register the FQDN**: Choose the FQDN for your node and register it in the DNS with its public IP address. An FQDN consists of a hostname prefix (a single word) and a DNS domain suffix. For example, if the hostname is `jupiter` and the domain suffix is `example.org`, the resulting FQDN will be `jupiter.example.org`.

## Worker node requirements {#worker-node-reqs}

A worker node has specific requirements for installation and configuration.

During the join procedure, the worker node connects to the leader at the following URL:

    https://<leader_fqdn>/cluster-admin/

It also establishes a WireGuard VPN connection with the leader using the default UDP port 55820.

Ensure the following requirements are met:

1.  The worker node must resolve the leader's FQDN to the correct routable address.
2.  The HTTPS server (TCP port 443) at that address must handle the API request.
3.  The VPN UDP port (default 55820) must not be blocked by any network appliances.

## SSH service requirements {#ssh-service-reqs}

A running SSH service is not strictly required by NS8 unless a [subscription](../about/subscription.md) is active. In this case, `sshd` must be listening on the standard TCP port 22 to correctly integrate with the remote support service.

If you want to change the public SSH port, configure a port redirect without altering the `sshd` listening port configuration. See [Manage SSH port redirection](../configuration/firewall.md#ssh-redirection) for instructions.

## External network connectivity {#external-services}

A NethServer 8 (NS8) node requires outbound network connectivity to a number of external services to operate correctly. These services are used for system updates, application distribution, cluster operations, subscription management, backup, support, and TLS certificate issuance.

| Purpose | Host name | Port | Protocol | Notes |
|----|----|----|----|----|
| Name resolution | \<Name server address\> | 53 | UDP/TCP | IP address of primary and, optionally, secondary DNS servers |
| Time synchronization | \<NTP server address\> | 123 | UDP | Public NTP pool of the Linux distribution, or a local NTP server. See [Time synchronization](#time-sync) |
| Cluster VPN and node communication | \<leader node address\> | 55820 | UDP | Inter-node VPN and cluster traffic |
| Cluster-admin leader API | \<leader node address\> | 443 | HTTPS | Join a new worker to the cluster |
| OS and NS8 repositories mirror resolution | mirrorlist.nethserver.org | 80 | HTTP | Used to resolve Rocky Linux and NS8 mirrors |
| Rocky Linux DNF repositories | u4.nethesis.it, u5.nethesis.it | 443 | HTTPS | Nethesis-managed mirror of BaseOS and AppStream repositories |
| TLS certificate issuance | acme-v02.api.letsencrypt.org | 443 | HTTPS | Let's Encrypt ACME v2 endpoint |
| NS8 core and updates repository | distfeed.nethserver.org | 443 | HTTPS | Core updates and patches |
| Community application repository | forge.nethserver.org | 443 | HTTPS | Optional community modules |
| Container image registry | ghcr.io | 443 | HTTPS | Official NS8 application and container images |
| Container image registry | docker.io | 443 | HTTPS | Third-party container images |
| Container image registry | quay.io | 443 | HTTPS | Third-party container images |
| Cluster phone-home service | phonehome.nethserver.org | 443 | HTTPS | Cluster registration and metadata |

<p class="table-caption">External services and endpoints required by NS8</p>

| Purpose | Host name | Port | Protocol | Notes |
|----|----|----|----|----|
| Subscription validation and feeds | subscription.nethserver.com | 443 | HTTPS | Core updates and patches for Subscription |
| Community subscription service | my.nethserver.com | 443 | HTTPS | Registration, inventory, heartbeat |
| Subscription portal for resellers | my.nethesis.it | 443 | HTTPS | Subscription portal and services |
| Enterprise subscription service | proxy.my.nethesis.it | 443 | HTTPS | Registration, inventory, heartbeat, cluster backup, alerts |
| Support VPN peer | sos.nethesis.it | 1194 | UDP | Remote support VPN (optional) |
| Support VPN peer | sos.nethesis.it | 443 | TCP | Remote support VPN (optional) |
| Cloud backup service | backupd.nethesis.it | 443 | HTTPS | Off-site backup of the cluster configuration, Community subscription only |
| Cloud Log Manager | nar.nethesis.it | 443 | HTTPS | Cloud storage and management for security logs (optional) |

<p class="table-caption">Endpoints used by cluster leader node with an active Subscription</p>

Notes

- All listed connections are initiated by the NS8 node.
- Blocking access to these services can prevent updates, application installation, backups, cluster formation, or subscription validation.
- Additional outbound connections may be required by specific features, such as email notifications and HTTP routes, and by installed applications, depending on their configuration and upstream services.

## Third-party telemetry endpoints {#third-party-telemetry}

Some NS8 components are developed by third parties and contact their vendor's servers, to send anonymous usage statistics or to check for new releases. These connections are not required for NS8 to work. NS8 deliberately leaves some of them enabled, as set by the upstream defaults, and disables the others:

- Loki, used for [logs persistence](../configuration/log_server.md#logs-persistence-section), and Grafana, used for [Grafana dashboards](../configuration/metrics.md#grafana_access-section), are developed by Grafana Labs and send anonymous usage statistics. The update checks of Grafana and the telemetry of the log collector are disabled.
- Traefik, the proxy that handles [HTTP routes](../configuration/proxy.md), is developed by Traefik Labs and checks once a day for new releases: when a new release exists, Traefik writes a warning in its log. Its anonymous usage statistics are disabled. Some applications, such as Loki and NethSecurity controller, run their own internal copy of Traefik: in those copies the check is disabled.

| Purpose | Host name | Port | Protocol | Notes |
|----|----|----|----|----|
| Loki usage statistics | stats.grafana.org | 443 | HTTPS | Sent by every Loki instance |
| Grafana usage statistics | stats.grafana.org | 443 | HTTPS | Sent only if Grafana dashboards are enabled |
| Traefik new version check | update.traefik.io | 443 | HTTPS | Sent once a day by the Traefik instance of every node |

<p class="table-caption">Third-party telemetry endpoints of NS8 components</p>

If a DNS filter, such as Pi-hole, blocks `stats.grafana.org`, the failed requests can generate a high number of DNS queries. To disable the telemetry, follow the instructions of the [Loki](https://github.com/NethServer/ns8-loki#disable-telemetry) and [Metrics](https://github.com/NethServer/ns8-metrics#disable-telemetry) modules.

If `update.traefik.io` is not reachable, Traefik only writes a warning in its log once a day. To disable the check, follow the instructions of the [Traefik](https://github.com/NethServer/ns8-traefik#disable-telemetry) module.

## Web browser requirements

To access the cluster administration web user interface, you need an up-to-date release of Firefox, Chrome, or Chromium browser as the web client.
