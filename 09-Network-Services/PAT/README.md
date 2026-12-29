# PAT — Port Address Translation

> **Module:** Networking Foundation — NAT & PAT   
> **Related documentation:** [NAT README](../NAT/README.md)

## 1. What is PAT?

**Port Address Translation (PAT)** allows multiple internal devices or network flows to share one public IPv4 address by using transport-layer port numbers and translation state to distinguish connections.

PAT is also commonly known as **NAT Overload**.

PAT is a form of NAT and is widely used in home and office routers.

## 2. Why Do We Need PAT?

Consider an office network containing 50 computers.

Each computer has a private IP address, but the office has only one public IPv4 address.

Without PAT, sharing that single public address across multiple independent outbound connections would not work through ordinary one-to-one address translation alone.

PAT allows multiple internal devices to communicate externally through the same public IP address.

Example:

| Device | Private IP |
|---|---|
| PC-A | 192.168.1.10 |
| PC-B | 192.168.1.11 |
| PC-C | 192.168.1.12 |

Shared public IP: 198.51.100.10 (documentation-only example).

## 3. How Does PAT Work?

PAT uses transport-layer port numbers, together with connection/translation state, to distinguish flows.

Consider two computers using the same internal source port.

| Device | Internal Source | Translated Source |
|---|---|---|
| PC-A | 192.168.1.10:51500 | 198.51.100.10:40001 |
| PC-B | 192.168.1.11:51500 | 198.51.100.10:40002 |

Both devices share the same public IP, but their translated source ports are different in this example.

The router maintains a translation table so that returning traffic can be delivered to the correct internal device.

### 3.1 Outbound Packet Flow

Suppose PC-A accesses an external HTTPS server.

Before PAT:

~~~text
Source IP:      192.168.1.10
Source Port:    51500

Destination IP: 203.0.113.20
Destination Port: 443

Protocol: TCP
~~~

After PAT:

~~~text
Source IP:      198.51.100.10
Source Port:    40001

Destination IP: 203.0.113.20
Destination Port: 443

Protocol: TCP
~~~

The router translates the source address and, in this example, the source port.

The destination remains unchanged.

### 3.2 Returning Packet Flow

The external server sends its response to:

~~~text
Destination IP:   198.51.100.10
Destination Port: 40001
~~~

The router checks its PAT translation state.

It identifies the corresponding internal endpoint:

~~~text
192.168.1.10:51500
~~~

The response is then forwarded to PC-A.

## 4. PAT Translation Table

A simplified conceptual translation table:

| Protocol | Internal Source | Translated Public Source |
|---|---|---|
| TCP | 192.168.1.10:51500 | 198.51.100.10:40001 |
| TCP | 192.168.1.11:51500 | 198.51.100.10:40002 |
| TCP | 192.168.1.12:51500 | 198.51.100.10:40003 |

The router uses this state to associate returning traffic with the correct internal flow.

**Technical note:** PAT implementations track protocol and flow information, not just a port number in isolation. Port allocation and mapping behavior vary between implementations.

## 5. Connection Tracking and Timeouts

PAT devices do not maintain every translation entry forever.

- Translation state is maintained according to device implementation and protocol behavior.
- Inactive or closed flows may eventually time out.
- When state is removed, a later packet that depends on the old mapping may no longer be associated with the original internal flow.
- A new connection may create a new translation entry.

Timeout values vary by router, protocol, and configuration. There is no single universal timeout.

## 6. PAT vs Static NAT vs Dynamic NAT

| Feature | Static NAT | Dynamic NAT | PAT |
|---|---|---|---|
| Mapping | One-to-one | Pool-based | Many-to-one or many-to-few using ports |
| Public IP usage | Dedicated | Temporary allocation | Shared |
| Port translation | Normally not required | Normally not required | Used to distinguish flows |
| Mapping duration | Fixed | Temporary | State/session dependent |
| Common use | Dedicated address mapping | Public IP pool | Sharing public IPv4 addresses |

## 7. Inbound Traffic and Port Forwarding

PAT commonly supports return traffic for connections initiated from inside because the router has state for those flows.

However, unsolicited inbound traffic usually has no matching translation entry.

If an administrator wants an internal service to be reachable from outside, a port-forwarding/DNAT rule may be configured.

Example:

~~~text
Public-IP:8001 -> 192.168.1.10:8080
Public-IP:8002 -> 192.168.1.11:8080
Public-IP:8003 -> 192.168.1.12:8080
~~~

Notice:

- All internal services use port 8080.
- Each external port is different.
- The router uses the configured forwarding rules to select the internal destination.

For the full explanation, see [NAT — Port Forwarding and DNAT](../NAT/README.md).

## 8. Reverse Shells, Bind Shells, and NAT

Understanding connection direction is important when studying NAT behavior.

### 8.1 Reverse Shell

In a reverse-shell connection:

- The target initiates an outbound connection.
- An external system has a listener waiting for that connection.
- A typical NAT router can create translation state for the outbound flow.
- Return traffic belonging to that flow can use the existing translation state.

However, this does not guarantee success.

Outbound firewall rules, network filtering, routing, and listener reachability can still prevent the connection.

### 8.2 Bind Shell

In a bind-shell connection:

- The target listens on a particular port.
- An external client attempts to initiate an inbound connection.
- A typical NAT router does not automatically know which internal device should receive an unsolicited inbound packet.
- Port forwarding/DNAT or another inbound access mechanism may be required.
- Firewall policy can still block the traffic.

### 8.3 Reverse Shell vs Bind Shell

