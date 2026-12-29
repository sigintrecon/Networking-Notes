# NAT — Network Address Translation

> **Module:** Networking Foundation — NAT & PAT  
> **Learning approach:** Theory → Packet Flow → Practical Verification → Security Implications

## 1. What is NAT?

**Network Address Translation (NAT)** is a networking technique that modifies IP address information in packet headers as traffic passes through a router or another NAT-capable device.

NAT is commonly used to allow devices with private IPv4 addresses to communicate with external networks through public IP addresses.

For example, multiple devices in a home network can access the internet through a router without each device requiring its own public IPv4 address.

**Important:** NAT is not a complete security solution and does not replace a firewall.

## 2. Private IP vs Public IP

Before understanding NAT, we need to understand the difference between private and public IPv4 addresses.

### 2.1 Private IPv4 Addresses

Private IP addresses are used inside private networks such as:

- Home networks
- Office networks
- Enterprise LANs
- Internal server networks

RFC 1918 defines three private IPv4 address ranges.

| Private Range | CIDR | Total Addresses |
|---|---|---:|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | 16,777,216 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | 1,048,576 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | 65,536 |

**Important:** Only 172.16.0.0 through 172.31.255.255 belongs to the RFC 1918 private range. Not every 172.x.x.x address is private.

Private addresses are not globally routed across the public internet.

### 2.2 Public IPv4 Addresses

Public IP addresses are globally unique, internet-routable addresses allocated through the public addressing system.

They allow devices and services to communicate across the internet.

However, not every address outside the RFC 1918 ranges is an ordinary public unicast address. Special-purpose and reserved ranges also exist.

**Documentation-only IP addresses:**

The following TEST-NET ranges are reserved for documentation and examples:

- 192.0.2.0/24
- 198.51.100.0/24
- 203.0.113.0/24

These should not be treated as real public endpoints.

### 2.3 Private vs Public IP Comparison

| Feature | Private IP | Public IP |
|---|---|---|
| Usage | Internal networks | Internet communication |
| Global routing | Not globally routed | Internet-routable |
| Assignment | Internal network administrator/DHCP | ISP or address provider |
| Uniqueness | Can repeat across separate networks | Globally unique |
| Example | 192.168.1.10 | 198.51.100.10 (documentation example) |

## 3. Router WAN and LAN Interfaces

A typical home router has two important network sides.

### WAN — Wide Area Network

- Faces the ISP or upstream network.
- Connects the local network to the internet.
- May receive a public IP address from the ISP.
- Can also receive a private or shared address when another upstream NAT layer exists.

### LAN — Local Area Network

- Connects local devices.
- Uses private IP addressing in a typical home network.
- The router's LAN IP commonly acts as the devices' default gateway.

### Example Network

~~~text
                  ISP / INTERNET
                        |
                        |
                   ROUTER WAN
                198.51.100.10
                        |
                 +-------------+
                 | NAT ROUTER  |
                 +-------------+
                        |
                   ROUTER LAN
                   192.168.1.1
                        |
             +----------+----------+
             |          |          |
          Laptop      Phone       TV
       192.168.1.10  .1.11      .1.12
~~~

**Important exception:** An ISP modem/ONT may perform routing before the user's router, or the ISP may use Carrier-Grade NAT (CGNAT). Therefore, the router's WAN interface is not guaranteed to have a globally reachable public IP.

## 4. Why Do We Need NAT?

NAT is commonly used for the following reasons:

### 4.1 IPv4 Address Conservation

IPv4 has a limited address space.

Organizations may have hundreds or thousands of internal devices but only a small number of public IPv4 addresses.

NAT, especially when combined with PAT, allows many devices to communicate externally without requiring a dedicated public IP for every device.

### 4.2 Internal Network Flexibility

Organizations can use private IP addressing internally without requiring globally unique public addresses for every device.

### 4.3 Address Translation

NAT modifies packet addressing information so traffic can move between networks using different addressing schemes.

**Security note:** NAT may reduce direct inbound reachability in common configurations, but it should never be treated as a replacement for firewall rules and access controls.

## 5. Basic NAT Packet Flow

Consider this network:

| Device | IP Address |
|---|---|
| Laptop | 192.168.1.10 |
| Router WAN | 198.51.100.10 |
| External Server | 203.0.113.20 |

All addresses above are illustrative documentation addresses.

The laptop wants to communicate with the external server.

### Step 1 — Before NAT

The laptop creates a packet:

~~~text
Source IP:      192.168.1.10
Destination IP: 203.0.113.20
~~~

