
# Module 07 — Routing

> **Networking Fundamentals · Module 07**
>
> Routing explains how devices and routers move IP packets between networks. This module covers routing decisions, routing tables, gateways, route types, packet forwarding, TTL, traceroute, dynamic routing, and practical network commands.

---

## Learning Objectives

By the end of this module, you should be able to:

- Explain routing and why it is required.
- Understand the difference between Layer 2 switching and Layer 3 routing.
- Identify when a device communicates directly and when it uses a default gateway.
- Understand ARP's role in local and remote communication.
- Read and interpret Windows and Linux routing tables.
- Distinguish connected, static, dynamic, and default routes.
- Understand Longest Prefix Match (LPM).
- Explain how routers forward packets.
- Understand TTL and how it prevents indefinite routing loops.
- Use `ping`, `tracert`, `traceroute`, `ipconfig`, `ip route`, and `route print`.
- Understand dynamic routing protocols, including OSPF and BGP.
- Explain routing concepts used in network reconnaissance and pivoting.

---

## 1. What Is Routing?

Routing is the process of selecting a path for an IP packet to reach its destination network.

A device uses its routing table to decide where to send a packet.

Two important networking devices are involved:

| Device | OSI Layer | Main Function | Uses |
|---|---|---|---|
| Switch | Layer 2 | Forwards frames within a LAN | MAC addresses |
| Router | Layer 3 | Forwards packets between networks | IP addresses |

### Simple Example

Imagine two computers connected to different networks:

- PC-A: `192.168.1.10/24`
- PC-B: `192.168.2.20/24`

These computers belong to different subnets.

A Layer 2 switch alone cannot perform normal IP routing between these separate networks. A router or another Layer 3 device is required.

**Important:** A Layer 3 switch can also perform routing. Routing is not limited to dedicated physical routers.

---

## 2. Why Is Routing Needed?

Consider this network:

```text
Network A: 192.168.1.0/24
Network B: 192.168.2.0/24

PC-A                                      PC-B
192.168.1.10                              192.168.2.20
     |                                         |
  [Switch]                                  [Switch]
     |                                         |
     |                                         |
192.168.1.1 -------- [Router] -------- 192.168.2.1
                     R1
```

PC-A wants to communicate with PC-B.

First, PC-A checks whether `192.168.2.20` belongs to its own subnet.

- PC-A's network: `192.168.1.0/24`
- Destination network: `192.168.2.0/24`
- Result: Different networks.

Therefore, PC-A sends the packet towards its default gateway: `192.168.1.1`.

The router checks its routing table and forwards the packet towards Network B.

**Key idea:** A device needs a Layer 3 path to communicate with a different IP network.

---

## 3. Understanding the Default Gateway

A default gateway is the next-hop router used by a device when its routing table has no more specific matching route for a destination.

In a typical home or office LAN, the default gateway is the router's IP address on that local network.

Example:

```text
PC IP Address:       192.168.1.10
Subnet Mask:         255.255.255.0
CIDR Prefix:         /24
Default Gateway:     192.168.1.1
```

### How Does It Work?

Suppose the PC wants to communicate with `8.8.8.8`.

1. PC checks its IP address and subnet mask.
2. It determines that `8.8.8.8` is outside its local subnet.
3. It checks its routing table.
4. If the default route is selected, the next hop is `192.168.1.1`.
5. PC uses ARP to discover the gateway's MAC address if it is not already known.
6. PC sends an Ethernet frame to the gateway's MAC address.

The IP packet still contains:

```text
Source IP:      192.168.1.10
Destination IP: 8.8.8.8
```

The Ethernet frame contains:

```text
Destination MAC: Default Gateway's MAC address
```

**Important:** The default gateway is not necessarily used for every packet. If a more specific route exists, that route may be selected instead.

### What If the Default Gateway Is Unavailable?

- Devices on the same subnet may still communicate.
- Communication with remote networks will generally fail if no alternative route exists.
- A device may still reach some remote destinations if it has another valid route.

### What If No Default Gateway Is Configured?

Local subnet communication can still work.

However, remote communication requires another matching route.

---

## 4. ARP and Routing: How They Work Together

ARP stands for Address Resolution Protocol.

