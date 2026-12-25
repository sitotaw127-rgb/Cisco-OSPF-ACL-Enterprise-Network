# Multi-Branch Enterprise Network: OSPF Dynamic Routing & Extended ACL Security

## 📌 Project Overview
This project demonstrates the design, configuration, and security enforcement of a multi-site enterprise WAN/LAN architecture in **Cisco Packet Tracer**. It connects a **Headquarters (HQ)** and a **Branch Office** using **OSPF (Open Shortest Path First)** dynamic routing and enforces departmental access policies using **Cisco Extended Access Control Lists (ACLs)**.
### Security & Routing Policy
* **Dynamic Routing:** Both routers (`R1` and `R2`) dynamically exchange routing tables within **OSPF Area 0**.
* **Access Control:** The **IT Department (`VLAN 10`)** is permitted to access the Branch Server (`192.168.30.10`), while the **HR Department (`VLAN 20`)** is explicitly blocked (`Destination host unreachable`) from reaching the server.
## 🛠️ Technologies & Protocols Used
* **Simulation Tool:** Cisco Packet Tracer
* **Devices:** 2x Cisco 2911 Routers (`R1`, `R2`), 2x Cisco 2960-24TT Switches (`SW1`, `SW2`), Server-PT (`Server0`), End-User PCs
* **Networking & Security Concepts:**
  * VLAN Segmentation (`VLAN 10` - IT, `VLAN 20` - HR) & IEEE 802.1Q Trunking
  * Inter-VLAN Routing (Router-on-a-Stick)
  * **OSPF (Single-Area OSPF Area 0)** Dynamic Routing
  * **Extended Access Control Lists (ACL 100)** applied outbound near the traffic source
## 🗺️ Network Topology
![Network Topology](topology.png)
## 📊 IP Addressing & Routing Scheme

| Device | Interface | VLAN / Link | Role / Network | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 (HQ)** | `Gig0/0.10` | VLAN 10 | IT Gateway | `192.168.10.1` | `255.255.255.0` | N/A |
| **R1 (HQ)** | `Gig0/0.20` | VLAN 20 | HR Gateway | `192.168.20.1` | `255.255.255.0` | N/A |
| **R1 (HQ)** | `Gig0/1` | WAN Link | HQ-to-Branch Link | `10.0.0.1` | `255.255.255.252` | N/A |
| **R2 (Branch)** | `Gig0/1` | WAN Link | Branch-to-HQ Link | `10.0.0.2` | `255.255.255.252` | N/A |
| **R2 (Branch)** | `Gig0/0` | Branch LAN | Server Gateway | `192.168.30.1` | `255.255.255.0` | N/A |
| **Server0** | `FastEthernet0` | Branch LAN | File / Web Server | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` |
| **PC0** | `FastEthernet0` | VLAN 10 | IT Workstation | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **PC1** | `FastEthernet0` | VLAN 20 | HR Workstation | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
## ⚙️ Key Configuration Highlights

### 1. HQ Switch (`SW1`)
* Configured `VLAN 10` (IT) and `VLAN 20` (HR) on `Fa0/1` and `Fa0/2`, and enabled **802.1Q Trunking** on `Gig0/1`.
*(See [`sw1-config.txt`](sw1-config.txt))*

### 2. HQ Router (`R1`) — Inter-VLAN, OSPF & Extended ACL
* Configured Router-on-a-Stick sub-interfaces (`Gig0/0.10`, `Gig0/0.20`) and WAN interface (`Gig0/1`).
* Advertised local LANs and the `/30` WAN subnet into **OSPF Process 1 (Area 0)**.
* Created **Extended ACL 100** to deny traffic from HR (`192.168.20.0/24`) to `192.168.30.10` while permitting all other IP traffic, applied outbound on `Gig0/1`.
*(See [`r1-config.txt`](r1-config.txt))*

### 3. Branch Router (`R2`) — OSPF Routing
* Configured LAN (`Gig0/0`) and WAN (`Gig0/1`) interfaces and advertised `192.168.30.0/24` and `10.0.0.0/30` into **OSPF Area 0**.
*(See [`r2-config.txt`](r2-config.txt))*

## ✅ Verification & Security Testing

### 1. IT Department Access (`PC0` — Permitted)
Verified that `PC0` (`192.168.10.10`) successfully reaches `Server0` (`192.168.30.10`) across the OSPF-routed WAN link.
![IT Access Permitted](it-permit-test.png)

### 2. HR Department Access (`PC1` — Blocked by ACL)
Verified that before applying the ACL, `PC1` (`192.168.20.10`) could reach the server via OSPF, and after applying **ACL 100**, traffic is blocked (`Destination host unreachable`).
![HR Access Denied](hr-deny-test.png)
## 📂 Repository Files
* [`ospf-acl-project.pkt`](ospf-acl-project.pkt) — Cisco Packet Tracer simulation file.
* [`r1-config.txt`](r1-config.txt) — Running configuration for `R1` (HQ Router).
* [`r2-config.txt`](r2-config.txt) — Running configuration for `R2` (Branch Router).
* [`sw1-config.txt`](sw1-config.txt) — Running configuration for `SW1` (HQ Switch).
* [`topology.png`](topology.png) — Screenshot of the network diagram.
* [`it-permit-test.png`](it-permit-test.png) — Ping verification showing IT access permitted.
* [`hr-deny-test.png`](hr-deny-test.png) — Ping verification showing HR access blocked by Extended ACL.
