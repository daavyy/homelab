# 🌌 Davy Homelab Infrastructure

Welcome to the central repository for the **Davy** homelab. This repository utilizes a GitOps workflow to manage containerized services across a multi-node Proxmox cluster.

## 🛠 Hardware Stack
* **Primary Node:** AMD Ryzen 9 5950X | 64GB RAM | ASUS 1080ti (Gaming, Media & K3s Host)
* **Storage Node:** TrueNAS SCALE (Virtualized VM on node Computer PVE Node)
* **GPU:** NVIDIA ASUS GTX 1080 Ti (Hardware Transcoding for Jellyfin)
* **Compute Node:** AMD Ryzen 9 3900X (High-performance LXC workloads)

## 🌐 Network Architecture
* **Internal DNS:** AdGuard Home (Split-brain DNS for `*hl.domain.com`)
* **Reverse Proxy:** Traefik
* **Remote Access:** NetBird
* **Registry:** Forgejo (Internal Git & CI/CD)

## 📁 Repository Structure
The monorepo is organized by my **Host Node** to ensure clear deployment boundaries.

```text
/homelab
├── infrastructure/            # Production setup
│   ├── lxc-docker-admin-01/   # Command Center (Portainer, Dockhand)
│   ├── lxc-monitoring-01/     # Monitoring Hub for my servers (Glances, Grafana, Prometheus, Pulse, Speedtest, & Uptime Kuma)
|   ├── lxc-dashboard-01/      # Contains all my homepages (Homepage, Heimdall, Code-Server, Filebrowser, StirlingPDF)
|   ├── lxc-networking-01/     # DNS, Reverse Proxy (Traefik, AdguardHome, ddclient)
|
|
├── k3s/       # Created a Kubernetes cluster on my VM'S in Proxmox
|   ├── node1/ # Control Plane for Cluster
|   ├── node2/ # Worker node 1 running apps nginx-test, it-tools and linkding
|   ├── node3/ # Worker node 2 running apps nginx-test, it-tools and linkding
└──