It helps a device discover the MAC address associated with an IPv4 address on its local network.

A common misunderstanding is that a PC uses ARP to discover the MAC address of every remote destination.

That is incorrect.

### Case A: Destination Is on the Same Subnet

Example:

```text
PC-A:       192.168.1.10/24
PC-B:       192.168.1.20/24
```

Both devices are in `192.168.1.0/24`.

PC-A:

1. Determines that PC-B is on the local subnet.
2. Checks its ARP cache.
3. If necessary, broadcasts an ARP request.
4. Learns PC-B's MAC address.
5. Sends the Ethernet frame directly to PC-B.

### Case B: Destination Is on a Different Subnet

Example:

```text
PC-A:             192.168.1.10/24
Default Gateway:  192.168.1.1
Remote PC:        192.168.2.20
```

PC-A:

1. Determines that the destination is on a different subnet.
2. Checks its routing table.
3. Selects a route through the default gateway.
4. Uses ARP to discover the gateway's MAC address.
5. Sends the frame to the gateway.

PC-A does **not** ARP for the remote PC's MAC address.

### Remember

| Destination | ARP Resolves |
|---|---|
| Same subnet | Destination device's MAC |
| Different subnet | Next-hop gateway's MAC |

ARP resolves a local Layer 2 next-hop address. It does not route packets between networks.

---

## 5. Understanding Routing Tables

A routing table is a collection of entries that tells a device where to send IP packets.

Both computers and routers maintain routing tables.

A routing table can contain:

- Destination network
- Subnet mask or prefix length
- Gateway / next hop
- Outgoing interface
- Metric
- Route source or type

### Linux — Example `ip route` Output

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
10.0.0.0/8 via 192.168.1.1 dev eth0
```

| Destination | Next Hop | Interface | Meaning |
|---|---|---|---|
| `default` | `192.168.1.1` | `eth0` | Use gateway when no more specific route matches |
| `192.168.1.0/24` | Direct | `eth0` | Local connected network |
| `10.0.0.0/8` | `192.168.1.1` | `eth0` | Reach 10.x.x.x through gateway |

### Understanding `On-link`

Windows routing tables may show:

```text
192.168.1.0    255.255.255.0    On-link
```

`On-link` means the destination network is directly reachable through that interface.

No separate next-hop router is required for that route.

### Windows — Example `route print` Output

```text
Network Destination   Netmask         Gateway       Interface
0.0.0.0               0.0.0.0         192.168.1.1   192.168.1.10
192.168.1.0           255.255.255.0   On-link       192.168.1.10
127.0.0.0             255.0.0.0       On-link       127.0.0.1
```

### Routing Table Columns

| Column | Explanation |
|---|---|
| Network Destination | Destination network or address |
| Netmask | Subnet mask of the destination |
| Gateway | Next-hop router, or gateway field |
| Interface | Local interface used for forwarding |
| Metric | Route preference/cost value |

**Metric:** When otherwise comparable routes exist, a lower metric is generally preferred. However, route selection also depends on prefix specificity and platform-specific routing rules.

### Useful Special Entries

| Entry | Meaning |
|---|---|
| `127.0.0.0/8` | IPv4 loopback range |
| `127.0.0.1` | Localhost |
| `192.168.1.10/32` | A single host route |
| `192.168.1.255/32` | Example subnet broadcast address for a /24 |
| `224.0.0.0/4` | IPv4 multicast range |
| `255.255.255.255/32` | Limited broadcast |

---

## 6. Types of Routes

There are four important route categories to understand.

### 6.1 Connected Route

A connected route represents a network directly attached to a router interface.

Example:

```text
Router Interface IP: 192.168.1.1/24
```

The router can install this connected route:

```text
192.168.1.0/24
```

It becomes available when the interface has an IP configuration and is operational.

**Example:**

```text
R1
Interface: 192.168.1.1/24
Status: UP

Connected Network: 192.168.1.0/24
```

If the interface is administratively down or otherwise not operational, the connected route will generally not be active.

### 6.2 Static Route

A static route is manually configured by an administrator.

Example topology:

```text
Network A                    Network B
192.168.1.0/24                192.168.2.0/24