| Feature | Reverse Shell | Bind Shell |
|---|---|---|
| Connection initiator | Target | External client |
| Target behavior | Initiates outbound connection | Listens for incoming connection |
| NAT behavior | Can use outbound-created state | Usually needs explicit inbound mapping |
| Firewall considerations | Egress filtering matters | Inbound filtering matters |

**Important:** NAT does not universally block bind shells or universally allow reverse shells. Connection direction, NAT state, routing, and firewall policy all matter.

## 9. NAT/PAT and Pentesting Implications

PAT has important implications during reconnaissance.

### 9.1 One Public IP Does Not Mean One Host

Multiple internal devices can share the same public IP.

Therefore, identifying one public IP does not establish how many internal devices exist behind it.

### 9.2 Multiple Open Ports Do Not Mean Multiple Hosts

Example Nmap output:

~~~text
PORT      STATE SERVICE
8001/tcp  open  http
8002/tcp  open  http
8003/tcp  open  http
~~~

This confirms three reachable TCP ports with HTTP services identified.

It does not prove three different internal computers exist.

Possible explanations:

- Three different internal servers.
- One server running three HTTP services.
- A reverse proxy routing traffic to multiple backend systems.

### 9.3 Public and Internal Ports Can Differ

A public port may be translated to a different internal port.

For example:

~~~text
Public-IP:8001 -> 192.168.1.10:8080
~~~

An external scan can identify port 8001 even though the internal application listens on port 8080.

### 9.4 NAT Is Not a Firewall Replacement

PAT and NAT behavior should not be treated as proof that internal systems are secure.

Firewall rules, service exposure, authentication, and system hardening remain important.

**Reconnaissance rule:** Distinguish confirmed scan results from assumptions about internal network topology.

## 10. Knowledge Check

1. What does PAT stand for?
2. Why do multiple devices sharing one public IP need port translation?
3. How can two devices use the same internal source port?
4. What is a PAT translation table?
5. Why can a response packet be delivered to the correct internal device?
6. Why does a typical NAT router not automatically forward unsolicited inbound connections?
7. What is the difference between reverse-shell and bind-shell connection direction?
8. Why do three open HTTP ports not prove three internal hosts exist?

---

**Documentation Status:** Initial PAT theory documented. Connection tracking, practical verification, advanced NAT behavior, and further pentesting scenarios will be appended as the learning module progresses.

## 11. SNAT, DNAT, and PAT — How They Relate

These terms describe related but different parts of address translation:

- **SNAT** changes a packet's source address.
- **DNAT** changes a packet's destination address.
- **PAT** uses transport-layer port translation, along with connection state, so multiple flows can share an address.

Common patterns:
- Outbound client traffic commonly uses SNAT, often combined with PAT.
- Inbound port forwarding commonly uses DNAT, and may also translate the destination port.

Do not identify SNAT or DNAT only from traffic direction. Identify which packet field is changed.

## 12. Connection Tracking — Worked Reply Example

Suppose a laptop opens a TCP connection to an external HTTPS server.

Original flow:

~~~text
192.168.1.10:50000 -> 93.184.216.34:443
~~~

The router translates the source endpoint:

~~~text
203.0.113.10:40001 -> 93.184.216.34:443
~~~

A simplified connection-tracking record associates the original and translated flow:

| Field | Value |
|---|---|
| Protocol | TCP |
| Original source | 192.168.1.10:50000 |
| Translated source | 203.0.113.10:40001 |
| Remote destination | 93.184.216.34:443 |

The server's reply is addressed to the translated endpoint:

~~~text
93.184.216.34:443 -> 203.0.113.10:40001
~~~

The router matches this reply to the saved connection-tracking state, reverse-translates the destination, and forwards it to:

~~~text
192.168.1.10:50000
~~~

The router can deliver the reply to the correct internal device because the saved state associates the translated flow with its original internal endpoint. It does not choose a host by guessing.

Connection-tracking state is temporary. Entries may be removed when a connection closes or times out; exact timeout behavior varies by implementation and protocol.

## 13. Practical Port-Forwarding Scenarios

One public IP can forward different external ports to different internal machines:

~~~text
203.0.113.10:2222 -> 192.168.1.10:22
203.0.113.10:2223 -> 192.168.1.20:22
203.0.113.10:8080 -> 192.168.1.30:80
~~~

Both internal SSH services listen on TCP/22. The external client selects the intended service by connecting to external port 2222 or 2223.

The router uses the configured forwarding rule and the incoming packet's destination port and protocol to select the internal destination.

With ordinary port forwarding, the same public IP, protocol, and external port cannot simultaneously map to two different internal destinations.

## 14. Double NAT and CGNAT — eJPT-Level Summary

**Double NAT:** Traffic passes through two NAT devices. Inbound forwarding may need a compatible rule on both devices. If the upstream router does not forward the traffic, a rule on the downstream router alone normally cannot make the service reachable from the internet.

**CGNAT:** The ISP performs NAT for multiple customers using shared public IPv4 address capacity. A forwarding rule on the customer's home router does not configure the ISP's CGNAT gateway, so it is generally insufficient for unsolicited inbound access.

Possible alternatives, depending on the network and ISP, include requesting a public address/forwarding support or using an outbound-initiated VPN or reverse tunnel.

## 15. Session 3 Knowledge Check

1. What is the difference between SNAT and DNAT?
2. Why can two internal SSH servers both listen on port 22 but use different public external ports?
3. What information does a router use to associate a reply packet with its original internal flow?
4. Why is port forwarding on only the downstream router normally insufficient in a Double NAT setup?
5. Why does CGNAT prevent ordinary home-router port forwarding from being sufficient for inbound access?

---

**Documentation Status:** Initial PAT theory and Session 3 advanced NAT concepts documented. Practical verification, Shells & NAT, and final pentesting assessment remain pending.
