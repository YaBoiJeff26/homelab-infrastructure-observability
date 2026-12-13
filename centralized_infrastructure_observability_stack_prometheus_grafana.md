# Centralized Infrastructure & Firewall Observability Stack (Prometheus + Grafana v13.4.0)

## 1. Metadata & Context
* **Project Name:** Centralized Time-Series Infrastructure & Edge Firewall Observability Stack
* **Author / Role:** Arkana Asa Andoko — Service Support & IT Infrastructure Engineer
* **Environment:** Virtualized Home Lab (Proxmox VE on Lenovo ThinkCentre M70t — Intel i5-10400, 16 GB DDR4)
* **Core Technology Stack:** Grafana OSS v13.4.0, Prometheus TSDB, Node Exporter (Linux & FreeBSD `os-node_exporter`), Debian 12 LXC, PromQL, Systemd
* **Deployment Status:** Phase 1 Operational (Pull-Based Metrics Scraping, Unified Dashboards & Custom FreeBSD PromQL Telemetry Active)
* **Last Updated:** December 2026

---

## 2. Executive Summary (Manager View)
This project established a centralized, lightweight **Time-Series Infrastructure Observability Stack** across a multi-OS virtualized home lab environment without incurring additional hardware or licensing costs. By deploying a bare-metal **Prometheus** and **Grafana v13.4.0** monitoring engine inside a dedicated **Debian 12 LXC container (`192.168.18.7`)** and instrumenting both the **Proxmox VE hypervisor (Debian Linux)** and **OPNsense edge firewall (FreeBSD)** with interface-hardened **Node Exporters**, the infrastructure achieved **100% real-time hardware, OS, and network interface telemetry visibility** within a lean **1.5 GB RAM footprint**. Cross-OS metric schema discrepancies between FreeBSD and Linux templates were resolved by engineering custom **PromQL** telemetry panels, creating a production-grade foundation for automated `up == 0` alerting and centralized firewall syslog aggregation.

---

## 3. Problem & Constraints
* **Fragmented Host & Firewall Telemetry:** Prior to deployment, hypervisor health (`Proxmox VE`) and edge gateway performance (`OPNsense`) were monitored manually via separate web consoles, lacking unified historical trend analysis or automated service-down detection.
* **Single-Node Memory & Storage Contention:** Operating on a shared 16 GB RAM host alongside active workloads (`OPNsense`, `Immich`, `Kali Linux`, `Pi-hole`) prohibited heavy JVM-based observability stacks (e.g., full ELK/Elasticsearch requiring 4–8 GB RAM) and required strict storage tiering between the 128 GB hypervisor boot SSD and the 256 GB guest workload SSD.
* **Cross-OS Metric Schema Mismatch (FreeBSD vs. Linux):** Standard community Grafana dashboards (ID `1860`) rely on Linux kernel memory metrics (`MemAvailable`), resulting in `No data` / `N/A` rendering for FreeBSD-based OPNsense memory utilization despite successful metric ingestion.
* **Zero-Trust LAN Exposure Requirements:** Exposing unauthenticated exporter endpoints (`:9100`) or monitoring UIs (`:3000`) across all interfaces (`0.0.0.0`) posed unnecessary attack surface risks near the WAN edge.

---

## 4. Architecture Flow

### Pull-Based Observability Pipeline
```mermaid
flowchart LR
    subgraph TARGETS ["Monitored Infrastructure Targets"]
        OPN["OPNsense Edge Firewall (192.168.18.1)<br/>• OS: FreeBSD<br/>• os-node_exporter (192.168.18.1:9100)<br/>• Collectors: cpu, meminfo, filesystem, netdev, pf"]
        PVE["Proxmox VE Hypervisor (192.168.18.2)<br/>• OS: Debian Linux<br/>• prometheus-node-exporter (192.168.18.2:9100)<br/>• Full Linux Kernel & Disk I/O Metrics"]
    end

    subgraph MON_LXC ["Monitoring LXC Container — Debian 12 (192.168.18.7)"]
        PROM["Prometheus TSDB (192.168.18.7:9090)<br/>• Pull-Based Scraper (15s Interval)<br/>• 15-Day Storage Retention Policy<br/>• Self-Monitoring Target"]
        GRAF["Grafana OSS v13.4.0 (0.0.0.0:3000)<br/>• Dashboard ID 1860 (Linux/Hypervisor)<br/>• Custom PromQL Panels (FreeBSD RAM)<br/>• Alerting Engine (Planned: up == 0)"]
    end

    ADMIN["IT Operations / Engineer Workstation<br/>LAN Subnet (192.168.18.21–.25)"]

    PROM -->|"HTTP Scrape /metrics (15s)"| OPN
    PROM -->|"HTTP Scrape /metrics (15s)"| PVE
    PROM -->|"Internal Scrape (15s)"| PROM
    GRAF -->|"PromQL Queries (http://192.168.18.7:9090)"| PROM
    ADMIN -->|"Web UI Dashboard & Explore (:3000)"| GRAF
```