PC-A ---- R1 -------- R2 ---- PC-B
         10.0.0.1   10.0.0.2
```

Suppose R1 needs to reach `192.168.2.0/24` through R2.

A static route can be configured:

```text
Destination: 192.168.2.0/24
Next Hop:    10.0.0.2
```

The route tells R1 to send packets for Network B to R2.

**Important:** The next hop must be reachable through an appropriate route/interface. Return traffic also needs a valid route.

### 6.3 Dynamic Route

A dynamic route is learned through a routing protocol.

Routers exchange routing information and update their routing tables.

Examples:

- RIP
- OSPF
- EIGRP
- BGP

An administrator configures the routing protocol; routers then exchange information according to that protocol.

Dynamic routing is useful in larger networks where manually maintaining every route would be difficult.

### 6.4 Default Route

A default route is used when no more specific matching route is available.

For IPv4:

```text
Destination: 0.0.0.0/0
Gateway:     192.168.1.1
```

`0.0.0.0/0` represents the default route.

It is the least-specific IPv4 route because it matches any IPv4 destination.

Think of it as:

"If no more specific route tells me where to go, send the packet here."

### Route Types Compared

| Route Type | How It Is Created | Example |
|---|---|---|
| Connected | Directly attached operational interface | `192.168.1.0/24` |
| Static | Manually configured | Route via `10.0.0.2` |
| Dynamic | Learned through routing protocols | OSPF-learned route |
| Default | Configured or learned fallback route | `0.0.0.0/0` |

---

## 7. Longest Prefix Match (LPM)

Longest Prefix Match is the routing rule used to select the most specific matching route.

A higher CIDR prefix length means a smaller and more specific network.

For example:

| Prefix | Approximate Address Count |
|---|---:|
| `/8` | 16,777,216 |
| `/16` | 65,536 |
| `/24` | 256 |
| `/32` | 1 |

### Example Routing Table

```text
10.0.0.0/8       via 192.168.1.1
10.1.0.0/16      via 192.168.1.2
10.1.1.0/24      via 192.168.1.3
0.0.0.0/0        via 192.168.1.1
```

Destination:

```text
10.1.1.50
```

Check the matching routes:

| Route | Does It Match? |
|---|---|
| `10.0.0.0/8` | Yes |
| `10.1.0.0/16` | Yes |
| `10.1.1.0/24` | Yes |
| `0.0.0.0/0` | Yes, fallback match |

The `/24` route is the most specific match.

Therefore:

```text
Selected Route: 10.1.1.0/24
Next Hop:       192.168.1.3
```

### Another Example

Routing table:

```text
192.168.0.0/16     via 10.0.0.3
192.168.10.0/24    via 10.0.0.2
0.0.0.0/0          via 10.0.0.1
```

Destination:

```text
192.168.10.50
```

Both `/16` and `/24` match. The `/24` route wins.

Selected next hop:

```text
10.0.0.2
```

### Important Rule

Do not select a route simply because it has the highest prefix length.

First identify which routes actually match the destination. Then select the matching route with the longest prefix.

---

## 8. Wildcard Mask vs Subnet Mask

A wildcard mask is commonly used in Cisco access control lists and some routing protocol configurations.

It is the inverse of the subnet mask.

Example:

```text
Subnet Mask:   255.255.255.0
Wildcard Mask: 0.0.0.255
```

Calculate each octet:

```text
255 - 255 = 0
255 - 255 = 0
255 - 255 = 0
255 - 0   = 255
```

Result:

```text
0.0.0.255
```

Another example:

```text
Subnet Mask:   255.255.0.0
Wildcard Mask: 0.0.255.255
```

**Remember:** Routing tables normally display destination prefixes such as `/24` or subnet masks. Wildcard masks are not the normal notation for ordinary route entries.

---

## 9. How a Router Forwards a Packet

When a router receives an IP packet, it performs a forwarding decision.

A simplified process:

1. Receives an Ethernet frame.
2. Processes the frame and extracts the IP packet.
3. Checks the destination IP address.
4. Looks for matching entries in its routing table.
5. Selects the most specific matching route.
6. Determines the outgoing interface and next hop.
7. Resolves the next-hop MAC address if needed.
8. Builds a new Layer 2 frame and forwards the packet.

### What Happens to IP and MAC Addresses?

Suppose PC-A sends a packet to a remote PC-B.

At the first LAN:

```text
Ethernet Source MAC:      PC-A MAC
Ethernet Destination MAC: R1 LAN MAC

