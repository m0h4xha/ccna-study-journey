# Module 6 - Data Link Layer

## 6.1 Purpose of the Data Link Layer

The Data Link Layer (Layer 2) provides communication between network interfaces over a local network link.

It acts as an interface between the Network Layer and the Physical Layer, allowing IP packets to travel across different network media.

### Main Functions

- Encapsulates Layer 3 packets into frames.
- Provides local source and destination addressing.
- Controls access to shared network media.
- Delivers frames between connected nodes.
- Detects transmission errors and discards corrupted frames.
- Delivers received packets to the appropriate upper-layer protocol.

### Data Link Sublayers

The IEEE 802 architecture divides the Data Link Layer into two sublayers:

```mermaid
flowchart TD
    A[Layer 3 - Network]
    subgraph L2[Layer 2 - Data Link]
        B[LLC - Logical Link Control]
        C[MAC - Media Access Control]
        B --> C
    end
    D[Layer 1 - Physical]

    A --> B
    C --> D
```

| Sublayer | Responsibility |
| --- | --- |
| LLC | Provides an interface to upper-layer protocols and supports protocol identification. |
| MAC | Handles framing, local addressing, error detection, and media access control. |

The MAC sublayer works closely with the network interface hardware.

### Communication Across Different Media

At each router hop, the router:

1. Receives the incoming frame.
2. Removes the Layer 2 encapsulation.
3. Examines the destination IP address.
4. Encapsulates the packet using the appropriate outgoing data link protocol.
5. Transmits the new frame toward the next hop.

Different links can use different Layer 2 technologies while carrying the same Layer 3 protocol.

### Standards Organizations

| Organization | Role |
| --- | --- |
| IEEE | Ethernet, WLAN, and other LAN/MAN standards |
| ITU | Telecommunications standards |
| ISO | International technical standards |
| ANSI | Coordination of US voluntary standards |

## 6.2 Topologies

A network topology describes how devices and network connections are arranged.

- **Physical Topology:** Describes actual device locations and physical connections.
- **Logical Topology:** Describes how data travels between network nodes.

The logical topology determines the framing and media access methods required for communication.

### WAN Topologies

| Topology | Characteristics |
| --- | --- |
| Point-to-Point | A dedicated logical connection between two endpoints. |
| Hub and Spoke | Branch sites communicate through a central site. |
| Full Mesh | Every site connects directly to every other site. |
| Partial Mesh | Only selected sites have direct connections. |

Full mesh provides alternative communication paths but requires more connections and higher implementation costs.

A logical point-to-point connection may pass through multiple physical intermediary devices.

### LAN Topologies

| Topology | Characteristics |
| --- | --- |
| Star | Devices connect to a central switch. |
| Extended Star | Multiple switches connect multiple groups of devices. |
| Bus | Devices share a common backbone cable. |
| Ring | Each node connects to neighboring nodes in a closed loop. |

```mermaid
flowchart TB
    subgraph STAR[Star]
        S[Switch] --- P1[PC1]
        S --- P2[PC2]
        S --- P3[PC3]
    end

    subgraph EXT[Extended Star]
        S1[Switch 1] --- S2[Switch 2]
        S1 --- P4[PC1]
        S2 --- P5[PC2]
    end

    subgraph BUS[Bus]
        B1[Node 1] --- B2[Node 2]
        B2 --- B3[Node 3]
        B3 --- B4[Node 4]
    end

    subgraph RING[Ring]
        R1[Node 1] --- R2[Node 2]
        R2 --- R3[Node 3]
        R3 --- R4[Node 4]
        R4 --- R1
    end
```

Star and extended star are common in modern Ethernet networks.

Bus and ring are mainly associated with legacy LAN technologies.

### Duplex Communication

| Mode | Description | Examples |
| --- | --- | --- |
| Half-Duplex | Transmission occurs in one direction at a time. | Legacy Ethernet hubs, traditional WLAN operation |
| Full-Duplex | Both endpoints transmit and receive simultaneously. | Modern switched Ethernet |

A duplex mismatch can cause poor performance, transmission errors, and increased latency.

### Media Access Control Methods

Shared media requires rules to determine when devices can transmit.

| Method | Operation |
| --- | --- |
| Contention-Based Access | Devices compete for available transmission opportunities. |
| Controlled Access | Devices transmit according to an assigned order or permission. |

Token Ring and ARCNET are examples of legacy controlled-access technologies.