### Infrastructure Resource & Network Allocation (`192.168.18.0/24`)
| Component | Host / IP Binding | Compute & Storage Allocation | Security & Governance Controls |
| :--- | :--- | :--- | :--- |
| **Monitoring LXC (`monitoring`)** | `192.168.18.7/24` (Gateway `.1`, DNS `.6`) | `1 vCPU`, `1,536 MB RAM`, `10 GiB` on **256 GB SATA SSD** | Bare-metal `apt`/`systemd` deployment (zero container daemon overhead); 15-day TSDB retention cap. |
| **Prometheus Server** | `192.168.18.7:9090` | Managed via `systemd` (`prometheus.service`) | Explicitly bound to LAN IP (`--web.listen-address=192.168.18.7:9090`), eliminating loopback/wildcard exposure. |
| **Grafana OSS v13.4.0** | `192.168.18.7:3000` | Managed via `systemd` (`grafana-server.service`) | Default credentials rotated immediately upon initialization; connected via internal LAN HTTP endpoint. |
| **OPNsense Exporter** | `192.168.18.1:9100` | Native FreeBSD `os-node_exporter` plugin | Bound strictly to LAN interface (`192.168.18.1`), preventingWAN-side metric enumeration. |
| **Proxmox Exporter** | `192.168.18.2:9100` | Native Debian `prometheus-node-exporter` | Bound strictly to hypervisor management IP (`192.168.18.2:9100`). |

---

## 5. Technical Implementation

### 5.1 Lightweight LXC Provisioning & Storage Tiering
* Provisioned a dedicated **Debian 12 LXC container (`monitoring`)** allocated `1 vCPU`, `1.5 GB RAM`, and `10 GiB` root disk placed specifically on the **256 GB SATA SSD** workload tier—preserving the **128 GB SATA SSD** exclusively for Proxmox VE OS and ISO/container templates.
* Assigned deterministic static IP **`192.168.18.7/24`** within the core infrastructure IPAM block (`.1–.10`), routing through OPNsense (`192.168.18.1`) and resolving internal hostnames via Pi-hole (`192.168.18.6`).
* Selected bare-metal `apt` and `systemd` installation over Docker to eliminate container runtime memory/storage overhead and maximize host RAM headroom.

### 5.2 Interface-Hardened Metric Exporters (`OPNsense` & `Proxmox`)
* **OPNsense Edge Firewall (`192.168.18.1`):** Upgraded firmware packages, installed the native **`os-node_exporter`** plugin, locked the listen address to `192.168.18.1:9100`, and explicitly enabled BSD kernel collectors (`cpu`, `loadavg`, `meminfo`, `filesystem`, `netdev`, and `pf`) to expose interface throughput (`vtnet0`/`vtnet1`) and packet filter telemetry.
* **Proxmox VE Hypervisor (`192.168.18.2`):** Deployed `prometheus-node-exporter` directly on the Debian host and configured `/etc/default/prometheus-node-exporter` with `--web.listen-address=192.168.18.2:9100`, verifying socket isolation via `ss -tulpn`.

### 5.3 Prometheus Scrape Pipeline & Loopback Binding Resolution
* Configured `/etc/prometheus/prometheus.yml` with a **15-second global scrape and evaluation interval** across three static scrape jobs (`prometheus`, `opnsense`, and `proxmox`) and enforced `--storage.tsdb.retention.time=15d` to prevent disk exhaustion.
* **Incident Triage & Fix:** Identified a `"health":"down"` state on the self-monitoring `prometheus` job caused by binding the daemon exclusively to `192.168.18.7:9090` while the scrape config targeted loopback `127.0.0.1:9090`. Updated the target endpoint to `192.168.18.7:9090` and verified `"health":"up"` across all endpoints via Prometheus REST API (`/api/v1/targets`).

### 5.4 Grafana v13.4.0 Visualization & Custom FreeBSD PromQL Engineering
* Installed **Grafana OSS v13.4.0** from the official Grafana APT repository, connected Prometheus (`http://192.168.18.7:9090`) as the primary data source, and imported **Dashboard ID `1860` (*Node Exporter Full*)** for immediate Linux hypervisor visibility.
* **Cross-OS Troubleshooting & Custom PromQL Panel:** Diagnosed why `RAM Used` rendered `No data` for `OPNsense-Firewall` (FreeBSD exports `node_memory_free_bytes`, `node_memory_inactive_bytes`, and `node_memory_size_bytes` instead of Linux `MemAvailable`). Built a custom **Gauge** visualization (`OPNsense RAM Used`) in Grafana using PromQL:
  ```promql
  (1 - ((node_memory_free_bytes{job="opnsense"} + node_memory_inactive_bytes{job="opnsense"}) / node_memory_size_bytes{job="opnsense"})) * 100
  ```
  Successfully surfaced real-time active firewall memory utilization (**`11.7%`**) alongside CPU busy (`2.1%–2.4%`), system load (`4.7%–8.2%`), root filesystem usage (`26.7%`), and interface bandwidth (`vtnet0`/`vtnet1`).

