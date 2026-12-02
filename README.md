[![CCNA Lab 01 — IPv4 Addressing & VLSM Subnetting](assets/banner.svg)](assets/banner.svg)

![domain](https://img.shields.io/badge/BLOCK-192.168.1.0%2F24-00e5ff?style=for-the-badge&labelColor=010b0e)
![method](https://img.shields.io/badge/METHOD-VLSM-ffb703?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/PLATFORM-Cisco%20Packet%20Tracer-0078d4?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/AUTHOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### Lab 01 — IPv4 Addressing & VLSM Subnetting

*GreenLeaf Retail has one small office and one IP block to work with. Sales and Warehouse need to be kept on separate subnets, sized correctly for how many devices they actually have — no wasted addresses, no guessing.*

---

## `0x00` — Scenario

**GreenLeaf Retail** has just been handed a single block, **192.168.1.0/24**, for its one-office network. Two departments need their own subnet:

- **Warehouse** — up to 20 devices (handhelds, inventory terminals, a couple of PCs)
- **Sales** — up to 10 devices (PCs, a receipt printer)

As the network administrator, the task is to calculate properly sized subnets using **VLSM (Variable Length Subnet Masking)** instead of blindly splitting the block in half, assign addresses to every host, and prove the subnetting is correct by testing connectivity. No router is used in this lab on purpose — the goal is to isolate the addressing concept before routing gets introduced in a later lab.

---

## `0x01` — Objectives

- [ ] Calculate host requirements per department
- [ ] Apply VLSM to carve 192.168.1.0/24 into right-sized subnets
- [ ] Identify network address, broadcast address, and usable range for each subnet
- [ ] Assign static IP addresses to every PC
- [ ] Verify PCs on the same subnet can ping each other
- [ ] Confirm PCs on different subnets **cannot** ping each other (no router yet — expected)

---

## `0x02` — Devices

| Device | Quantity |
|---|---|
| Cisco 2960 Switches | 2 |
| PCs | 6 |

---

## `0x03` — Topology

[![GreenLeaf Retail subnetting topology](assets/topology.svg)](assets/topology.svg)

🟢 same-subnet link (works) &nbsp;·&nbsp; 🟠 cross-subnet (no router = fails, by design)

---

## `0x04` — VLSM Calculation

| Department | Hosts needed | Subnet mask | Block | Usable range | Broadcast |
|---|---|---|---|---|---|
| Warehouse | 20 | /27 (30 usable) | 192.168.1.0/27 | .1 – .30 | 192.168.1.31 |
| Sales | 10 | /28 (14 usable) | 192.168.1.32/28 | .33 – .46 | 192.168.1.47 |
| *(unused)* | — | — | 192.168.1.48/28 and up | reserved for growth | — |

**Why VLSM instead of an equal split:** splitting /24 into two equal /25s would waste well over a hundred addresses on each side for departments that only need 10–20 hosts. VLSM sizes each subnet to what's actually needed and leaves the rest of the block free for future departments.

---

## `0x05` — IP Addressing

| Device | Subnet | IP Address | Subnet Mask |
|---|---|---|---|
| PC1 | Sales | 192.168.1.33 | 255.255.255.240 (/28) |
| PC2 | Sales | 192.168.1.34 | 255.255.255.240 (/28) |
| PC3 | Sales | 192.168.1.35 | 255.255.255.240 (/28) |
| PC4 | Warehouse | 192.168.1.1 | 255.255.255.224 (/27) |
| PC5 | Warehouse | 192.168.1.2 | 255.255.255.224 (/27) |
| PC6 | Warehouse | 192.168.1.3 | 255.255.255.224 (/27) |

> No default gateway is configured in this lab — there's no router yet, so it isn't needed for same-subnet communication.

---

## `0x06` — Configuration Steps

### Step 1 — Place the devices
In Packet Tracer, add:
- 2x Cisco 2960 switches (`SW-Sales`, `SW-Warehouse`)
- 6x PCs (`PC1`–`PC6`)

### Step 2 — Cable everything
- `PC1`, `PC2`, `PC3` → `SW-Sales` ports `Fa0/1`, `Fa0/2`, `Fa0/3` (copper straight-through)
- `PC4`, `PC5`, `PC6` → `SW-Warehouse` ports `Fa0/1`, `Fa0/2`, `Fa0/3` (copper straight-through)
- **Do not connect the two switches to each other.** The two departments are kept physically separate on purpose at this stage — there's no router yet, so there'd be nothing to route between them anyway.

### Step 3 — Name each switch (optional, but good practice)
On `SW-Sales`:
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-Sales
SW-Sales(config)# exit
SW-Sales# copy running-config startup-config
```
Repeat on the second switch with `hostname SW-Warehouse`.

### Step 4 — Configure IP addressing on each PC
On every PC: **Desktop → IP Configuration → Static**, then enter the values from the addressing table in `0x05`. Example for `PC1`:
```
IP Address:      192.168.1.33
Subnet Mask:      255.255.255.240
Default Gateway:   (leave blank — no router in this lab)
```
Repeat for `PC2`–`PC6` using their own address and the correct mask for their subnet (`/28` for Sales, `/27` for Warehouse).

### Step 5 — Save and double-check
- Confirm each switch shows all connected ports as `up/up` (green link lights in Packet Tracer)
- Re-open each PC's IP Configuration to confirm the values saved correctly

---

## `0x07` — Verification

```
PC1> ping 192.168.1.34      -> success (same subnet, Sales)
PC4> ping 192.168.1.2       -> success (same subnet, Warehouse)
PC1> ping 192.168.1.1       -> fails   (different subnet, no router)
```

- [ ] Same-subnet pings succeed within Sales
- [ ] Same-subnet pings succeed within Warehouse
- [ ] Cross-subnet pings fail as expected, confirming the subnets are genuinely separate broadcast domains

---

## `0x08` — Key Concepts Practiced

| Concept | Where it's used |
|---|---|
| Binary/decimal conversion | Calculating subnet masks and ranges |
| VLSM | Sizing Warehouse (/27) and Sales (/28) from one /24 |
| Network vs. broadcast address | Identifying usable ranges per subnet |
| Broadcast domains | Explaining why cross-subnet pings fail without a router |

---

## `0x09` — What's Next

This lab deliberately stops before routing. The natural follow-up is **lab07 — Inter-VLAN Routing (Router-on-a-Stick)** or **lab14 — Static Routing**, where a router gets added so Sales and Warehouse can finally reach each other, once the addressing foundation here is solid.

---

## `0x10` — Repository Structure

```
CCNA-Lab-01-IPv4-Subnetting/
├── README.md
├── CCNA-Lab-01-IPv4-Subnetting.pkt
└── assets/
    ├── banner.svg
    └── topology.svg
```

---

🧮 Cisco Packet Tracer lab · VLSM subnetting fundamentals · for learning purposes only
Maintained by **A-straya**

