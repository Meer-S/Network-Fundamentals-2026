# Networking Fundamentals Notes

## Overview

Networking fundamentals form the foundation of modern enterprise networks, cybersecurity, cloud computing, data centers, 
and network automation. Understanding these concepts is essential for technologies such as Firewalls, SASE, SD-WAN, Arista, 
Cisco, Palo Alto, VMware, Cloud Networking, and Zero Trust Architecture.

---

# 1. TCP/IP (Transmission Control Protocol / Internet Protocol)

## What is TCP/IP?

TCP/IP is the standard communication protocol suite used for transmitting data across networks and the Internet.

It defines how devices communicate, address packets, route traffic, and ensure reliable delivery.

### Example

When you open a website:

1. Your computer sends a request.
2. TCP breaks data into packets.
3. IP delivers packets to the destination.
4. Server responds.
5. TCP reassembles packets.

---

## TCP/IP Model

### Layer 4 - Application Layer

User-facing applications and services.

Examples:

- HTTP
- HTTPS
- FTP
- DNS
- SMTP
- SSH

### Layer 3 - Transport Layer

Responsible for end-to-end communication.

Protocols:

#### TCP

- Connection-oriented
- Reliable
- Error checking
- Packet acknowledgment

Examples:

- HTTPS
- SSH
- Email

#### UDP

- Connectionless
- Faster
- No acknowledgments

Examples:

- VoIP
- Video Streaming
- DNS Queries

---

### Layer 2 - Internet Layer

Responsible for routing.

Protocol:

- IP (Internet Protocol)

Functions:

- Source IP Address
- Destination IP Address
- Routing Between Networks

Example:

192.168.1.10 → 8.8.8.8

---

### Layer 1 - Network Access Layer

Handles physical communication.

Examples:

- Ethernet
- Wi-Fi
- Fiber

---

## Important TCP/IP Concepts

### IP Address

Unique identifier assigned to a device.

Example:

```
192.168.1.100
```

### Subnet Mask

Determines network and host portions.

Example:

```
255.255.255.0
```

### Default Gateway

Router used to reach external networks.

Example:

```
192.168.1.1
```

### DNS

Converts domain names into IP addresses.

Example:

```
google.com → 142.250.x.x
```

---

# 2. VLAN (Virtual Local Area Network)

## What is VLAN?

A VLAN logically separates devices into different broadcast domains even when connected to the same physical switch.

Benefits:

- Security
- Traffic Control
- Network Segmentation
- Reduced Broadcast Traffic

---

## VLAN Example

### Without VLAN

All devices communicate in one network.

```
PC1
PC2
PC3
Printer
Server
```

Same Broadcast Domain

---

### With VLAN

```
VLAN 10 = HR
VLAN 20 = Finance
VLAN 30 = IT
```

Result:

- HR cannot directly communicate with Finance.
- Better security.
- Reduced broadcast traffic.

---

## VLAN Types

### Default VLAN

```
VLAN 1
```

Present on all switches by default.

---

### Data VLAN

Used for normal user traffic.

Example:

```
VLAN 10
```

---

### Voice VLAN

Used for IP Phones.

Example:

```
VLAN 50
```

---

## Access Port

Carries traffic for one VLAN.

Example:

```
Switch Port → PC
```

---

## Trunk Port

Carries multiple VLANs.

Example:

```
Switch → Switch
Switch → Firewall
Switch → Router
```

---

## VLAN Benefits

- Improved Security
- Better Performance
- Reduced Broadcasts
- Easier Management

---

# 3. STP (Spanning Tree Protocol)

## What is STP?

STP prevents Layer-2 loops in Ethernet networks.

Without STP:

- Broadcast Storms
- MAC Table Instability
- Network Failure

can occur.

---

## Why STP is Needed

Consider:

```
Switch A
 /      \
Switch B
 \      /
Switch C
```

Redundant paths improve availability but create loops.

STP blocks one path to prevent loops.

---

## STP Operation

### Step 1

Elect Root Bridge

Lowest Bridge ID wins.

---

### Step 2

Determine Best Path

Switches calculate shortest path to Root Bridge.

---

### Step 3

Block Redundant Paths

One path remains active.
Others become standby.

---

## STP Port States

### Blocking

Traffic blocked.

### Listening

Preparing network topology.

### Learning

Learning MAC addresses.

### Forwarding

Sending traffic.