IP Source:                192.168.1.10
IP Destination:           192.168.2.10
```

When R1 forwards the packet onto another Ethernet network, it creates a new Layer 2 frame.

The MAC addresses change for the next link.

Normally, the source and destination IP addresses remain the same across routers, unless a function such as NAT changes them.

**Key distinction:**

- MAC addresses are used for local Layer 2 delivery.
- IP addresses identify the source and destination at Layer 3.
- Routers forward packets between networks by using IP routing decisions.

---

## 10. Complete Packet Journey — PC-A to PC-B

Consider this example:

```text
Network A: 192.168.1.0/24
Network B: 192.168.2.0/24

PC-A                  R1                 R2                  PC-B
192.168.1.10      192.168.1.1        192.168.2.1          192.168.2.10
                       |                 |
                       +---- Transit ----+
```

For a clearer next-hop example, assume R1 and R2 also have a transit network:

```text
PC-A
192.168.1.10/24
    |
    | Default Gateway: 192.168.1.1
    |
R1 LAN: 192.168.1.1
R1 Transit: 10.0.0.1
    |
    | 10.0.0.0/30
    |
R2 Transit: 10.0.0.2
R2 LAN: 192.168.2.1
    |
    |
PC-B
192.168.2.10/24
```

PC-A wants to send a packet to PC-B.

### Step 1 — PC-A Checks the Destination

PC-A compares `192.168.2.10` with its local subnet.

Its own network is `192.168.1.0/24`.

The destination is remote.

### Step 2 — PC-A Selects the Gateway

PC-A selects its default gateway:

```text
192.168.1.1
```

It resolves the gateway MAC address using ARP if required.

### Step 3 — R1 Checks Its Routing Table

R1 receives the packet and checks its own routing table.

It needs a route to `192.168.2.0/24`.

Suppose R1 has:

```text
192.168.2.0/24 via 10.0.0.2
```

R1 forwards the packet to R2.

### Step 4 — R2 Checks Its Routing Table

R2 checks its own routing table.

Since `192.168.2.0/24` is directly connected, R2 forwards the packet to PC-B's LAN.

### Step 5 — PC-B Receives the Packet

PC-B receives the packet.

For communication in the opposite direction, a valid return path must also exist.

**Important:** Every router makes its own forwarding decision using its own routing table. R1 does not use R2's routing table.

---

## 11. TTL — Time To Live

TTL is a field in the IPv4 header.

It prevents packets from circulating indefinitely due to routing loops.

Each router that forwards an IPv4 packet decreases its TTL by at least one.

When TTL reaches zero, the router discards the packet and typically sends an ICMP Time Exceeded message to the source.

### Example

A packet starts with TTL `64`.

```text
Initial TTL: 64

After Router 1: 63
After Router 2: 62
After Router 3: 61
```

After three router hops, the TTL is `61`.

### Another Example

A packet reaches a router with TTL `1`.

The router decrements the TTL:

```text
1 → 0
```

The router discards the packet instead of forwarding it.

### Remember

- TTL decreases at each router hop.
- Switches do not normally decrement IP TTL when simply forwarding frames at Layer 2.
- TTL is not a time duration in seconds.
- TTL prevents packets from looping forever.

---

## 12. Traceroute and Tracert

Traceroute tools show the sequence of network hops between your device and a destination.

They help identify the routers that respond along a network path.

| Operating System | Command |
|---|---|
| Windows | `tracert` |
| Linux | `traceroute` |

### How Does Traceroute Work?

Traceroute sends probes with increasing TTL values.

For example:

```text
Probe 1: TTL = 1
Probe 2: TTL = 2
Probe 3: TTL = 3
Probe 4: TTL = 4
```

What happens?

1. The first probe expires at the first router.
2. That router may return an ICMP Time Exceeded message.
3. The next probe reaches the second router before expiring.
4. The process continues with increasing TTL values.
5. Eventually, a probe may reach the destination.

Different traceroute implementations use different probe types, such as ICMP, UDP, or TCP.

### Windows Example

```cmd
tracert 8.8.8.8
```

Example output:

```text
Tracing route to 8.8.8.8

  1     2 ms     1 ms     2 ms  192.168.1.1
  2    12 ms    10 ms    11 ms  10.0.0.1
  3    25 ms    23 ms    24 ms  203.0.113.1
  4    35 ms    34 ms    36 ms  8.8.8.8
