# CCNA-Lab-01-Basic-Network
A basic enterprise network connecting two LANs using Cisco routers and switches.


##  Overview

This lab demonstrates the configuration of a basic enterprise network connecting two Local Area Networks (LANs) through two Cisco routers using static routing. The objective is to establish end-to-end communication while practicing essential Cisco IOS configuration commands.

---

##  Objectives

* Build a basic enterprise network
* Configure router interfaces
* Configure switch management interfaces
* Assign IPv4 addresses
* Configure static routing
* Verify connectivity between both LANs

---

## Devices Used

| Device       | Quantity |
| ------------ | -------: |
| Cisco Router |        2 |
| Cisco Switch |        2 |
| PC           |        2 |

---

##  IP Addressing

| Device | Interface | IP Address       |
| ------ | --------- | ---------------- |
| PC1    | NIC       | 192.168.10.10/24 |
| R1     | G0/0      | 192.168.10.1/24  |
| R1     | G0/1      | 10.0.0.1/30      |
| R2     | G0/1      | 10.0.0.2/30      |
| R2     | G0/0      | 192.168.20.1/24  |
| PC2    | NIC       | 192.168.20.10/24 |

---

##  Configuration

* Configure router interfaces
* Configure switch basic settings
* Configure static routes
* Save the configuration
* Verify interface status

---

##  Verification

* Successful ping from **PC1** to **PC2**
* Interfaces are in the **up/up** state
* Static routes are correctly installed
* End-to-end connectivity is achieved

---

##  Technologies

* Cisco IOS
* IPv4 Addressing
* Static Routing
* Cisco Packet Tracer

---

##  Skills Gained

* Basic router configuration
* Switch configuration
* IPv4 addressing
* Static routing
* Network verification
* Troubleshooting fundamentals

---

##  Repository Contents

```text
CCNA-Lab-01-Basic-Network/
├── README.md
├── Basic-Network.pkt
├── configs/
│   ├── R1.txt
│   ├── R2.txt
│   ├── SW1.txt
│   └── SW2.txt
└── screenshots/
    └── ping-test.png
```