### CSMA/CD

Carrier Sense Multiple Access with Collision Detection.

Used in legacy half-duplex Ethernet networks, including hub-based and bus networks.

Operation:

1. Listen to the medium before transmitting.
2. Transmit when the medium is available.
3. Detect a collision if simultaneous transmissions occur.
4. Stop transmission and wait for a random backoff period.
5. Attempt transmission again.

Modern full-duplex switched Ethernet does not require CSMA/CD because its point-to-point links do not experience Ethernet collisions.

### CSMA/CA

Carrier Sense Multiple Access with Collision Avoidance.

Used in IEEE 802.11 wireless networks.

Operation:

1. Check whether the wireless medium is available.
2. Wait according to the contention and backoff rules.
3. Transmit when permitted.
4. Use acknowledgments to confirm successful delivery of unicast data frames.

Wireless devices may also use duration information and optional RTS/CTS mechanisms to reduce collision probability.

CSMA/CA reduces collisions but does not eliminate them completely.

### CSMA/CD vs. CSMA/CA

| Feature | CSMA/CD | CSMA/CA |
| --- | --- | --- |
| Technology | Legacy Ethernet | Wireless LAN |
| Main Approach | Detect collisions | Reduce collision probability |
| Duplex | Half-duplex | Traditionally half-duplex |
| Recovery | Backoff and retransmission | Backoff and retransmission when required |

## 6.3 Data Link Frame

A frame is the Protocol Data Unit (PDU) of the Data Link Layer.

A generic frame consists of three main parts:

```text
+-------------+------------------+-------------+
|   Header    |       Data       |   Trailer   |
+-------------+------------------+-------------+
```

The exact frame format depends on the data link protocol, media, and logical topology.

### Frame Fields

| Field | Purpose |
| --- | --- |
| Frame Delimiters | Identify frame boundaries. |
| Addressing | Identifies the sending and receiving nodes on the link. |
| Type | Identifies the encapsulated protocol. |
| Control | Carries protocol-specific control information. |
| Data | Contains the encapsulated payload. |
| Error Detection | Allows the receiver to detect transmission errors. |

Not every data link protocol uses all of these fields.

Wireless frames generally require more control information than Ethernet frames.

### Error Detection - CRC and FCS

- **CRC (Cyclic Redundancy Check):** An algorithm used to calculate an error-detection value.
- **FCS (Frame Check Sequence):** A frame field that carries the calculated value.

The transmitting device calculates a CRC value and includes it in the FCS.

The receiving device calculates its own value and checks it against the received FCS. A frame that fails the check is discarded.

FCS detects transmission errors; it does not correct them.

### Layer 2 vs. Layer 3 Addressing

| Feature | Layer 2 Address | Layer 3 Address |
| --- | --- | --- |
| Example | Ethernet MAC address | IP address |
| Purpose | Local link delivery | Communication across IP networks |
| Address Structure | Generally non-hierarchical | Hierarchical |
| Scope | Local link | End-to-end communication |
| Across Router Hops | New link-layer addressing | Normally retains source and destination IPs |

### Frame Delivery Across Networks

Consider a host communicating with a remote server through two routers.

```mermaid
flowchart LR
    A[Host] -->|Frame 1| R1[Router 1]
    R1 -->|Frame 2| R2[Router 2]
    R2 -->|Frame 3| B[Server]
```

Assuming Ethernet is used on all three links:

| Link | Source MAC | Destination MAC |
| --- | --- | --- |
| Host to R1 | Host NIC | R1 incoming interface |
| R1 to R2 | R1 outgoing interface | R2 incoming interface |
| R2 to Server | R2 outgoing interface | Server NIC |

The destination IP identifies the final server, while the destination MAC identifies the receiving interface on the current link.

IP source and destination addresses normally remain unchanged unless address translation, such as NAT, is involved.

### LAN and WAN Protocols

| Protocol | Typical Application |
| --- | --- |
| Ethernet (IEEE 802.3) | Wired LANs and modern WAN services |
| IEEE 802.11 | Wireless LANs |
| PPP | Point-to-point WAN links |
| HDLC | Serial WAN links |
| Frame Relay | Legacy packet-switched WANs |
| ATM | Legacy cell-switched networks |
| X.25 | Legacy packet-switched networks |

The selected Layer 2 protocol depends on the underlying technology, network size, geographical coverage, and service requirements.

Ethernet is increasingly used for both LAN and WAN connectivity.