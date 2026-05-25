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

## 📐 Core Engineering & Implementation Protocol

### 1. VLAN Matrix & VLSM Subnet Architecture (Access Layer Integration)
To eliminate large broadcast domains and transition away from legacy Layer 3 routing at the access ports, the access fabric separates endpoints into 8 distinct departmental domains via Layer 2 isolation profiles (Configured dynamically via `Ansible-JR7` using specialized console macros):

| Switch Reference | Segment VLAN ID | Domain Identity | SVI Segment Matrix | Target Edge Port |
| :--- | :--- | :--- | :--- | :--- |
| **ESW7** | VLAN 7 | Computing | 10.1.7.0 /24 | FastEthernet 1/2 |
| **ESW8** | VLAN 8 | Technology | 10.1.8.0 /24 | FastEthernet 1/2 |
| **ESW9** | VLAN 9 | Agriculture | 10.1.9.0 /24 | FastEthernet 1/2 |
| **ESW10** | VLAN 10 | Engineering | 10.1.10.0 /24 | FastEthernet 1/2 |
| **ESW11** | VLAN 11 | AppliedScience | 10.2.11.0 /24 | FastEthernet 1/2 |
| **ESW12** | VLAN 12 | Management | 10.2.12.0 /24 | FastEthernet 1/2 |
| **ESW13** | VLAN 13 | Medicine | 10.2.13.0 /24 | FastEthernet 1/2 |
| **ESW14** | VLAN 14 | SocialScience | 10.2.14.0 /24 | FastEthernet 1/2 |

---

### 2. High Availability Fabric Core (HSRP & Link Aggregation)
* **Out-of-Band Management Fabric (VLAN 99):** Standardized across all 16 active network components to establish secure, isolated administrative access profiles (`managementVLAN`), facilitating headless SSH engine connections.
* **Cross-Backbone Link Bundling (EtherChannel):** Inter-Distribution switches (e.g., `ESW4` to `ESW3`) aggregate multiple physical interfaces into a singular logical link-bundle (`channel-group 1 mode on`). This ensures high-throughput backbone transit loops that prevent Spanning Tree Protocol (STP) convergence transitions from shutting down active cross-sectional pipelines.
* **Gateway Redundancy (HSRP):** Distribution switch clusters share single Virtual Gateway Addresses (`standby` matrices) to protect edge-facing subnets against localized hardware faults or distribution platform disruptions.

---

### 3. Centralized Node Telemetry Infrastructure (`syslog-ng`)
Rather than relying on localized console screen-scraping to read log alerts, all 16 endpoints are configured via automation to transmit infrastructure events upstream:
* **Transmission Profile:** Encapsulated UDP packets targeting port `10514` on the host machine interface loop (`192.168.122.1`).
* **Telemetry Aggregator:** Handled natively on the host workstation via a dedicated `syslog-ng` processing engine splitting telemetry records into separate directory logs dynamically (`/syslog/$HOST/debug.log`).