```

Interpretation:

- Hop 1: Local gateway.
- Hop 2: Next responding router.
- Hop 3: Another responding router.
- Hop 4: Destination reached.

The response times are measured separately for each probe. They are not cumulative totals.

### Understanding `* * *`

Example:

```text
  3     *     *     *
```

This means all three probes timed out without receiving a response within the timeout period.

It does NOT prove that the router is down.

Possible reasons:

- ICMP responses are filtered.
- The router does not respond to traceroute probes.
- Responses are rate-limited or deprioritized.
- Packet loss occurred.
- The probe or response was delayed.

### Partial Responses

Example:

```text
  3     *     45 ms     *
```

Interpretation:

- One probe received a response in 45 ms.
- Two probes timed out.

The router may be forwarding traffic normally while responding inconsistently to diagnostic probes.

### Linux Example

```bash
traceroute 8.8.8.8
```

If `traceroute` is not installed, it may need to be installed using your Linux distribution's package manager.

### Useful Option

On Windows:

```cmd
tracert -d 8.8.8.8
```

`-d` prevents reverse DNS lookup of intermediate router addresses.

This can make output faster and simpler.

---

## 13. Dynamic Routing

Dynamic routing allows routers to exchange network information through routing protocols.

Instead of manually configuring every remote network, an administrator configures a routing protocol and routers learn routes from other routers.

### How It Works

1. Administrator configures a routing protocol.
2. Routers exchange routing information.
3. Routers evaluate the information according to protocol rules.
4. Valid routes may be installed in their routing tables.
5. Routing information can change when network topology changes.

Dynamic routing is not artificial intelligence. Routers follow protocol rules and configured policies.

### Common Routing Protocols

| Protocol | Type / Purpose | Key Idea |
|---|---|---|
| RIP | Distance Vector | Uses hop count |
| OSPF | Link State | Uses cost and topology information |
| EIGRP | Advanced Distance Vector | Cisco-developed routing protocol |
| BGP | Path Vector | Exchanges routes between Autonomous Systems |

### Static vs Dynamic Routing

| Static Routing | Dynamic Routing |
|---|---|
| Manually configured | Learned through routing protocols |
| Suitable for simple or fixed paths | Useful in changing or larger networks |
| Administrator maintains routes | Routers exchange routing information |
| No routing protocol required | Requires protocol configuration |

---

## 14. BGP — Border Gateway Protocol

BGP is the routing protocol used to exchange routing information between Autonomous Systems (AS).

An Autonomous System is a network or group of networks under a common routing administration and policy.

For example:

```text
AS 65001                 AS 65002
ISP-A ------------------ ISP-B
          BGP
```

Different Internet Service Providers use BGP to exchange information about reachable IP prefixes.

### Important Terms

- **AS:** Autonomous System.
- **Inter-AS routing:** Routing between different Autonomous Systems.
- **Intra-AS routing:** Routing within an Autonomous System.
- **BGP:** Commonly used for Inter-AS routing.
- **OSPF:** Commonly used for Intra-AS routing.

BGP is a fundamental part of how the global Internet exchanges routing information.

---

## 15. Private and Public IPv4 Addresses in Routing

Routers may forward packets to both private and public IPv4 destinations.

The three private IPv4 ranges are:

| Private Range | CIDR |
|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` |

Examples:

```text
192.168.1.5    Private
10.20.5.10     Private
172.20.5.10    Private
8.8.8.8        Public
```

Private addresses are commonly used inside home, office, and enterprise networks.

A private address is not directly globally routable on the public Internet. Networks commonly use NAT to allow private-addressed devices to communicate with public destinations.

---