### Disabled

Interface administratively down.

---

## STP Benefits

- Prevents Loops
- Increases Redundancy
- Improves Stability

---

# 4. OSPF (Open Shortest Path First)

## What is OSPF?

OSPF is a dynamic Interior Gateway Routing Protocol (IGP) used inside organizations.

Routers automatically learn routes and select the shortest path.

---

## OSPF Characteristics

### Link-State Protocol

Routers exchange topology information.

### Fast Convergence

Quickly adapts to failures.

### Scalable

Suitable for enterprise networks.

### Open Standard

Works across multiple vendors.

---

## OSPF Example

```
Router A
   |
Router B
   |
Router C
```

If a link fails:

OSPF automatically recalculates a new path.

---

## OSPF Components

### Router ID

Unique identifier.

Example:

```
1.1.1.1
```

---

### Area

Logical grouping.

Example:

```
Area 0
```

Backbone Area

---

### Cost

Used to determine best route.

Lower Cost = Preferred Route

---

## OSPF Advantages

- Fast Convergence
- Vendor Neutral
- Efficient Routing
- Enterprise Scalable

---

# 5. BGP (Border Gateway Protocol)

## What is BGP?

BGP is the routing protocol that powers the Internet.

Used for exchanging routing information between Autonomous Systems (AS).

---

## What is an Autonomous System?

A network controlled by one organization.

Examples:

- Google
- Microsoft
- Amazon
- ISPs

Each has a unique AS Number.

---

## BGP Example

```
AS100 (Company A)
      |
      |
BGP Peering
      |
      |
AS200 (ISP)
```

They exchange routes using BGP.

---

## Types of BGP

### eBGP

External BGP

Between different AS numbers.

Example:

```
Company → ISP
```

---

### iBGP

Internal BGP

Inside same AS.

Example:

```
Router 1 → Router 2
```

---

## Why BGP is Important

Without BGP:

- Internet routing would not exist
- ISPs could not exchange routes
- Cloud providers could not connect globally

---

## Common BGP Attributes

### AS Path

Shows path taken.

Shortest path usually preferred.

---

### Local Preference

Influences outbound traffic.

Higher value preferred.

---

### MED

Influences inbound traffic.

Lower value preferred.

---

## OSPF vs BGP

| Feature | OSPF | BGP |
|----------|-----------|-----------|
| Type | IGP | EGP |
| Usage | Internal Network | Internet Routing |
| Speed | Faster | Slower |
| Complexity | Medium | High |
| Scalability | Enterprise | Global Internet |

---

# Real-World Enterprise Network Example

```
Internet
   |
Palo Alto Firewall
   |
Core Switch (Arista)
   |
Distribution Switch
   |
-------------------------
|           |           |
VLAN10    VLAN20    VLAN30
HR         Finance     IT
```

Protocols Used:

- TCP/IP → Communication
- VLAN → Segmentation
- STP → Loop Prevention
- OSPF → Internal Routing
- BGP → ISP Connectivity

---

# Interview Questions

## TCP/IP

Q: Difference between TCP and UDP?

Answer:

TCP is reliable and connection-oriented.
UDP is faster and connectionless.

---

## VLAN

Q: Why use VLANs?

Answer:

To logically separate networks, improve security, and reduce broadcasts.

---

## STP

Q: Why is STP required?

Answer:

To prevent Layer-2 switching loops.

---

## OSPF

Q: What metric does OSPF use?

Answer:

Cost.

---

## BGP

Q: Which protocol powers the Internet?

Answer:

Border Gateway Protocol (BGP).

---

# Learning Roadmap

Phase 1:

✅ TCP/IP
✅ Subnetting
✅ VLANs
✅ STP

Phase 2:

✅ Inter-VLAN Routing
✅ OSPF
✅ DHCP
✅ DNS

Phase 3:

✅ BGP
✅ MPLS
✅ SD-WAN
✅ EVPN-VXLAN

Phase 4:

✅ Arista EOS
✅ CloudVision
✅ Palo Alto NGFW
✅ SASE
✅ Zero Trust

---

# Key Takeaways

- TCP/IP enables communication.
- VLANs provide segmentation.
- STP prevents loops.
- OSPF routes traffic within organizations.
- BGP routes traffic across the Internet.
- These concepts are foundational for Arista, Cisco, Palo Alto, Cloud, SD-WAN, and Zero Trust networking.
