<div align="center">

# Proxmox Homelab

### Project Report: Design and Deployment of a Self-Hosted Infrastructure and Cybersecurity Lab

[![Proxmox VE](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)](https://www.proxmox.com/)
[![OPNsense](https://img.shields.io/badge/Firewall-OPNsense-D94F00)](https://opnsense.org/)
[![Tailscale](https://img.shields.io/badge/Remote_Access-Tailscale-242424)](https://tailscale.com/)
[![Monitoring](https://img.shields.io/badge/Monitoring-Prometheus_%2B_Grafana-F46800)](https://grafana.com/)
[![Security](https://img.shields.io/badge/Security-Wazuh-0089D6)](https://wazuh.com/)

</div>

---

## Project information

| | |
|---|---|
| **Project** | Proxmox Homelab: virtualization, network segmentation, private remote access, observability, SIEM, local AI and web hosting |
| **Author** | `Mohamed Hamza Halouani` |
| **Platform** | Single physical server running Proxmox VE 9.x |
| **Nature** | Personal learning and experimentation environment |

## Contents

1. [Introduction](#1-introduction)
2. [Hardware and virtualization platform](#2-hardware-and-virtualization-platform)
3. [Network architecture and segmentation](#3-network-architecture-and-segmentation)
4. [Private remote access with Tailscale](#4-private-remote-access-with-tailscale)
5. [Internal DNS with AdGuard Home](#5-internal-dns-with-adguard-home)
6. [Web hosting and containers](#6-web-hosting-and-containers)
7. [Local AI with GPU passthrough](#7-local-ai-with-gpu-passthrough)
8. [Observability with Prometheus and Grafana](#8-observability-with-prometheus-and-grafana)
9. [Service availability with Uptime Kuma](#9-service-availability-with-uptime-kuma)
10. [Security monitoring with Wazuh](#10-security-monitoring-with-wazuh)
11. [Shared storage and service map](#11-shared-storage-and-service-map)
12. [Challenges and lessons learned](#12-challenges-and-lessons-learned)
13. [Results, limitations and future work](#13-results-limitations-and-future-work)
14. [Conclusion](#14-conclusion)
15. [Appendix A: List of figures](#appendix-a-list-of-figures)

---

## 1. Introduction

### 1.1 Context

This project turned a consumer desktop PC into a multi-service homelab using **Proxmox Virtual Environment** as the virtualization layer. A virtual **OPNsense** firewall separates the existing home network from an isolated services network, **Tailscale** provides authenticated remote access, and **AdGuard Home** provides network-wide ad blocking through DNS filtering, as well as internal name resolution.

On top of this base, the lab hosts a web hosting stack, a Samba file server, local AI inference, infrastructure dashboards, uptime checks and a **Wazuh** security monitoring server. Rather than deploying unrelated applications, the aim was to understand how networking, compute, storage, access control, telemetry and security monitoring interact as one system.

### 1.2 Objectives

- Consolidate multiple Linux services and virtual machines on one physical host.
- Separate general home-network devices from infrastructure workloads.
- Block ads and trackers at the DNS level for home and tailnet devices.
- Reach internal applications remotely without opening inbound ports on the ISP router.
- Monitor infrastructure health, guest resource consumption and service availability.
- Collect security telemetry from network and server endpoints.
- Run private AI models using dedicated GPU resources.
- Host personal web applications and internal dashboards behind a reverse proxy.

### 1.3 Scope

> This is a personal learning environment, not a production-grade high-availability deployment. Figures show a point-in-time configuration and are not an uptime or security guarantee.

---

## 2. Hardware and virtualization platform

### 2.1 Hardware

| Component | Configuration |
|---|---|
| Compute | Intel Core i5-12400F, 6 cores / 12 threads |
| Memory | 32 GB RAM |
| GPU | NVIDIA GeForce RTX 3060, 12 GB VRAM |
| Primary homelab storage | 512 GB NVMe SSD |
| Hypervisor | Proxmox VE 9.x |
| Virtualization model | Linux containers (LXC) and QEMU/KVM virtual machines |

### 2.2 Work carried out

Proxmox VE was installed on the host and the workloads were split between **LXC containers** for lightweight Linux services and **virtual machines** where stronger OS isolation or a dedicated kernel was required. The RTX 3060 was passed through to the AI virtual machine for accelerated model inference.

![Proxmox node overview](docs/screenshots/proxmox.webp)

*Figure 1. Proxmox node overview showing six LXC containers and three running virtual machines.*

### 2.3 Guest inventory

| ID | Workload | Type | Purpose |
|---|---|---|---|
| 101 | AdGuard Home | LXC | Network-wide ad blocking, DNS filtering and local DNS records |
| 102 | Tailscale | LXC | Remote network access, subnet routing and exit-node functionality |
| 103 | Monitoring | LXC | Prometheus, Grafana and Uptime Kuma |
| 104 | Web host | LXC | Docker, Caddy, Nginx, Portainer and web applications |
| 105 | File server | LXC | Samba-based shared storage |
| 106 | Homelable | LXC | Visual infrastructure and service map |
| 203 | AI server | VM | GPU-enabled Ollama and Open WebUI |
| 205 | Wazuh server | VM | Central security monitoring and agent management |
| 206 | OPNsense | VM | Firewall and routing between networks |

These nine guests share a single node, so their combined resource demands must stay within the physical system's limits.

---

## 3. Network architecture and segmentation

### 3.1 Design

The existing **Orange ISP router** remains the primary home router. Proxmox connects to that network, while OPNsense provides a separate internal lab segment.

![Homelab network architecture](docs/screenshots/architecture.webp)

*Figure 2. Visual overview of the ISP router, Proxmox, OPNsense and internal service groups. Illustrative service inventory, not a complete packet-flow or firewall-policy specification.*

| Network | Address range | Role |
|---|---|---|
| Home / upstream network | `192.168.11.0/24` | ISP router, Proxmox management, AdGuard and Tailscale |
| Internal service network | `10.10.10.0/24` | Monitoring, web hosting, storage, AI, Wazuh and firewall LAN |
| OPNsense LAN gateway | `10.10.10.1` | Routing and firewall policy for lab guests |

### 3.2 Implementation

1. Internal guests were attached to an isolated Proxmox bridge (`vmbr1`).
2. OPNsense was connected to that segment and to the upstream network through a separate WAN-facing interface on `vmbr0`.
3. Firewall rules were created to govern which upstream devices can reach internal resources and ports.
4. A Tailscale subnet router was added to give remote devices an authenticated path into approved networks.
5. AdGuard DNS records were created so that internal applications resolve by name (for example `grafana.home.arpa` and `wazuh.home.arpa`).

### 3.3 Firewall policy

WAN-side rules were written per service for traffic arriving from the Tailscale host: HTTPS to OPNsense and Caddy, SSH to OPNsense and the web host, SMB to the file server, and selected application ports such as Uptime Kuma and the AI server. This avoids blanket access to the whole lab. The default allow rules on the LAN interface remain in place.

![OPNsense firewall rules](docs/screenshots/firewall.webp)

*Figure 3. OPNsense interface rules showing per-service access paths from the Tailscale host to internal services.*

A firewall rule alone does not prove that every management interface is restricted exclusively to Tailscale, so access control remains an ongoing configuration task (see section 13).

### 3.4 Main challenge: persistent routes

Keeping **routes from upstream devices to `10.10.10.0/24`** working after restarts was the main operational challenge. Persistent routes depend on a stable OPNsense WAN address, ideally assigned through a DHCP reservation on the ISP router.

---

## 4. Private remote access with Tailscale

A dedicated Tailscale container was deployed and enrolled in a private tailnet together with a Linux laptop and mobile devices. It provides two functions:

- **Subnet routing:** makes approved homelab subnets accessible to devices connected to the tailnet.
- **Exit node:** can route a remote device's internet traffic through the home connection when explicitly selected.

![Tailscale machines](docs/screenshots/tailscale.webp)

*Figure 4. Devices enrolled in the private tailnet: the homelab router (subnet router and exit node), a Linux laptop and mobile devices.*

This removes the need to publish services through inbound port forwarding on the ISP router. The design is **private-access oriented**, but full isolation still depends on correctly scoped OPNsense rules, Tailscale access controls and service bind addresses.

---

## 5. Internal DNS with AdGuard Home

**AdGuard Home** was deployed in its own LXC container on the upstream network. It provides **network-wide ad and tracker blocking** through DNS filtering, local name resolution, and a single DNS endpoint usable by home and tailnet devices. Blocking happens at the DNS level, so it covers every device using this resolver without installing anything on them, but it cannot remove ads served from the same domain as the content itself.

Internal `home.arpa` names were created as **DNS rewrites** in AdGuard Home. Every application name resolves to the **Caddy reverse proxy** on the web host (`10.10.10.104`), which then routes the request to the right service by hostname. Services are therefore reached by recognizable names instead of guest IP addresses, and adding a new application only requires a new rewrite and a new Caddy route.

![AdGuard Home DNS rewrites](docs/screenshots/adguard.png)

*Figure 5. AdGuard Home DNS rewrites mapping internal `home.arpa` names to the Caddy reverse proxy.*

The rewrites include `adguard`, `finance`, `grafana`, `homelable`, `opnsense`, `portainer`, `portfolio`, `proxmox`, `status` and `terminator` (the local AI server), with further entries on a second page. Remote name resolution additionally depends on the correct Tailscale DNS configuration.

---

## 6. Web hosting and containers

### 6.1 Implementation

The web-host LXC acts as the application hosting platform. It runs **Docker** workloads managed through **Portainer**, with **Caddy** as the reverse proxy.

| Component | Role |
|---|---|
| Docker | Packages web services and their dependencies into containers |
| Portainer CE | Web interface for managing containers, images, networks and stacks |
| Caddy | Central HTTPS endpoint and reverse proxy for internal hostnames |
| Nginx | Lightweight server for the hosted portfolio/static website |
| Application containers | Environment for additional self-hosted web services |

### 6.2 Request flow

```text
Laptop or phone connected to Tailscale
                  |
          Internal DNS lookup
                  |
           OPNsense policy
                  |
      Caddy reverse proxy (HTTPS)
                  |
         Docker application
        (web UI or web server)
```

Caddy provides one shared entry point for multiple apps, so each application's port does not need its own bookmark. Docker keeps application dependencies separated and Portainer simplifies day-to-day management.

The deployment uses **internal HTTPS certificates**. Devices must trust the internal certificate authority to avoid browser warnings, and this should not be confused with publicly trusted internet hosting.

---

## 7. Local AI with GPU passthrough

The AI server was built as a dedicated Ubuntu virtual machine with the **RTX 3060 12 GB** assigned through PCIe GPU passthrough. The software stack consists of:

- **Ollama**, to serve language models locally.
- **Open WebUI**, to provide a browser-based chat interface.
- **NVIDIA GPU acceleration**, to offload compatible model computation from the CPU.

![Open WebUI local AI chat](docs/screenshots/local-ai.webp)

*Figure 5. Open WebUI interacting with a locally hosted qwen3.5:9b model.*

This allows experimenting with local inference and model management without sending every prompt to a cloud service. Actual privacy still depends on installed integrations, model configuration and data-handling choices. The demonstrated capability is local chat inference. Any model-generated text describing automation features is not evidence that such tools have been connected.

---

## 8. Observability with Prometheus and Grafana

The monitoring LXC consolidates infrastructure telemetry. **Prometheus** collects time-series metrics and **Grafana** turns them into dashboards for troubleshooting and capacity planning.

### 8.1 Host-level monitoring

A Node Exporter dashboard gives an operating-system view of the Proxmox host: CPU activity, memory, disk use, network traffic and uptime. It is used to spot trends in resource consumption, storage pressure and network throughput.

![Grafana Node Exporter dashboard](docs/screenshots/grafana-node.webp)

*Figure 6. Grafana Node Exporter dashboard for the Proxmox host.*

### 8.2 VM and container monitoring

A separate Proxmox-oriented dashboard exposes guest information through an exporter that reads the Proxmox API. This makes it easier to tell **overall host usage** apart from **resource consumption by individual services**.

![Grafana Proxmox guest dashboard](docs/screenshots/grafana-guests.webp)

*Figure 7. Grafana Proxmox guest dashboard showing VM/LXC state and resource allocation.*

### 8.3 Observation

At capture time, host RAM usage was around **84%** and the Wazuh VM was using over **90% of its allocated memory**. These point-in-time readings do not prove a fault, but they make memory monitoring important before adding new workloads.

---

## 9. Service availability with Uptime Kuma

**Uptime Kuma** was configured with simple availability checks for eight services: AdGuard DNS, OPNsense, Proxmox, Samba, the Tailscale LXC, the AI server, Wazuh and the web server. At capture time all eight were in the "Up" state.

![Uptime Kuma dashboard](docs/screenshots/uptime-kuma.webp)

*Figure 8. Uptime Kuma availability dashboard with eight monitored services.*

It complements Grafana:

- Grafana answers **"How is the system performing?"**
- Uptime Kuma answers **"Is the endpoint responding?"**

A passing uptime check does not guarantee that all of a service's functions are healthy, which is why availability checks and deeper metrics are used together.

---

## 10. Security monitoring with Wazuh

A **Wazuh** server VM was deployed as the centralized security-monitoring platform. Agents were installed on the Proxmox host, network services, Linux guests and OPNsense, and forward endpoint information to the manager. At capture time, eight active agents were enrolled: six Debian systems (the Proxmox host and five LXC guests), one Ubuntu system (the AI server) and one FreeBSD system (OPNsense).

![Wazuh endpoint agents](docs/screenshots/wazuh.webp)

*Figure 9. Wazuh endpoints dashboard showing eight active monitored agents.*

Depending on manager and agent configuration, this telemetry supports log collection, integrity monitoring, endpoint inventory and alert investigation.

The OPNsense environment also made it possible to experiment with **Suricata** network intrusion detection. A controlled Suricata test alert was used to validate the path into Wazuh. Detection coverage still depends on active sensors, rules and the traffic they actually see.

```text
Endpoint / firewall / network sensor
                 |
            Security events
                 |
             Wazuh Manager
                 |
       Detection, search, analysis
```

The goal was not to claim a fully staffed SOC or guaranteed threat detection, but to practice deploying sensors, centralizing events, troubleshooting agent connectivity and investigating alerts.

---

## 11. Shared storage and service map

### 11.1 Samba file server

A separate LXC hosts an **SMB/Samba** shared folder, providing basic network file storage and a place to practice Linux permissions, authentication, shares and private network access. It is not a replacement for an independent backup strategy.

### 11.2 Homelable service map

**Homelable** provides the visual service topology shown in Figure 2. It documents logical dependencies between the ISP router, hypervisor, firewall, internal guests and application groups, and serves as an easier entry point than a raw list of IP addresses.

---

## 12. Challenges and lessons learned

| Decision or challenge | Rationale / lesson |
|---|---|
| One physical host | Lower cost and power usage, at the expense of a single point of failure |
| LXC + VM mix | Lightweight hosting where possible, dedicated virtual kernels where useful |
| Dedicated OPNsense network | Experiment with segmentation and explicit firewall policies |
| Tailscale for access | Remote connectivity without relying on inbound router port forwarding |
| Persistent routes | Network paths must survive reboots and DHCP address changes |
| Separate monitoring methods | Metrics, uptime checks and security alerts answer different questions |
| GPU passthrough | Local model inference using existing hardware |
| Caddy + Docker | Consolidated application access and simpler deployment management |

---

## 13. Results, limitations and future work

### 13.1 Results

- Nine guests (six LXC containers, three VMs) run on a single Proxmox node.
- Lab workloads are segmented behind OPNsense on `10.10.10.0/24`, separate from the home network.
- Internal services are reachable remotely through Tailscale without inbound port forwarding.
- Metrics (Prometheus/Grafana), availability (Uptime Kuma) and security events (Wazuh) are collected in three complementary systems.
- A GPU-accelerated local AI stack is operational.

### 13.2 Limitations and next steps

- **Reliability:** validate persistent routing and DHCP reservations; document recovery after a power outage.
- **Memory capacity:** review Wazuh memory consumption and overall host headroom before adding services.
- **Patching:** align agent versions (the OPNsense Wazuh agent is one patch release behind the others) and keep Tailscale clients current.
- **Backups:** add tested, off-host backups of Proxmox guests and important application data.
- **Access control:** audit firewall policies, exposed listening ports, management interfaces and tailnet ACLs.
- **Security detection:** expand test cases, validate alert quality and document response procedures.
- **Automation:** move repeatable configuration into version-controlled scripts or infrastructure-as-code.
- **Documentation:** maintain service ownership, data locations, recovery steps and a sanitized configuration inventory.

---

## 14. Conclusion

This project delivered a working multi-service homelab on a single physical server, combining virtualization, network segmentation, private remote access, observability, security monitoring, local AI and web hosting. Beyond the individual services, the main outcome was practical experience in how these layers depend on each other: routing stability, DNS, firewall policy, telemetry and capacity planning all affect one another. The remaining work is mostly about hardening and resilience (backups, access-control audits, automation and recovery documentation) rather than new features.

*Technologies: Proxmox · OPNsense · Tailscale · AdGuard Home · Docker · Caddy · Prometheus · Grafana · Uptime Kuma · Wazuh · Ollama · Open WebUI · Samba*

---

## Appendix A: List of figures

All figures are stored in `docs/screenshots/`.

| Figure | Section | File | Content |
|---|---|---|---|
| 1 | 2.2 | `proxmox.webp` | Proxmox node overview with six LXC containers and three VMs |
| 2 | 3.1 | `architecture.webp` | Homelable network map: ISP router, Proxmox, OPNsense, service groups |
| 3 | 3.3 | `firewall.webp` | OPNsense interface rules |
| 4 | 4 | `tailscale.webp` | Tailscale admin console: enrolled machines |
| 5 | 7 | `local-ai.webp` | Open WebUI chat with the local model |
| 6 | 8.1 | `grafana-node.webp` | Grafana Node Exporter dashboard |
| 7 | 8.2 | `grafana-guests.webp` | Grafana Proxmox guest dashboard |
| 8 | 9 | `uptime-kuma.webp` | Uptime Kuma dashboard |
| 9 | 10 | `wazuh.webp` | Wazuh agents overview |

```text
homelab/
├── README.md
└── docs/
    └── screenshots/
        ├── proxmox.webp
        ├── architecture.webp
        ├── firewall.webp
        ├── tailscale.webp
        ├── local-ai.webp
        ├── grafana-node.webp
        ├── grafana-guests.webp
        ├── uptime-kuma.webp
        └── wazuh.webp
```

