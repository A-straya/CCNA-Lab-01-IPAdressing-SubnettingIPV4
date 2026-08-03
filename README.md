# CCNA-Lab-01-Basic-Network
A basic enterprise network connecting two LANs using Cisco routers and switches.
# CCNA Lab 01 – Basic Network

##  Overview

This lab demonstrates how to build a simple enterprise network using two routers, two switches, and two end devices. The objective is to establish communication between two different LANs through static routing.

---

##  Network Topology
      ```mermaid
graph LR

PC1["💻 PC1
192.168.10.10/24"]

SW1["🖧 SW1"]

R1["🛣️ R1
G0/0: 192.168.10.1
G0/1: 10.0.0.1"]

R2["🛣️ R2
G0/0: 192.168.20.1
G0/1: 10.0.0.2"]

SW2["🖧 SW2"]

PC2["💻 PC2
192.168.20.10/24"]

PC1 --- SW1
SW1 --- R1
R1 ---|"10.0.0.0/30"| R2
R2 --- SW2
SW2 --- PC2
```

---

##  Devices

- 2 Cisco Routers
- 2 Cisco Switches
- 2 PCs

---

##  IP Addressing

| Device | Interface | IP Address |
|---------|-----------|------------|
| PC1 | NIC | 192.168.10.10/24 |
| R1 | G0/0 | 192.168.10.1/24 |
| R1 | G0/1 | 10.0.0.1/30 |
| R2 | G0/1 | 10.0.0.2/30 |
| R2 | G0/0 | 192.168.20.1/24 |
| PC2 | NIC | 192.168.20.10/24 |

---

##  Configuration

- Configure router interfaces
- Configure switch management interfaces
- Configure static routes
- Save configurations

---

##  Verification

- Successful ping between PC1 and PC2
- Verify routing table
- Verify interface status

---

## Skills Learned

- Cisco IOS
- IPv4 Addressing
- Static Routing
- Basic Enterprise Networking
- Troubleshooting

---

##  Outcome

The network achieved successful end-to-end communication using static routing between two LANs.