---

## 6. SecOps & Observability Roadmap
* **Phase 2 — Automated L1 Alerting & Incident Simulation:**
  * Configure Grafana **Alert Rules** evaluating **`up == 0`** (10s evaluation interval, 30s pending threshold) integrated with Webhook contact points (Discord/Telegram) to simulate and validate `Normal → Pending → Firing → Resolved` alert lifecycles for 24/7 operational readiness.
* **Phase 3 — Lightweight Firewall Log Aggregation (`Grafana Loki` + `Promtail`):**
  * Deploy **Loki** and **Promtail** (UDP syslog listener on `192.168.18.7:1514`) inside the existing monitoring LXC and configure OPNsense **Remote Syslog (`filterlog`)** forwarding, enabling unified correlation between network traffic spikes and firewall `block`/`pass` events without the RAM penalty of Elasticsearch.

---

## 7. Trade-offs & Tech/Systemic Debt
* **Bare-Metal LXC vs. Containerized Compose Stack:** Chosen bare-metal `apt` deployment inside Debian 12 LXC to minimize RAM/disk overhead and accelerate time-to-production. *Mitigation:* All configurations (`/etc/prometheus/prometheus.yml`, `/etc/default/*`) are declarative and documented for straightforward future migration to Docker Compose if desired.
* **Single Template Limitations Across Heterogeneous OS:** Community dashboard ID `1860` natively targets Linux kernel metrics, leaving Linux-specific panels (e.g., Linux PSI *Pressure*) empty when viewing the FreeBSD OPNsense target. *Mitigation:* Supplemented core panels with custom FreeBSD PromQL gauges (`OPNsense RAM Used`) and reserved ID `1860` primarily for Debian/Linux hosts.
* **Unencrypted Internal HTTP Scraping:** Metric scraping between `192.168.18.7` and targets (`.1`, `.2`) runs over plaintext HTTP within the trusted internal LAN segment. *Mitigation:* All exporter ports (`9100`) and Prometheus (`9090`) are strictly bound to internal LAN IPs and blocked from WAN ingress by OPNsense default deny rules.

---

## 8. Measurable Impact & ROI
* **Unified Multi-OS Infrastructure Visibility:** Consolidated real-time compute, memory, storage, and interface throughput telemetry across both **Proxmox VE (Linux)** and **OPNsense (FreeBSD)** into a single **Grafana v13.4.0** portal with **15-second metric resolution**.
* **Ultra-Lean Resource Footprint:** Delivered full-stack time-series monitoring within a **1.5 GB RAM LXC container** (observing active OPNsense memory at **11.7%** and CPU at **~2.1%–2.4%**), preserving over **85% of host RAM** on the 16 GB ThinkCentre server.
* **Zero-Cost Production Readiness:** Achieved enterprise-grade observability using open-source tooling (`Prometheus` + `Grafana OSS`) with deterministic 15-day TSDB retention and custom PromQL instrumentation, providing direct operational alignment with 24/7 L1/L2 Service Support workflows.

---

## 9. ATS CV Bullets (STAR/XYZ Format)
* **Architected and deployed a centralized, pull-based observability stack using Prometheus and Grafana OSS v13.4.0 on a resource-constrained Proxmox VE home lab**, achieving real-time 15-second telemetry across Linux hypervisor and FreeBSD edge firewall nodes within a 1.5 GB RAM LXC footprint.
* **Hardened metric collection endpoints across Proxmox VE and OPNsense by binding `node_exporter` daemons strictly to internal LAN interfaces (`:9100`)**, eliminating WAN exposure while capturing CPU, filesystem, packet filter (`pf`), and multi-interface network bandwidth metrics.
* **Resolved cross-OS metric schema discrepancies between Linux dashboard templates and FreeBSD kernel telemetry by authoring custom PromQL calculations**, delivering accurate real-time firewall memory utilization (`11.7%`) and unified operational visibility.
* **Established a phased 24/7 incident readiness roadmap incorporating `up == 0` alert lifecycle validation and lightweight Grafana Loki syslog ingestion**, enabling rapid L1 triage, root-cause correlation, and structured ticket escalation.