## 16. Practical Networking Commands

This section contains commands for inspecting connectivity, network configuration, routing tables, and network paths.

Use these commands on your own computer or an authorized lab.

### 16.1 Windows — `ipconfig`

Displays network interface configuration.

```cmd
ipconfig
```

Shows details such as:

- IPv4 address
- Subnet mask
- Default gateway

For detailed information:

```cmd
ipconfig /all
```

This also shows details such as MAC address, DNS servers, DHCP information, and interface configuration.

Example:

```text
IPv4 Address:      192.168.1.10
Subnet Mask:       255.255.255.0
Default Gateway:   192.168.1.1
```

### 16.2 Windows — `route print`

Displays the Windows routing table.

```cmd
route print
```

Show IPv4 routes:

```cmd
route print -4
```

Look for:

```text
Network Destination: 0.0.0.0
Netmask:              0.0.0.0
Gateway:              192.168.1.1
```

This is the default route.

### 16.3 Linux — `ip route`

Displays the Linux IPv4 routing table.

```bash
ip route
```

Equivalent common form:

```bash
ip route show
```

Example:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

### 16.4 Windows and Linux — `ping`

`ping` tests IP reachability by sending ICMP Echo Requests and waiting for Echo Replies.

Windows:

```cmd
ping 192.168.1.1
```

Linux:

```bash
ping -c 4 192.168.1.1
```

Example output:

```text
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
```

Important fields:

- `Reply`: A response was received.
- `time`: Round-trip time.
- `TTL`: TTL value in the received response.

**Important:** A failed ping does not automatically mean the destination is down. ICMP may be blocked or deprioritized.

Likewise, a successful ping does not prove that every TCP or UDP service is accessible.

### 16.5 Windows — `tracert`

Shows responding hops towards a destination.

```cmd
tracert 8.8.8.8
```

Avoid reverse DNS lookup:

```cmd
tracert -d 8.8.8.8
```

### 16.6 Linux — `traceroute`

```bash
traceroute 8.8.8.8
```

It displays the responding hops and probe times.

### 16.7 Windows and Linux — `arp`

Displays the local ARP cache.

Windows:

```cmd
arp -a
```

Linux:

```bash
ip neigh
```

These commands help inspect IP-to-MAC neighbor mappings.

Remember that ARP is for local IPv4 neighbor resolution, not remote Internet host MAC discovery.

### 16.8 Useful Command Summary

| Command | Platform | Purpose |
|---|---|---|
| `ipconfig` | Windows | Show IP configuration |
| `ipconfig /all` | Windows | Detailed interface configuration |
| `route print` | Windows | Show routing table |
| `route print -4` | Windows | Show IPv4 routes |
| `ip route` | Linux | Show routing table |
| `ping <IP>` | Both | Test ICMP reachability |
| `tracert <IP>` | Windows | Trace responding hops |
| `traceroute <IP>` | Linux | Trace responding hops |
| `arp -a` | Windows | Show ARP cache |
| `ip neigh` | Linux | Show neighbor cache |

---

## 17. Adding and Removing Routes

The following commands modify routing tables. They require appropriate privileges and should only be used on your own system or an authorized lab.

### Linux

Show routes:

```bash
ip route
```

Add a static route:

```bash
sudo ip route add 10.10.0.0/16 via 192.168.1.1
```

Add a default route:

```bash
sudo ip route add default via 192.168.1.1
```

Delete a route:

```bash
sudo ip route del 10.10.0.0/16
```

These changes are generally temporary and may not survive reboot.

### Windows

Show routes:

```cmd
route print
```

Add a static route:

```cmd
route add 10.10.0.0 mask 255.255.0.0 192.168.1.1
```

Add a persistent route:

```cmd
route -p add 10.10.0.0 mask 255.255.0.0 192.168.1.1
```

Delete a route:

```cmd
route delete 10.10.0.0
```

Persistent routes are intended to remain after a reboot.

**Warning:** Incorrect route changes can disrupt your network connectivity. Understand the route and next hop before modifying a real system.

---

## 18. Real-World Example — Reaching a Public Destination

Suppose your laptop wants to send traffic to `8.8.8.8`.

Your configuration:

