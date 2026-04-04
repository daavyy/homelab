# 🌌 Davyverse Homelab

A personal homelab built around Proxmox virtualization, Kubernetes (K3s), self-hosted services, and a GitOps-driven workflow. This write-up covers all hardware, hosted services, virtual machines, LXC containers, and networking gear.

---

## 📋 Table of Contents

- [Hardware](#hardware)
  - [Servers](#servers)
  - [Storage](#storage)
  - [Networking](#networking)
- [Services & Virtual Machines](#services--virtual-machines)
  - [LXC Containers — Docker Workloads](#lxc-containers--docker-workloads)
  - [K3s Kubernetes Cluster](#k3s-kubernetes-cluster)
- [Network Architecture](#network-architecture)
- [Repository Structure](#repository-structure)

---

## Hardware

### Servers

| Host | Device | Role |
| --- | --- | --- |
| **Primary Node** | AMD Ryzen 9 5950X · 64GB RAM | Main Proxmox host - PVE2 — K3s control plane, LXC workloads, gaming servers & media server |
| **Compute Node** | AMD Ryzen 9 3900X | Secondary Proxmox host - PVE1 — high-performance LXC workloads, applications & NAS |

### Storage

| Device | Role |
| --- | --- |
| **TrueNAS SCALE** | Primary NAS — virtualized VM on the Proxmox cluster PVE1 ; centralized file storage |

### GPU

| Device | Role |
| --- | --- |
| **NVIDIA ASUS GTX 1080 Ti** | Hardware transcoding for Jellyfin media streaming |

---

## Services & Virtual Machines

### LXC Containers — Docker Workloads

All Docker services run inside dedicated LXC containers with naming scheme 01 for PVE1 and 02 for PVE2 on the Proxmox cluster or have a combined docker LXC container for special use cases. The primary management node is `lxc-docker-admin-01`.

#### lxc-docker-admin-01 — Docker Hub

| Service | Description | Link |
| --- | --- | --- |
| **Portainer** | Web-based Docker management UI for monitoring and managing containers across the homelab. | [portainer.io](https://www.portainer.io) |
| **Dockhand** | My main source for docker environment management. Automated Docker image update tool — keeps containers running on the latest images. | [github.com/linuxserver/docker-docker-compose](https://github.com/nicholaswilde/dockhand) |

#### lxc-monitoring-01 — Monitoring Hub

| Service | Description | Link |
| --- | --- | --- |
| **Prometheus** | Metrics collection and time-series database. Scrapes metrics from all nodes and services. | [prometheus.io](https://prometheus.io) |
| **Grafana** | Visualization and dashboarding platform. Displays Prometheus metrics across the full lab. | [grafana.com](https://grafana.com) |
| **Glances** | Real-time system monitoring — CPU, RAM, disk, and network per node. | [nicolargo/glances](https://github.com/nicolargo/glances) |
| **Uptime Kuma** | Self-hosted uptime monitoring and status page. Tracks availability of all services and sends downtime alerts. | [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) |
| **Speedtest Tracker** | Scheduled internet speed test logging and trending over time. | [alexjustesen/speedtest-tracker](https://github.com/alexjustesen/speedtest-tracker) |
| **Openspeedtest** | Speed test between devices and connection to VPN. | [openspeedtest/Speed-Test](https://github.com/openspeedtest/Speed-Test) |
| **Pulse** | Used for alerts / monitoring my PVE cluster and Proxmox Backup Server. | [rcourtman/pulse](https://github.com/rcourtman/pulse) |


#### lxc-dashboard-01 — Dashboards & Tools

| Service | Description | Link |
| --- | --- | --- |
| **Homepage** | Highly customizable homelab dashboard — central hub for all service links. | [gethomepage.dev](https://gethomepage.dev) |
| **Heimdall** | Application dashboard and launcher for quick access to self-hosted services. | [linuxserver/heimdall](https://github.com/linuxserver/Heimdall) |
| **Code Server** | VS Code in the browser — full development environment accessible from any device. | [coder/code-server](https://github.com/coder/code-server) |
| **Filebrowser** | Web-based file manager for browsing and managing files on the NAS and local storage. | [filebrowser/filebrowser](https://github.com/filebrowser/filebrowser) |
| **Stirling PDF** | Self-hosted PDF manipulation toolkit — split, merge, convert, and edit PDFs in the browser. | [stirling-pdf](https://github.com/Stirling-Tools/Stirling-PDF) |

#### lxc-networking-01 — DNS & Reverse Proxy

| Service | Description | Link |
| --- | --- | --- |
| **Traefik** | Primary reverse proxy and ingress controller. Routes all `*.hl.exampledomain.com` traffic with automatic TLS. Runs at. | [traefik.io](https://traefik.io) |
| **AdGuard Home** | Network-wide DNS resolver with ad and tracker blocking. Handles split-brain DNS for internal `*.hl.exampledomain.com` domains. | [adguard.com](https://adguard.com/en/adguard-home/overview.html) |
| **ddclient** | Dynamic DNS update client — keeps external DNS records in sync with the homelab's public IP. | [ddclient/ddclient](https://github.com/ddclient/ddclient) |

---

### K3s Kubernetes Cluster

A 3-node K3s cluster running on dedicated VMs in Proxmox. Managed via a GitOps workflow using the `k8s-configs` repository mirrored to Forgejo. This is a learning / Test environment no production applications I self-host run on this K3 cluster yet.

| Node | Role |
| --- | --- |
| **node1** | Control Plane |
| **node2** | Worker — app workloads |
| **node3** | Worker — app workloads |

#### Deployed Applications

| App | Description | Link |
| --- | --- | --- |
| **nginx** | Test deployment used for learning rolling updates, rollbacks, and scaling behavior. | [nginx.org](https://nginx.org) |
| **IT Tools** | Collection of developer and sysadmin utilities, self-hosted and accessible via Traefik ingress. | [corentinth/it-tools](https://github.com/CorentinTh/it-tools) |
| **Linkding** | Self-hosted bookmark manager with tagging, search, and browser extension support. | [sissbruecker/linkding](https://github.com/sissbruecker/linkding) |

Kubernetes traffic is routed through **Traefik** as the ingress controller using hostname-based routing.

---

## Network Architecture

| Component | Tool | Notes |
| --- | --- | --- |
| **Internal DNS** | AdGuard Home | Split-brain DNS — resolves `*.hl.exampledomain.com` internally |
| **Reverse Proxy** | Traefik | Ingress for both Docker services and K3s workloads at `lxc-networking-01` |
| **Remote Access** | NetBird | WireGuard-based overlay network for secure remote access |
| **Git & CI/CD** | Forgejo | Self-hosted at `git.hl.exampledomain.com` — primary source of truth, mirrored to GitHub |

---

## Repository Structure

The monorepo is organized by host node to maintain clear deployment boundaries. Infrastructure is managed through a **GitOps workflow** — all changes are committed to Forgejo before being applied.

```
/homelab
├── infrastructure/
│   ├── lxc-docker-admin-01/   # Command Center (Portainer, Dockhand)
│   ├── lxc-monitoring-01/     # Monitoring stack (Prometheus, Grafana, Glances, Uptime Kuma, Speedtest)
│   ├── lxc-dashboard-01/      # Dashboards & tools (Homepage, Heimdall, Code Server, Filebrowser, Stirling PDF)
│   ├── lxc-networking-01/     # DNS & reverse proxy (Traefik, AdGuard Home, ddclient)
|   └── truenas-vm-01/         # NAS and storage VM for all my LXC containers. Dedicated Apps that specifically target the NAS storage (immich, nextcloud, arr's, BIT)
│
└── k3s/
    ├── node1/                 # Control plane manifests
    ├── node2/                 # Worker node app configs
    └── node3/                 # Worker node app configs
```

> Kubernetes manifests are managed in a separate [`k8s-configs`](https://github.com/daavyy/k8s-configs) repository.