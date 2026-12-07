# Module 7 - Ethernet Switching

## 7.1 Ethernet Frames

Ethernet is a family of IEEE 802.3 networking standards operating at the Physical and Data Link layers of the OSI model.

It supports communication over copper and fiber-optic media at different transmission speeds.

### Data Link Sublayers

| Sublayer | Responsibility |
| --- | --- |
| LLC | Connects upper-layer protocols with the data link layer. |
| MAC | Handles framing, physical addressing, error detection, and media access. |

Modern switched Ethernet uses full-duplex communication and does not require CSMA/CD.

### Ethernet Frame Structure

| Field | Size | Purpose |
| --- | --- | --- |
| Preamble | 7 bytes | Synchronization |
| Start Frame Delimiter (SFD) | 1 byte | Indicates the beginning of the frame |
| Destination MAC | 6 bytes | Identifies the receiving interface |
| Source MAC | 6 bytes | Identifies the sending interface |
| Type / Length | 2 bytes | Identifies the encapsulated protocol or payload length |
| Data and Padding | 46-1500 bytes | Carries the payload and required padding |
| FCS | 4 bytes | Detects transmission errors |

A standard untagged Ethernet frame ranges from 64 to 1518 bytes, excluding the preamble and SFD.

- **Runt:** A frame smaller than the minimum permitted size.
- **Jumbo Frame:** A frame using a larger payload than the standard Ethernet payload size.
- **FCS:** Contains a value calculated using CRC for error detection.

### Common EtherType Values

| EtherType | Protocol |
| --- | --- |
| 0x0800 | IPv4 |
| 0x0806 | ARP |
| 0x86DD | IPv6 |
| 0x8100 | IEEE 802.1Q VLAN Tag |

## 7.2 Ethernet MAC Address

An Ethernet MAC address is a 48-bit identifier represented by 12 hexadecimal digits.

A traditionally assigned global MAC address contains:

- A 24-bit Organizationally Unique Identifier (OUI).
- A 24-bit extension assigned by the organization.

Other IEEE address allocation formats and locally administered MAC addresses also exist.

Example:

```text
00:01:C9:49:D1:45

OUI:              00:01:C9
Assigned portion: 49:D1:45
```

The Burned-in Address (BIA) is the original hardware address assigned to an interface. Software may override the MAC address currently in use.

### Common MAC Address Formats

```text
00:01:C9:49:D1:45
00-01-C9-49-D1-45
0001.C949.D145
```

### MAC Address Types

| Type | Purpose | Example |
| --- | --- | --- |
| Unicast | Delivery to an individual interface | 0001.C949.D145 |
| Broadcast | Delivery to all devices in a broadcast domain | FFFF.FFFF.FFFF |
| Multicast | Delivery to a group of interested receivers | 0100.5E00.0001 |

IPv4 multicast MAC addresses use the `01:00:5E` prefix, while IPv6 multicast MAC addresses use the `33:33` prefix.

### Frame Processing

A receiving NIC examines the destination MAC address to determine whether the frame should be accepted.

Accepted frames may include:

- Frames addressed to the interface.
- Broadcast frames.
- Relevant multicast frames.

ARP resolves IPv4 addresses to local MAC addresses. IPv6 performs address resolution using Neighbor Discovery (ND).

## 7.3 The MAC Address Table

A Layer 2 switch uses a MAC address table, often called a CAM table, to associate MAC addresses with switch ports and VLANs.

### Learning and Forwarding

The switch performs two main operations:

1. Learns the source MAC address from an incoming frame.
2. Looks up the destination MAC address to determine how to forward it.

```mermaid
flowchart TD
    A[Receive Ethernet Frame]
    B[Learn Source MAC and Incoming Port]
    C{Destination MAC Known?}
    D[Forward Through Associated Port]
    E[Flood Within VLAN]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

### Forwarding Decisions

| Destination | Switch Action |
| --- | --- |
| Known Unicast | Forward through the associated port. |
| Unknown Unicast | Flood through eligible ports in the same VLAN, except the incoming port. |
| Broadcast | Flood within the same VLAN, except the incoming port. |
| Multicast | Flood or selectively forward according to multicast handling features. |
| Destination on Incoming Port | Filter the frame without forwarding it back. |

### MAC Address Table Entries

- **Dynamic:** Learned automatically from incoming frames.
- **Static:** Manually configured or reserved by the system.
- Dynamic entries expire after an aging period, commonly 300 seconds on Cisco switches.
- Receiving additional frames from a known source refreshes its aging timer.
- If a source MAC appears on another port, the switch updates its associated port.

Multiple MAC addresses can be associated with a single port when another switch is connected to that port.

### ARP Table vs. MAC Address Table

| Table | Mapping | Purpose |
| --- | --- | --- |
| ARP Table | IPv4 address to MAC address | Local IPv4 address resolution |
| MAC Address Table | MAC address and VLAN to switch port | Layer 2 frame forwarding |

For remote destinations, a host sends the Ethernet frame to the next-hop router while retaining the remote destination IP in the IP packet.

### Useful Cisco IOS Commands

```ios
show mac address-table
show mac address-table dynamic
show arp
show interfaces
clear mac address-table dynamic
```

Clearing dynamic entries forces the switch to relearn addresses from subsequent traffic.

## 7.4 Switch Speeds and Forwarding Methods

### Frame Forwarding Methods

| Method | Operation | Characteristics |
| --- | --- | --- |
| Store-and-Forward | Receives the entire frame and validates its FCS before forwarding. | Error detection with additional latency. |
| Cut-Through | Starts forwarding before receiving the complete frame. | Lower latency but may forward corrupted frames. |

Cut-through switching includes two common approaches:

- **Fast-Forward:** Begins forwarding after reading the destination MAC address.
- **Fragment-Free:** Receives the first 64 bytes before forwarding to reduce forwarding of collision fragments.

Store-and-forward supports complete frame inspection and is useful when traffic classification or buffering between different port speeds is required.

### Memory Buffering

| Method | Operation |
| --- | --- |
| Port-Based Buffering | Frames are stored in queues associated with individual ports. |
| Shared Memory Buffering | Available buffer memory is shared dynamically among ports. |

Shared memory buffering improves flexibility when ports operate at different transmission speeds.

### Duplex and Speed Settings

| Mode | Description |
| --- | --- |
| Half-Duplex | Communication in one direction at a time. |
| Full-Duplex | Simultaneous transmission and reception. |

Autonegotiation allows connected Ethernet interfaces to select compatible speed and duplex settings.

A duplex mismatch may cause collisions, errors, packet loss, and reduced performance.

### Auto-MDIX

Automatic Medium-Dependent Interface Crossover allows supported copper Ethernet interfaces to adjust automatically to straight-through or crossover cabling.

Example interface configuration:

```ios
interface fastethernet 0/1
 speed auto
 duplex auto
 mdix auto
```

Feature availability depends on the switch model and interface.