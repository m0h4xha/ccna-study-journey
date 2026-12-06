# Module 3 - Protocols and Models

## 3.1 The Rules

Network communication requires three basic elements: a source, a destination, and a communication channel.

Protocols define the rules that devices follow to exchange information successfully.

| Requirement | Purpose |
| --- | --- |
| Encoding | Converts information into a suitable transmission format. |
| Formatting | Defines the structure of a message. |
| Encapsulation | Adds protocol information to the original data. |
| Message Size | Defines the permitted size of transmitted data units. |
| Timing | Controls transmission rate, response time, and media access. |

### Message Timing

- **Flow Control:** Regulates the rate of data transmission.
- **Response Timeout:** Determines how long a device waits for a response.
- **Access Method:** Determines when a device can transmit data.

### Message Delivery Options

| Type | Communication |
| --- | --- |
| Unicast | One-to-one |
| Multicast | One-to-selected-group |
| Broadcast | One-to-all within a broadcast domain |

IPv6 uses multicast instead of broadcast.

## 3.2 Protocols

Network protocols define how devices communicate and provide functions such as:

- Addressing
- Reliability
- Flow control
- Sequencing
- Error detection
- Application communication

Multiple protocols work together during a single communication process.

For example, accessing a website involves application, transport, network, and data link protocols.

## 3.3 Protocol Suites

A protocol suite is a collection of related protocols that work together.

TCP/IP is the primary protocol suite used in modern networks and the internet.

| Protocol | Function |
| --- | --- |
| HTTP / HTTPS | Web communication |
| DNS | Domain name resolution |
| DHCP | Automatic IP configuration |
| SMTP | Sending email |
| POP3 / IMAP | Retrieving and accessing email |
| FTP / TFTP | File transfer |
| TCP | Reliable, connection-oriented transport |
| UDP | Connectionless transport with low overhead |
| IPv4 / IPv6 | Logical addressing and packet delivery |
| ICMP | Network diagnostics and error reporting |
| ARP | Resolves local IPv4 addresses to MAC addresses |
| Ethernet / WLAN | Local network communication |

Routing protocols such as OSPF, EIGRP, and BGP exchange network reachability information.

## 3.4 Standards Organizations

Open standards allow devices and software from different vendors to communicate.

| Organization | Responsibility |
| --- | --- |
| ISOC | Promotes an open and accessible internet. |
| IAB | Provides internet architectural guidance. |
| IETF | Develops internet protocols and standards. |
| IRTF | Conducts long-term internet research. |
| ICANN | Coordinates internet naming and numbering systems. |
| IANA | Manages IP address pools, DNS root zone functions, and protocol registries. |
| IEEE | Develops Ethernet and wireless networking standards. |
| ISO | Develops international standards, including the OSI model. |
| EIA / TIA | Electronic interfaces and telecommunications infrastructure standards. |
| ITU-T | International telecommunications standards. |
| W3C | Develops web technology standards. |

## 3.5 Reference Models

Layered models simplify network design, promote interoperability, and support structured troubleshooting.

### OSI and TCP/IP Models

| OSI Layer | Main Function | TCP/IP Layer |
| --- | --- | --- |
| 7. Application | Network services for applications | Application |
| 6. Presentation | Data formatting, encryption, compression | Application |
| 5. Session | Establishing and managing sessions | Application |
| 4. Transport | End-to-end data delivery | Transport |
| 3. Network | Logical addressing and routing | Internet |
| 2. Data Link | Framing and local delivery | Network Access |
| 1. Physical | Transmission of bits as signals | Network Access |

The OSI model is primarily a conceptual reference, while TCP/IP describes the protocol architecture used by modern networks.

## 3.6 Data Encapsulation

Segmentation divides large messages into smaller units.

- Allows multiple communications to share network links through multiplexing.
- Enables efficient retransmission when reliable transport is used.
- TCP uses sequence numbers to support ordered delivery.

A Protocol Data Unit (PDU) is the form of data handled at a particular protocol layer.

| Layer | PDU |
| --- | --- |
| Application | Data |
| Transport | TCP Segment / UDP Datagram |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### Encapsulation Process

```text
Data
  ↓
Segment / Datagram
  ↓
Packet
  ↓
Frame
  ↓
Bits
```

During encapsulation, protocols add headers and, where applicable, trailers.

The receiving device reverses this process through de-encapsulation.

## 3.7 Data Access

Network communication uses two main types of addressing:

| Address | Layer | Purpose |
| --- | --- | --- |
| IP Address | Layer 3 | Identifies the original source and final destination. |
| MAC Address | Layer 2 | Supports delivery across the local network link. |

### Local Network Communication

When the destination is on the same subnet:

- The destination IP identifies the receiving host.
- The destination MAC identifies that host's local interface.
- ARP resolves the destination IPv4 address when necessary.

### Remote Network Communication

When the destination is on a different network:

- The destination IP identifies the remote host.
- The destination MAC identifies the next-hop router, typically the default gateway.

Routers remove the incoming Layer 2 frame and create a new frame for the outgoing link.

Source and destination IP addresses normally remain unchanged during routing, except when mechanisms such as NAT are involved.