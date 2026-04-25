# 🔐 Switch Security for Unused Ports & EtherChannel
> Cisco Packet Tracer Lab | VLAN Segmentation · EtherChannel (LACP) · Native VLAN Hardening · Unused Port Security

---

## 📌 Project Overview

This project demonstrates a **secure Layer 2 network design** built in **Cisco Packet Tracer 8.2.2**. It covers real-world switch hardening techniques including VLAN segmentation, EtherChannel bundling, native VLAN reassignment, and unused port lockdown — all configured manually via CLI.

---

## 🖥️ Topology Summary

```
[VLAN 20 IT]   [VLAN 10 HR]          [VLAN 10 HR]   [VLAN 20 IT]
  PC3, PC12     PC10,PC11,PC13          PC8,PC9,PC14   PC6,PC7,PC15
       \              /                       \              /
        \            /                         \            /
         [ Switch0 (2960-24TT) ] ══════ [ Switch1 (2960-24TT) ]
              EtherChannel Po1 (LACP - Fa0/1-3)
         
[VLAN 99 HACKER]                            [VLAN 99 HACKER]
  UNKNOWN2, UNKNOWN  ← BLOCKED →          UNKNOWN3, UNKNOWN4
```

---

## 🗂️ VLAN Design

| VLAN ID | Name   | Ports (Each Switch) | Purpose                     |
|---------|--------|---------------------|-----------------------------|
| 10      | HR     | Fa0/4 – Fa0/6       | Human Resources PCs         |
| 20      | IT     | Fa0/7 – Fa0/9       | IT Department PCs           |
| 99      | HACKER | —                   | Quarantine VLAN (no access) |
| 999     | NATIVE_SECURE | —            | Native VLAN (empty/secure)  |

---

## ⚙️ Features Configured

### ✅ VLAN Segmentation
- VLAN 10 (HR) and VLAN 20 (IT) isolate department traffic
- VLAN 99 assigned to all unused ports — no hosts, fully quarantined

### ✅ EtherChannel (LACP)
- Ports Fa0/1–Fa0/3 bundled into **Port-Channel 1**
- Switch0 → `channel-group 1 mode active`
- Switch1 → `channel-group 1 mode passive`
- Provides **redundancy + increased bandwidth** between switches

### ✅ Trunk Security
- Trunk only allows **VLAN 10 and 20** — VLAN 99 intentionally excluded
- **VLAN 1 removed** from trunk allowed list

### ✅ Native VLAN Hardening
- Default native VLAN 1 replaced with **VLAN 999** on all trunk/EtherChannel interfaces
- Prevents **VLAN hopping attacks**
- VLAN 999 has **no hosts assigned** — purely a security measure

### ✅ Unused Port Lockdown
- All unused ports (Fa0/10–Fa0/24) assigned to VLAN 99 and **administratively shut down**
- Prevents unauthorized device connections

---

## 📋 Configuration Snippets

### Switch0
```bash
! VLANs
vlan 10
 name HR
vlan 20
 name IT
vlan 99
 name HACKER
vlan 999
 name NATIVE_SECURE

! Access Ports
interface range fa0/4 - 6
 switchport mode access
 switchport access vlan 10

interface range fa0/7 - 9
 switchport mode access
 switchport access vlan 20

! Unused Ports
interface range fa0/10 - 24
 switchport mode access
 switchport access vlan 99
 shutdown

! EtherChannel + Trunk
interface range fa0/1 - 3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport trunk native vlan 999
 channel-group 1 mode active

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport trunk native vlan 999
 switchport trunk allowed vlan remove 1
```

### Switch1
```bash
! (Same VLAN and access port config as Switch0)

! EtherChannel (passive side)
interface range fa0/1 - 3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport trunk native vlan 999
 channel-group 1 mode passive

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport trunk native vlan 999
 switchport trunk allowed vlan remove 1
```

---

## 🧪 Verification

```bash
show vlan brief                   ! Confirm VLAN assignments
show interfaces trunk             ! Confirm native VLAN = 999
show etherchannel summary         ! Po1 should show "SU"
show interfaces port-channel 1    ! EtherChannel bundle status
```

### Expected EtherChannel Output
```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+---------------------------
1      Po1(SU)       LACP        Fa0/1(P) Fa0/2(P) Fa0/3(P)
```

---

## 🔒 Security Summary

| Attack Vector         | Mitigation Applied                        |
|-----------------------|--------------------------------------------|
| Unauthorized device   | Unused ports shut down + assigned VLAN 99  |
| VLAN Hopping          | Native VLAN changed to VLAN 999            |
| Trunk Abuse           | VLAN 1 removed, only VLAN 10 & 20 allowed  |
| Rogue VLAN Access     | VLAN 99 quarantine, not on trunk           |
| Link Failure          | EtherChannel (3-link LACP bundle)          |

---

## 🛠️ Tools Used

- **Cisco Packet Tracer 8.2.2**
- **Cisco 2960-24TT Switch** × 2
- **PC-PT** end devices

---

## 📁 File Structure

```
📦 switch-security-etherchannel/
 ┣ 📄 README.md
 ┗ 📄 UNUSED PORT SECURITY.pkt       ← Packet Tracer file
```

---

## 🚀 How to Open

1. Download and install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer)
2. Clone this repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/switch-security-etherchannel.git
   ```
3. Open `UNUSED PORT SECURITY.pkt` in Packet Tracer
4. Explore the topology and verify configs on each switch via CLI

---

## 👨‍💻 Author

**Isaac**
- 📍 Networking & Security Enthusiast
- 🎯 Working towards: Cisco CCNA (200-301)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).



<img width="1365" height="721" alt="LAY 2 SECURITY NATIVE VLAN, ETHER CHANNEL " src="https://github.com/user-attachments/assets/09afff1b-60ec-4f26-a46f-2f57b2ca0bc1" />

---



> ⭐ If you found this helpful, give it a star and share with fellow networking students!