### Step 2 — Router Receives the Packet

The packet reaches the router through its LAN interface.

The router performs routing and NAT processing according to its configuration.

### Step 3 — Source Address Translation

The source IP is translated:

~~~text
Before NAT:

Source:      192.168.1.10
Destination: 203.0.113.20

After NAT:

Source:      198.51.100.10
Destination: 203.0.113.20
~~~

### Step 4 — External Server Responds

The external server sends its response to the router's public-facing address.

The router uses its translation/connection state to associate the response with the originating internal flow.

### Step 5 — Packet Reaches Laptop

The router translates the destination back to the internal address and forwards the packet to the laptop.

This is a simplified address-translation example. When multiple internal devices share one public address using transport-layer ports, PAT is involved.

See: [PAT README](../PAT/README.md).

## 6. Types of NAT

There are three important NAT concepts to understand.

### 6.1 Static NAT — One-to-One Mapping

Static NAT creates a fixed mapping between one private IP address and one public IP address.

Example:

~~~text
192.168.1.10  <-->  203.0.113.10
192.168.1.11  <-->  203.0.113.11
192.168.1.12  <-->  203.0.113.12
~~~

Characteristics:

- One private IP maps to one public IP.
- Mapping is fixed.
- Each mapped internal address generally requires a dedicated public address.
- Inbound reachability is possible, subject to routing and firewall policies.

**Use case:** A company wants a server to have a stable one-to-one public IP mapping.

### 6.2 Dynamic NAT — Address Pool

Dynamic NAT allocates public IP addresses from a configured pool.

Example:

- Company has 100 internal computers.
- Company has 10 available public IP addresses.
- Router allocates available public addresses as needed.

~~~text
Internal Network          Public IP Pool

192.168.1.10  --------->  203.0.113.10
192.168.1.11  --------->  203.0.113.11
192.168.1.12  --------->  203.0.113.12
                           ...
                           203.0.113.19
~~~

Characteristics:

- Uses a public IP address pool.
- Allocations are temporary.
- Public addresses can become available again after mappings are released.
- If all addresses are occupied, additional devices may be unable to obtain a translation.

### 6.3 PAT — Port Address Translation

PAT allows multiple internal devices to share one public IP address by using transport-layer port numbers to distinguish flows.

It is also called NAT Overload.

See the dedicated [PAT documentation](../PAT/README.md).

## 7. Port Forwarding and DNAT

**DNAT stands for Destination Network Address Translation.**

DNAT changes the destination address and, when configured, destination port of an incoming packet.

Port forwarding is a common configuration that uses DNAT to direct incoming traffic to a particular internal device and service.

### 7.1 Why Is Port Forwarding Needed?

Consider a router:

~~~text
Public IP: 198.51.100.10

Internal Network:
PC-A: 192.168.1.10
PC-B: 192.168.1.11
PC-C: 192.168.1.12
~~~

An external client sends traffic to:

~~~text
198.51.100.10:8080
~~~

Without an appropriate inbound mapping, the router may not know which internal device should receive this unsolicited connection.

The administrator can configure a forwarding rule.

### 7.2 Port Forwarding Rule

Example:

| Setting | Value |
|---|---|
| External IP | 198.51.100.10 |
| External Port | 8080 |
| Protocol | TCP |
| Internal IP | 192.168.1.10 |
| Internal Port | 80 |

The rule means:

~~~text
198.51.100.10:8080
          |
          v
      NAT ROUTER
          |
          | DNAT
          v
192.168.1.10:80
~~~

Before DNAT:

~~~text
Destination: 198.51.100.10:8080
~~~

After DNAT:

~~~text
Destination: 192.168.1.10:80
~~~

Notice that the external and internal ports do not have to be the same.

### 7.3 Multiple Internal Devices Through One Public IP

Different external ports can forward traffic to the same internal service port on different computers.

| Internal Device | Internal Destination | External Destination |
|---|---|---|
| PC-A | 192.168.1.10:8080 | Public-IP:8001 |
| PC-B | 192.168.1.11:8080 | Public-IP:8002 |
| PC-C | 192.168.1.12:8080 | Public-IP:8003 |

~~~text
Public-IP:8001  ->  192.168.1.10:8080
Public-IP:8002  ->  192.168.1.11:8080
Public-IP:8003  ->  192.168.1.12:8080
~~~

With ordinary port forwarding, the same WAN IP, transport protocol, and external port cannot simultaneously identify multiple different internal destinations.