```text
PC IP:          192.168.1.10/24
Gateway:        192.168.1.1
Destination:    8.8.8.8
```

The process:

1. PC checks whether `8.8.8.8` is on its local subnet.
2. It determines that the destination is remote.
3. It checks the routing table.
4. The default route matches.
5. PC resolves the gateway's MAC address using ARP if needed.
6. PC sends an Ethernet frame to the gateway.
7. The router receives the packet and checks its own routing table.
8. The router forwards it to the next hop.
9. Other routers continue forwarding it until the destination network is reached.

The actual path may contain multiple routers, and NAT may be performed along the way.

---

## 19. Routing in Cybersecurity

Routing knowledge is important for network reconnaissance, internal network assessment, and authorized red-team operations.

### 19.1 Network Reconnaissance

An assessor may inspect:

```cmd
ipconfig /all
route print
arp -a
```

Or on Linux:

```bash
ip addr
ip route
ip neigh
```

This helps identify:

- Local IP addresses and subnets.
- Default gateway.
- Available network interfaces.
- Known local neighbors.
- Routes to other networks.

### 19.2 Network Reachability

A route indicates where traffic should be forwarded.

It does not guarantee that the destination will accept the connection.

A firewall may block traffic even when a valid route exists.

Distinguish:

- **Routing:** Is there a network path?
- **Firewall:** Is the traffic permitted?
- **Service availability:** Is the destination service listening and responding?

### 19.3 Pivoting

Pivoting is a technique used in authorized assessments to reach another network through an intermediate host.

Example:

```text
Network A             Network B              Network C

Attacker  --------  Pivot Host  --------  Lab Target
                  (Dual-homed host)
```

The pivot host has access to both networks.

It can act as an intermediate point through which authorized traffic is forwarded or tunneled.

**Important:** Merely having a route or a dual-homed host does not automatically bypass a firewall. Forwarding configuration, tunnel setup, routing, and firewall policies all matter.

### 19.4 Static Route Manipulation

Changing routes can redirect traffic.

This is a sensitive administrative operation and can disrupt connectivity or expose traffic if misconfigured.

In security assessments, route changes should be performed only with explicit authorization and a clear understanding of their impact.

### 19.5 Why This Matters for Red Teaming

Understanding routing helps an operator:

- Identify network boundaries.
- Understand which internal subnets may be reachable.
- Interpret traceroute results.
- Recognize possible pivot points.
- Distinguish routing failures from firewall restrictions.
- Understand the network layout before further enumeration.

---

## 20. Common Mistakes and Misunderstandings

1. **Assuming every packet goes to the default gateway.**  
   A more specific matching route may be selected instead.

2. **Assuming ARP discovers remote host MAC addresses.**  
   For remote destinations, the sender resolves the next-hop gateway MAC.

3. **Confusing a PC's routing table with a router's routing table.**  
   Every device makes forwarding decisions using its own routing information.

4. **Assuming a switch performs normal inter-subnet routing.**  
   A Layer 2 switch forwards frames; a Layer 3 device performs routing.

5. **Assuming a `/8` route beats a `/24` route.**  
   When both match, `/24` is more specific and wins.

6. **Assuming a default route is used only for Internet traffic.**  
   It is a fallback for any destination without a more specific matching route.

7. **Assuming `* * *` means a router is down.**  
   It means the probes did not receive responses within the timeout.

8. **Assuming a successful ping guarantees service access.**  
   ICMP reachability does not prove that a TCP or UDP service is available.

9. **Assuming a route guarantees firewall permission.**  
   Routing and security policy are separate.

10. **Forgetting the return path.**  
    Communication often requires a valid route in both directions.

11. **Assuming TTL is measured in seconds.**  
    IPv4 TTL is decremented by routers, not used as a wall-clock timer.

12. **Assuming dynamic routes are learned without configuration.**  
    Routing protocols must be configured and operate according to their rules.

---

## 21. Quick Revision

