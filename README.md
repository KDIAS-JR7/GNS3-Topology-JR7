# 🗺️ Multi-Tier Enterprise Fabric Simulation (GNS3)

Welcome to the infrastructure blueprint repository of my network testing fabric. This repository maintains the structural design data (`project.gns3`) and network topology maps for a redundant, multi-layered enterprise simulation environment. 

This infrastructure architecture acts as the official target environment for the automation pipelines found in my companion repository: [Ansible-JR7](https://github.com/KDIAS-JR7/Ansible-JR7).

---

## 📐 Network Architecture Design

![Network Topology Diagram](./documentation/network_diagram.jpg)

The network profile simulates a standard corporate distributed infrastructure split across three distinct functional tiers:

### 1. Edge & WAN Gateway Layer (`R1`, `R2`)
* **Purpose:** Handles external border gateway translations and upstream provider handoffs.
* **Integrations:** Dual-homed NAT and Cloud engine nodes simulating live interfaces to look up external telemetry.
* **Automation Targets:** Validates edge-layer NTP synchronization matrices, clock offsets, and boundary configurations.

### 2. Core / Distribution Fabric Layer (`ESW1` – `ESW6`)
* **Purpose:** Acts as the high-speed transit switching matrix managing cross-backbone operations.
* **Design Control:** Provides an ideal staging environment for stress-testing Inter-VLAN routing, high-availability Spanning-Tree loops, and dynamic trunk link controls.
* **Automation Targets:** Provisions dynamic routing configurations (OSPF) and gateway link redundancies.

### 3. Access Layer & End-Device Matrix (`ESW7` – `ESW14`)
* **Purpose:** Delivers localized endpoint presentation blocks mapped to segregated broadcast domains.
* **Topology:** Connects down directly to active Virtual PC Simulator nodes (`PC1` through `PC8`) to audit end-to-end state behavior.
* **Automation Targets:** Automates real-time switchport provisioning, VLAN assignments, default gateways, and interface safety bouncing.

---

## 🤖 Companion Automation Toolkit

This infrastructure is fully modeled to react to automated deployment frameworks. To see the Ansible configurations, structured resource tasks, and playbooks used to provision and audit this exact layout, visit:

👉 **[Ansible-JR7 (Enterprise Automation Repository)](https://github.com/KDIAS-JR7/Ansible-JR7)**

---
*Designed and maintained under the personal brand portfolio framework of KDIAS-JR7.*