Different external ports or another architecture, such as a reverse proxy, can be used instead.

### 7.4 Static NAT vs Port Forwarding

| Static NAT | Port Forwarding |
|---|---|
| Maps an internal IP to a public IP | Maps an incoming port/protocol to an internal destination |
| Commonly one-to-one address mapping | Often uses one public IP for multiple internal services |
| Not limited to a specific application port | Rules specify particular ports and protocols |

These concepts are related but not interchangeable.

## 8. NAT and Inbound Connectivity

An outbound connection commonly creates translation state that allows its return traffic to reach the originating internal device.

An unsolicited inbound connection usually has no matching translation entry.

A typical NAT router therefore does not automatically know which internal host should receive it.

An explicit port-forwarding rule or another inbound access mechanism may be required.

**Important:** NAT behavior and firewall behavior are separate considerations. Even if a forwarding rule exists, firewall policy may still block the traffic.

## 9. Double NAT and CGNAT

### 9.1 Double NAT

Double NAT occurs when traffic passes through two separate NAT devices.

Example:

~~~text
Internal Device
      |
      v
Home Router (NAT)
      |
      v
ISP Gateway (NAT)
      |
      v
Internet
~~~

Inbound connectivity may require compatible configuration on both NAT devices.

### 9.2 Carrier-Grade NAT (CGNAT)

Some ISPs place multiple customers behind shared public IPv4 addresses.

In this situation, the customer's router may receive a shared or private WAN address rather than a globally reachable public address.

Consequently, configuring port forwarding on the customer's own router may not be sufficient because another NAT layer is controlled by the ISP.

## 10. Cybersecurity and Pentesting Relevance

NAT is important during network reconnaissance and attack-surface analysis.

Key observations:

- One public IP may represent multiple internal devices.
- Multiple open ports do not necessarily indicate multiple internal hosts.
- Different external ports may map to different internal services.
- One internal host may run multiple services on different ports.
- Reverse proxies may route requests to multiple backend systems.
- Exposed port-forwarding rules can increase the organization's attack surface.
- NAT does not replace firewall rules or service hardening.

### Nmap Reconnaissance Example

Suppose a scan returns:

~~~text
PORT      STATE SERVICE
8001/tcp  open  http
8002/tcp  open  http
8003/tcp  open  http
~~~

What can we conclude?

**Confirmed observations:**

- Three TCP ports are reachable.
- HTTP services were identified on those ports.

**Unconfirmed assumptions:**

- Three different internal computers exist.
- Each port belongs to a different physical server.
- The ports must be configured through port forwarding.

Possible explanations include:

1. Three separate internal servers.
2. One server running three HTTP services.
3. A reverse proxy routing to multiple backend servers.

**Reconnaissance rule:** Report what the evidence confirms. Do not infer private network topology from public port numbers alone.

## 11. Knowledge Check

1. What are the three RFC 1918 private IPv4 ranges?
2. What is the difference between WAN and LAN interfaces?
3. Why is NAT commonly used in home and enterprise networks?
4. How does Static NAT differ from Dynamic NAT?
5. What does DNAT change in an incoming packet?
6. Why can different external ports forward to the same internal port on different devices?
7. What is the difference between Double NAT and CGNAT?
8. Why does an open public port not prove that a separate internal host exists?

---

**Documentation Status:** Initial NAT theory documented. More topics, packet-flow examples, practical verification, and pentesting implications will be appended as the learning module progresses.

## 12. SNAT vs DNAT — Packet-Level Difference

The key difference is which IP address field is translated.

- **SNAT (Source Network Address Translation):** Changes the source address of a packet. It is commonly used for outbound connections from a private network.
- **DNAT (Destination Network Address Translation):** Changes the destination address of a packet. It is commonly used for inbound port forwarding.

### 12.1 SNAT Example

An internal laptop sends traffic to an external web server.

Before translation:

~~~text
Source:      192.168.1.50
Destination: 93.184.216.34
~~~

After SNAT:

~~~text
Source:      203.0.113.10
Destination: 93.184.216.34
~~~

The source IP changes; the destination IP remains the same. If PAT is also used, the source port may be translated.

### 12.2 DNAT Example

An external client connects to a public-facing service.

Before DNAT:

~~~text
Source:      198.51.100.25:50000
Destination: 203.0.113.10:8080
~~~

Port-forwarding rule:

~~~text
203.0.113.10:8080 -> 192.168.1.20:80
~~~

After DNAT:

~~~text
Source:      198.51.100.25:50000
Destination: 192.168.1.20:80
~~~

