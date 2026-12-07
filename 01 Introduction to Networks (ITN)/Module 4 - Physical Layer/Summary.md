# Module 4 - Physical Layer

## 4.1 Purpose of the Physical Layer

The Physical Layer (Layer 1) transmits the bits of a data link frame across a physical medium.

Network Interface Cards (NICs) provide wired or wireless connectivity between devices and networks.

The sending device converts bits into signals, while the receiving device converts those signals back into bits.

| Medium | Signal Type |
| --- | --- |
| Copper | Electrical signals |
| Fiber-optic | Light pulses |
| Wireless | Electromagnetic waves |

## 4.2 Physical Layer Characteristics

Physical layer standards define hardware components, connectors, encoding, and signaling methods.

Major standards organizations include IEEE, ISO, ITU, ANSI, and TIA.

- **Physical Components:** NICs, interfaces, connectors, and transmission media.
- **Encoding:** Converts bits into recognizable patterns.
- **Signaling:** Represents encoded data using physical signals.

### Network Performance

| Term | Description |
| --- | --- |
| Bandwidth | Maximum data-carrying capacity of a link. |
| Throughput | Actual rate of data transferred. |
| Goodput | Rate of useful application data delivered, excluding overhead and retransmissions. |
| Latency | Time required for data to travel between points. |

Bandwidth is measured in bps, Kbps, Mbps, Gbps, and Tbps.

Throughput is affected by congestion, network devices, protocol overhead, and the slowest link along the path.

## 4.3 Copper Cabling

Copper cables transmit data using electrical signals.

Common limitations include:

- **Attenuation:** Signal strength decreases over distance.
- **EMI:** Electromagnetic interference from electrical sources.
- **RFI:** Radio frequency interference.
- **Crosstalk:** Interference between nearby wire pairs.

Twisting wire pairs reduces interference and crosstalk. Shielding provides additional protection.

### Copper Media Types

| Type | Characteristics |
| --- | --- |
| UTP | Low cost, flexible, and widely used in Ethernet LANs. |
| STP | Additional shielding for environments with greater interference. |
| Coaxial | Central conductor surrounded by insulation and shielding; commonly used in cable broadband. |

## 4.4 UTP Cabling

UTP Ethernet cables typically contain four twisted copper wire pairs and use RJ-45 connectors.

TIA-568 defines structured cabling requirements, while IEEE defines Ethernet transmission specifications.

### Cable Categories

| Category | Typical Ethernet Support |
| --- | --- |
| Cat 5e | 1 Gbps up to 100 m |
| Cat 6 | 1 Gbps up to 100 m; 10 Gbps over shorter distances |
| Cat 6A | 10 Gbps up to 100 m |

### Wiring Standards

| Pin | T568A | T568B |
| --- | --- | --- |
| 1 | White/Green | White/Orange |
| 2 | Green | Orange |
| 3 | White/Orange | White/Green |
| 4 | Blue | Blue |
| 5 | White/Blue | White/Blue |
| 6 | Orange | Green |
| 7 | White/Brown | White/Brown |
| 8 | Brown | Brown |

### Cable Types

| Cable | Typical Use |
| --- | --- |
| Straight-through | Connecting different traditional Ethernet device types, such as a PC and switch. |
| Crossover | Connecting similar traditional Ethernet interfaces. |
| Rollover | Connecting a terminal to a Cisco serial console port. |

A straight-through cable uses the same wiring standard at both ends.

A traditional Fast Ethernet crossover cable uses T568A at one end and T568B at the other.

Auto-MDIX allows supported Ethernet interfaces to automatically accommodate either cable type.

## 4.5 Fiber-Optic Cabling

Fiber-optic cables transmit data as light through glass or plastic fibers.

Advantages include high bandwidth, long transmission distances, low attenuation, and immunity to EMI and RFI.

### Fiber Types

| Feature | Single-Mode (SMF) | Multimode (MMF) |
| --- | --- | --- |
| Core | Smaller | Larger |
| Light Source | Laser | LED or laser |
| Distance | Long | Shorter |
| Modal Dispersion | Minimal | Higher |
| Typical Use | WANs and backbones | LANs and data centers |

Fiber is commonly used in enterprise backbones, FTTH networks, long-distance telecommunications, and submarine cables.

Common connectors include ST, SC, LC, and duplex LC.

Traditional duplex fiber connections use separate fibers for transmission and reception. Bidirectional optical systems can use a single fiber.

### Copper vs. Fiber

| Feature | Copper | Fiber |
| --- | --- | --- |
| Signal | Electrical | Optical |
| EMI/RFI | Susceptible | Immune |
| Distance | Generally shorter | Generally longer |
| Installation | Usually simpler | Requires specialized handling |
| Cost | Often lower | Depends on optics and installation |

## 4.6 Wireless Media

Wireless networks transmit data using electromagnetic waves without requiring a physical cable between communicating devices.

### Characteristics

- Mobility and flexible deployment.
- Coverage limitations and signal attenuation.
- Interference from other wireless devices.
- Shared transmission medium.
- Security requirements due to signals extending beyond physical boundaries.

### Wireless Technologies

| Standard | Technology |
| --- | --- |
| IEEE 802.11 | Wi-Fi / Wireless LAN |
| IEEE 802.15 | Wireless Personal Area Networks |
| IEEE 802.16 | WiMAX |
| IEEE 802.15.4 | Low-rate wireless personal area networking |

A WLAN typically includes wireless NICs and an access point (AP).

Wireless security mechanisms, such as WPA2 and WPA3, help protect network access and transmitted data.

Media selection depends on distance, bandwidth, environment, interference, mobility, security, and cost.