# Module 8 - Network Layer

## 8.1 Network Layer Characteristics

The Network Layer (Layer 3) enables communication between devices across interconnected networks.

IPv4 and IPv6 are the primary Network Layer protocols. Other related protocols include ICMP for network messaging and OSPF for routing.

### Main Functions

| Function | Description |
| --- | --- |
| Addressing | Identifies network devices using logical IP addresses. |
| Encapsulation | Adds an IP header to the transport layer PDU. |
| Routing | Determines the path toward the destination network. |
| De-encapsulation | Removes the IP header at the destination host. |

### IP Encapsulation

```mermaid
flowchart TD
    A[Transport Layer - Segment or Datagram]
    B[Network Layer - IP Packet]
    C[Data Link Layer - Frame]
    D[Physical Layer - Bits]

    A -->|IP Header| B
    B -->|Data Link Header and Trailer| C
    C --> D
```

The IP header contains the addressing information required for packet delivery.

Source and destination IP addresses normally remain unchanged across router hops, except when address translation such as NAT is performed.

### Characteristics of IP

| Characteristic | Description |
| --- | --- |
| Connectionless | No connection establishment is required before sending packets. |
| Best Effort | Delivery, ordering, and retransmission are not guaranteed. |
| Media Independent | IP operates over copper, fiber-optic, and wireless media. |

Reliability can be provided by upper-layer protocols such as TCP.

### Maximum Transmission Unit (MTU)

MTU defines the maximum packet size that can be carried over a network link without fragmentation.

A standard Ethernet interface commonly supports an IP MTU of 1500 bytes.

- IPv4 routers can fragment packets when necessary, unless fragmentation is prohibited by the DF flag.
- IPv6 routers do not fragment packets.
- IPv6 fragmentation, when needed, is performed by the source host.

Fragmentation introduces additional processing and may reduce network efficiency.

## 8.2 IPv4 Packet

An IPv4 packet consists of an IPv4 header and a payload.

The IPv4 header has a variable size ranging from 20 to 60 bytes.

### IPv4 Header Fields

| Field | Size | Purpose |
| --- | ---: | --- |
| Version | 4 bits | Identifies IPv4 using the value 4. |
| IHL | 4 bits | Specifies the header length. |
| Differentiated Services | 8 bits | Traffic classification and congestion notification. |
| Total Length | 16 bits | Size of the complete IPv4 packet. |
| Identification | 16 bits | Associates fragments of the same original packet. |
| Flags | 3 bits | Controls fragmentation. |
| Fragment Offset | 13 bits | Indicates a fragment's position. |
| TTL | 8 bits | Limits packet lifetime across routers. |
| Protocol | 8 bits | Identifies the encapsulated protocol. |
| Header Checksum | 16 bits | Detects errors in the IPv4 header. |
| Source Address | 32 bits | Identifies the sending host. |
| Destination Address | 32 bits | Identifies the intended destination. |
| Options and Padding | Variable | Provides optional information and header alignment. |

The Differentiated Services field contains:

- **DSCP:** 6 bits used for traffic classification and QoS.
- **ECN:** 2 bits used for congestion notification.

### Time to Live (TTL)

TTL prevents packets from circulating indefinitely because of routing loops.

Each forwarding router decreases TTL by one. If TTL reaches zero, the packet is discarded, and an ICMP Time Exceeded message is normally returned to the source.

The IPv4 header checksum must be recalculated when TTL changes.

### Fragmentation Flags