| Concept | Remember |
|---|---|
| Routing | Selecting a path for IP packets |
| Switch | Layer 2, forwards frames using MAC addresses |
| Router | Layer 3, forwards packets between networks |
| Default Gateway | Next-hop router for remote destinations when the default route is selected |
| Routing Table | Contains destination routes and forwarding information |
| Connected Route | Directly attached network |
| Static Route | Manually configured route |
| Dynamic Route | Learned through routing protocols |
| Default Route | `0.0.0.0/0` |
| LPM | Most specific matching route wins |
| ARP | Resolves a local IPv4 next-hop MAC address |
| On-link | Destination is directly reachable on the interface |
| TTL | Decreases at each router hop |
| Traceroute | Uses probes with increasing TTL to identify responding hops |
| BGP | Exchanges routes between Autonomous Systems |
| OSPF | Commonly used for routing within an AS |
| Pivoting | Uses an intermediate host to reach another network |

---

## 22. Practice Questions

Try to answer these without looking at the explanations above.

### Conceptual Questions

1. What is routing, and why is it needed?
2. What is the difference between a Layer 2 switch and a router?
3. What is a default gateway?
4. Why does a PC use the gateway's MAC address when communicating with a remote subnet?
5. What does `On-link` mean in a routing table?
6. What is the difference between a connected route and a static route?
7. What is the purpose of a default route?
8. What is Longest Prefix Match?
9. What happens when a packet's TTL reaches zero?
10. Does `* * *` in traceroute prove that a router is down?
11. What is the difference between static and dynamic routing?
12. What is BGP used for?
13. Why does a route not guarantee that a firewall will allow a connection?
14. What role can a pivot host play in an authorized network assessment?

### Scenario-Based Questions

**Scenario 1 — Default Gateway**

```text
PC IP:       10.0.0.5/8
Gateway:     10.0.0.1
Destination: 172.16.1.1
```

Is the destination on the local subnet? What will the PC do?

**Scenario 2 — Longest Prefix Match**

A routing table contains:

```text
192.168.0.0/16
192.168.1.0/24
0.0.0.0/0
```

A packet arrives for `192.168.1.50`.

Which route will be selected, and why?

**Scenario 3 — TTL**

A packet starts with TTL `64` and passes through three routers.

What is its TTL after the third router forwards it?

**Scenario 4 — Traceroute**

Traceroute displays:

```text
*    45 ms    *
```

What does this tell you about the three probes?

**Scenario 5 — Static Route**

R1 needs to reach `192.168.50.0/24` through a reachable next-hop router at `10.0.0.2`.

What information does the static route need?

**Scenario 6 — Pivoting**

An authorized lab host in Network B can access Network A and Network C.

What role can it perform, and why does its presence not guarantee that firewall restrictions are bypassed?

### Practical Exercises

Run these commands on your own computer or an authorized lab.

**Windows**

```cmd
ipconfig /all
route print
route print -4
arp -a
ping 192.168.1.1
tracert 8.8.8.8
tracert -d 8.8.8.8
```

**Linux**

```bash
ip addr
ip route
ip neigh
ping -c 4 192.168.1.1
traceroute 8.8.8.8
```

After running them, answer:

1. What is your IPv4 address?
2. What is your subnet mask?
3. What is your default gateway?
4. Which routing table entry represents your default route?
5. Which interface is used for your local network?
6. What does your ARP/neighbor table contain?
7. What is the first responding hop in traceroute?
8. Do all traceroute hops respond?
9. If a hop does not respond, can you conclude that it is down?

---

## Module Completion Checklist

- [ ] Explain routing and its purpose.
- [ ] Understand default gateway selection.
- [ ] Explain ARP for local and remote destinations.
- [ ] Read a Windows routing table.
- [ ] Read a Linux routing table.
- [ ] Distinguish connected, static, dynamic, and default routes.
- [ ] Apply Longest Prefix Match.
- [ ] Explain packet forwarding and Layer 2 header changes.
- [ ] Understand TTL and routing loops.
- [ ] Interpret traceroute output.
- [ ] Understand RIP, OSPF, EIGRP, and BGP at a basic level.
- [ ] Explain network reachability and firewall differences.
- [ ] Understand the purpose of pivoting.
- [ ] Run the basic networking commands.

---

**Module 07 — Routing**

*Study note: Understand the routing decision first, then practice interpreting actual command output. Do not memorize commands without understanding what their results mean.*