The destination IP and destination port change. The source fields remain unchanged in this simplified example.

### 12.3 Quick Comparison

| Feature | SNAT | DNAT |
|---|---|---|
| Field changed | Source address | Destination address |
| Common use | Outbound address translation | Inbound forwarding |
| Typical example | Private client uses router's public IP | Public port maps to an internal service |
| Port may change? | Source port may change with PAT | Destination port may change with port forwarding |

**Important:** Identify SNAT or DNAT by the packet field being translated, not merely by whether traffic is inbound or outbound.

## 13. Multiple Port-Forwarding Rules on One Public IP

A single public IP can expose services hosted on different internal machines by using different external ports.

Example:

~~~text
203.0.113.10:2222 -> 192.168.1.10:22
203.0.113.10:8080 -> 192.168.1.20:80
203.0.113.10:3389 -> 192.168.1.30:3389
~~~

The router matches the incoming packet against the configured forwarding rule using the destination address, transport protocol, and destination port.

Two internal SSH servers can both listen on port 22 while using different external ports:

~~~text
203.0.113.10:2222 -> 192.168.1.10:22
203.0.113.10:2223 -> 192.168.1.20:22
~~~

With ordinary port forwarding, the same public IP, protocol, and external port cannot simultaneously map to two different internal destinations. A reverse proxy or another application-aware design may provide different routing behavior.

## 14. Double NAT — Practical Inbound Forwarding Example

Double NAT means an inbound connection may need to pass through two NAT devices.

Example topology:

~~~text
Internet
   |
ISP Router
Public IP: 203.0.113.10
   |
ISP Router LAN / downstream WAN: 192.168.1.2
   |
Customer Router
LAN: 192.168.10.1
   |
Laptop: 192.168.10.20
SSH: TCP/22
~~~

To expose the laptop's SSH service, compatible forwarding rules are needed on both routers:

~~~text
ISP Router:
203.0.113.10:2222 -> 192.168.1.2:2222

Customer Router:
192.168.1.2:2222 -> 192.168.10.20:22
~~~

If the upstream router has no forwarding rule, the packet will not reach the downstream router's WAN interface in the required way. Configuring forwarding only on the customer router is therefore normally insufficient.

Possible alternatives include asking the ISP to configure forwarding or using an outbound-initiated VPN/reverse tunnel, where permitted and appropriately secured.

## 15. CGNAT — Inbound Access Limitation

With Carrier-Grade NAT, the ISP performs another translation in its own network and shares public IPv4 address capacity among customers.

A customer may configure port forwarding on their home router, but that does not create a forwarding rule on the ISP's CGNAT gateway. Therefore, home-router port forwarding alone is generally insufficient for unsolicited inbound access through CGNAT.

Double NAT and CGNAT are related but not identical:
- Double NAT describes traffic passing through two NAT devices.
- CGNAT specifically describes NAT performed by an ISP for multiple customers, commonly to share public IPv4 addresses.

## 16. Connection Tracking (conntrack)

A NAT router keeps state about translated flows so that reply packets can be associated with the correct internal endpoint.

Example outbound TCP flow:

~~~text
Original flow:
192.168.1.10:50000 -> 93.184.216.34:443

After source NAT/PAT:
203.0.113.10:40001 -> 93.184.216.34:443
~~~

The router records the original and translated flow information, including protocol and endpoint details.

When the server replies:

~~~text
93.184.216.34:443 -> 203.0.113.10:40001
~~~

The router looks up the matching connection-tracking entry, reverse-translates the destination, and forwards the reply to:

~~~text
192.168.1.10:50000
~~~

The router does not guess which internal host should receive the reply. It uses the saved connection state to find the original internal endpoint.

Connection-tracking entries are stateful and temporary. They may be removed when a connection closes or its state times out. Timeout behavior depends on the device, protocol, and configuration.

## 17. Session 3 Knowledge Check

1. What packet field does SNAT modify?
2. What packet field does DNAT modify?
3. How can two internal SSH servers both use port 22 while being reachable through one public IP?
4. Why must forwarding normally be configured on both devices in a Double NAT setup?
5. Why is home-router port forwarding alone generally insufficient behind CGNAT?
6. How does conntrack associate a reply packet with the correct internal endpoint?
7. Why do multiple open ports on one public IP not prove multiple internal hosts exist?

---

**Documentation Status:** Initial NAT theory and Session 3 advanced NAT concepts documented. Practical verification, Shells & NAT, and final pentesting assessment remain pending.