| Flag | Meaning |
| --- | --- |
| Reserved | Reserved bit, normally set to 0. |
| DF (Don't Fragment) | Prevents packet fragmentation. |
| MF (More Fragments) | Indicates that additional fragments follow. |

### Common IP Protocol Numbers

| Protocol | Number |
| --- | ---: |
| ICMP | 1 |
| TCP | 6 |
| UDP | 17 |
| ICMPv6 | 58 |
| OSPF | 89 |

Protocol numbers identify the protocol carried by IP and are different from TCP or UDP port numbers.

## 8.3 IPv6 Packet

### IPv4 Limitations

- Limited public IPv4 address availability.
- Reduced end-to-end connectivity due to NAT.
- Additional network complexity introduced by address translation.

IPv6 was developed to address these limitations and improve IP scalability.

### IPv6 Header Fields

The IPv6 base header has a fixed size of 40 bytes.

| Field | Size | Purpose |
| --- | ---: | --- |
| Version | 4 bits | Identifies IPv6 using the value 6. |
| Traffic Class | 8 bits | Traffic classification and congestion notification. |
| Flow Label | 20 bits | Identifies packets belonging to a traffic flow. |
| Payload Length | 16 bits | Size of the data following the base header. |
| Next Header | 8 bits | Identifies the following extension header or upper-layer protocol. |
| Hop Limit | 8 bits | Limits the number of router hops. |
| Source Address | 128 bits | Identifies the sending host. |
| Destination Address | 128 bits | Identifies the intended destination. |

### Extension Headers

IPv6 uses optional extension headers to provide additional functionality without increasing the base header complexity.

Examples include:

- Fragmentation.
- Routing information.
- Authentication and security.
- Destination-specific options.

```text
IPv6 Base Header → Extension Header(s) → Upper-Layer Data
```

### IPv4 vs. IPv6

| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| Address Length | 32 bits | 128 bits |
| Address Space | 2^32 | 2^128 |
| Base Header Size | 20-60 bytes | 40 bytes |
| Address Representation | Decimal | Hexadecimal |
| Lifetime Field | TTL | Hop Limit |
| Protocol Identification | Protocol | Next Header |
| Traffic Classification | Differentiated Services | Traffic Class |
| Flow Label | Not available | Available |
| Header Checksum | Included | Not included |
| Router Fragmentation | Supported | Not supported |
| Optional Information | Header Options | Extension Headers |
| Broadcast | Supported | Not supported |
| NAT | Commonly used | Not generally required for address conservation |

IPv6 provides a significantly larger address space and simplifies packet header processing.

## 8.4 How a Host Routes

Before transmitting a packet, the source host determines how to reach its destination.

### Destination Types

| Destination | Forwarding Behavior |
| --- | --- |
| Loopback | Processes traffic internally on the same host. |
| Local Host | Sends traffic directly over the local network. |
| Remote Host | Normally sends traffic through the default gateway. |

Loopback addresses:

- IPv4: `127.0.0.1`
- IPv6: `::1`

Loopback testing verifies local TCP/IP stack operation without using the physical network.

### Host Forwarding Decision

IPv4 hosts use their IP address, subnet mask, destination address, and routing table to determine the forwarding path.

IPv6 hosts use routing information, including on-link prefixes advertised by routers.

```mermaid
flowchart TD
    A[Destination IP Address]
    B{Destination is local?}
    C[Send directly to destination]
    D{Matching route available?}
    E[Send to next-hop router]
    F[Destination unreachable]

    A --> B
    B -->|Yes| C
    B -->|No| D
    D -->|Yes - including default route| E
    D -->|No| F
```

### Default Gateway

A default gateway is typically a router or Layer 3 switch interface that connects the local network to other networks.

- The gateway must be reachable through the local link.
- IPv4 gateway information can be configured manually or provided by DHCP.
- IPv6 hosts commonly discover their default router through Router Advertisements (RA).
- Local network communication does not normally require a default gateway.

### Local vs. Remote Communication

Consider the following network:

| Device | IPv4 Address |
| --- | --- |
| PC-A | 192.168.10.10/24 |
| PC-B | 192.168.10.20/24 |
| Default Gateway | 192.168.10.1/24 |
| Remote Server | 192.168.20.50/24 |

| Field | PC-A to PC-B | PC-A to Remote Server |
| --- | --- | --- |
| Source IP | 192.168.10.10 | 192.168.10.10 |
| Destination IP | 192.168.10.20 | 192.168.20.50 |
| Source MAC | PC-A MAC | PC-A MAC |
| Destination MAC | PC-B MAC | Gateway MAC |

For remote communication, the destination IP identifies the final host, while the destination MAC identifies the local next hop.

### Host Routing Tables

Windows commands:

```cmd
route print
netstat -r
```

The output includes:

- Interface List.
- IPv4 Route Table.
- IPv6 Route Table.

Common IPv4 routing table fields:

| Field | Purpose |
| --- | --- |
| Network Destination | Destination network or host. |
| Netmask | Defines the destination prefix. |
| Gateway | Next-hop address or on-link destination. |
| Interface | Local outgoing interface address. |
| Metric | Route preference value. |

Default routes:

```text
IPv4: 0.0.0.0/0
IPv6: ::/0
```

A default route provides a forwarding path when no more specific route matches the destination.

## 8.5 Introduction to Routing

Routing is the process of selecting paths toward destination networks.

Routers maintain routing tables containing known network prefixes and their forwarding information.

### Router Packet Forwarding Process

1. Receive the incoming frame.
2. Remove the incoming Layer 2 header and trailer.
3. Examine the destination IP address.
4. Search for the best matching route.
5. Decrease TTL or Hop Limit.
6. Encapsulate the packet into a new Layer 2 frame.
7. Forward the packet through the selected outgoing interface.

If no matching route or default route exists, the router discards the packet.

### Routing Table Entry Types

| Route Type | Description |
| --- | --- |
| Directly Connected | Network attached to an operational router interface. |
| Local | Route identifying the router's own interface address. |
| Remote | Network reachable through another router. |
| Default | Fallback route when no more specific match exists. |

Configuring and activating an IPv4 router interface normally creates a connected network route and a local /32 route.

Remote networks can be learned through static or dynamic routing.

### Static vs. Dynamic Routing

| Feature | Static Routing | Dynamic Routing |
| --- | --- | --- |
| Configuration | Manual route entries | Routing protocol configuration |
| Route Discovery | Administrator-defined | Automatically learned |
| Topology Changes | May require manual updates | Can automatically recalculate paths |
| Resource Usage | Generally lower | Requires protocol processing and updates |
| Typical Use | Small or stable networks | Larger or changing networks |
| Examples | Static and default routes | OSPF, EIGRP |

Static and dynamic routing can operate together on the same router.

Dynamic routing protocols discover remote networks, exchange routing information, maintain routing tables, and react to network changes.

### Longest Prefix Match

A router selects the matching route with the most specific network prefix.

Example routing table:

| Destination Network | Next Hop |
| --- | --- |
| 192.168.0.0/16 | Router A |
| 192.168.10.0/24 | Router B |
| 192.168.10.128/25 | Router C |
| 0.0.0.0/0 | Router D |

Forwarding decisions:

| Destination IP | Selected Route | Next Hop |
| --- | --- | --- |
| 192.168.10.150 | /25 | Router C |
| 192.168.10.50 | /24 | Router B |
| 192.168.30.10 | /16 | Router A |
| 8.8.8.8 | /0 | Router D |

The longest matching prefix takes priority over less specific routes.

### Cisco IOS Routing Table

The following privileged EXEC command displays the IPv4 routing table:

```ios
show ip route
```

Common route source codes:

| Code | Meaning |
| --- | --- |
| L | Local interface address |
| C | Directly connected network |
| S | Static route |
| S* | Candidate default static route |
| O | OSPF |
| D | EIGRP |
| R | RIP |
| B | BGP |

### Reading a Routing Table

Illustrative Cisco IOS routing table:

```ios
Gateway of last resort is 10.0.0.2 to network 0.0.0.0

S*  0.0.0.0/0 [1/0] via 10.0.0.2
O   192.168.20.0/24 [110/2] via 10.0.0.2, 00:01:25, GigabitEthernet0/1
C   192.168.10.0/24 is directly connected, GigabitEthernet0/0
L   192.168.10.1/32 is directly connected, GigabitEthernet0/0
C   10.0.0.0/30 is directly connected, GigabitEthernet0/1
L   10.0.0.1/32 is directly connected, GigabitEthernet0/1
```

Example OSPF route:

```ios
O 192.168.20.0/24 [110/2] via 10.0.0.2, 00:01:25, GigabitEthernet0/1
```

| Component | Meaning |
| --- | --- |
| O | Route learned through OSPF. |
| 192.168.20.0/24 | Destination network and prefix length. |
| 110 | Administrative distance. |
| 2 | Routing protocol metric. |
| 10.0.0.2 | Next-hop IPv4 address. |
| 00:01:25 | Time since the route was last updated. |
| GigabitEthernet0/1 | Outgoing interface. |

### Administrative Distance vs. Metric

- **Administrative Distance (AD):** Used to prefer one routing information source over another for the same destination prefix.
- **Metric:** Used by a routing protocol to evaluate available paths.

Common Cisco default administrative distances:

| Route Source | AD |
| --- | ---: |
| Connected | 0 |
| Static | 1 |
| Internal EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

Administrative distance and metrics help determine which routes are installed. Longest prefix match determines which installed route is used to forward a packet.

### Useful Verification Commands

```ios
show ip route
show ipv6 route
show ip interface brief
show ipv6 interface brief
```

These commands help inspect addressing, interface availability, and routing information.

## References

- [RFC 791 - Internet Protocol (IPv4)](https://www.rfc-editor.org/info/rfc791/)
- [RFC 8200 - Internet Protocol Version 6 (IPv6)](https://www.rfc-editor.org/info/rfc8200/)
- [Cisco - Understanding Administrative Distance](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html)