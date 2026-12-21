# DHCP — Dynamic Host Configuration Protocol

> A beginner-friendly guide to understanding DHCP, automatic IP configuration, DORA, DHCP leases, renewal, and expiration.

## Table of Contents

1. [What is DHCP?](#1-what-is-dhcp)
2. [Why Do We Need DHCP?](#2-why-do-we-need-dhcp)
3. [How DHCP Works](#3-how-dhcp-works)
4. [DORA Process](#4-dora-process)
5. [DHCP Ports and Transport Protocol](#5-dhcp-ports-and-transport-protocol)
6. [DHCP Lease](#6-dhcp-lease)
7. [Lease Renewal — T1 and T2](#7-lease-renewal--t1-and-t2)
8. [Lease Expiration](#8-lease-expiration)
9. [Wi-Fi Authentication vs DHCP](#9-wi-fi-authentication-vs-dhcp)
10. [Quick Revision](#10-quick-revision)
11. [DHCP Scope and Address Pool](#11-dhcp-scope-and-address-pool)
12. [DHCP Exclusion](#12-dhcp-exclusion)
13. [DHCP Reservation](#13-dhcp-reservation)
14. [Static IP vs DHCP Reservation](#14-static-ip-vs-dhcp-reservation)
15. [DHCP Relay Agent](#15-dhcp-relay-agent)
16. [DHCP Security](#16-dhcp-security)
17. [DHCP Practical Commands](#17-dhcp-practical-commands)
18. [Wireshark DHCP Packet Analysis](#18-wireshark-dhcp-packet-analysis)
19. [DHCP Knowledge Assessment](#19-dhcp-knowledge-assessment)
20. [Further Learning](#20-further-learning)

---

## 1. What is DHCP?

**DHCP (Dynamic Host Configuration Protocol)** is a network protocol that automatically provides IP configuration to devices connected to a network.

When a device joins a network, it needs certain configuration details to communicate with other devices and access external networks.

DHCP can automatically provide:

| Configuration | Purpose |
|---|---|
| IP Address | Identifies the device on the network. |
| Subnet Mask | Determines the network and host portions of an IP address. |
| Default Gateway | Provides a route to networks outside the local network. |
| DNS Server | Helps resolve domain names into IP addresses. |

Without DHCP, an administrator or user may need to configure these settings manually.

### Simple Example

Imagine your friend visits your home and connects their laptop to your Wi-Fi.

Your friend does not need to manually enter an IP address, subnet mask, gateway, or DNS server.

Your router's DHCP service can automatically provide the required configuration.

This is the basic purpose of DHCP.

---

## 2. Why Do We Need DHCP?

Imagine an office with 100 computers.

Without DHCP, an administrator may have to configure the network settings of every computer manually.

This creates several problems:

- Manual configuration takes time.
- Incorrect settings can cause connectivity problems.
- Two devices may accidentally receive the same IP address.
- Managing IP addresses becomes difficult as the network grows.

DHCP simplifies this process by automatically assigning and managing IP configurations.

### Where Can a DHCP Server Run?

A DHCP service can run on different network devices or servers.

Examples:

- A home router may provide DHCP services to connected devices.
- A dedicated Windows Server or Linux server can provide DHCP services.
- A Layer 3 switch may provide DHCP services if it supports that functionality.
- A router can forward DHCP requests to a DHCP server on another network using a DHCP relay agent.

**Important:** A normal Layer 2 switch generally forwards network traffic. It does not normally act as a DHCP server.

---

## 3. How DHCP Works

DHCP uses a client-server model.

- **DHCP Client:** The device that needs network configuration.
- **DHCP Server:** The service that provides network configuration.

### Basic DHCP Communication

```text
+-------------------+          +-------------------+
|                   |          |                   |
|    DHCP Client    |          |    DHCP Server    |
|                   |          |                   |
|    Laptop         |          |    Router         |
|                   |          |                   |
+-------------------+          +-------------------+
          |                              |
          |                              |
          +------ DHCP Communication ---+
```

When a client needs a new DHCP configuration, it normally follows a process known as **DORA**.

---

## 4. DORA Process

DORA represents the four main messages exchanged during the typical initial DHCP configuration process.

DORA stands for:

1. Discover
2. Offer
3. Request
4. Acknowledgment (ACK)

### 4.1 DHCPDISCOVER

The client does not yet have an IPv4 configuration and needs an IP address.

It sends a DHCPDISCOVER message to find available DHCP servers.

The initial discovery is normally broadcast on the local network.

### 4.2 DHCPOFFER

The DHCP server receives the discovery message and offers an available IP address along with configuration information.

For example:

```text
IP Address:      192.168.1.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:      192.168.1.1
```

This is an offer, not yet the final confirmation.

### 4.3 DHCPREQUEST

The client receives an offer and sends a DHCPREQUEST message to indicate which offered configuration it wants to use.

### 4.4 DHCPACK

The DHCP server sends a DHCPACK message to confirm the requested configuration.

The client can now configure and use the assigned IP address for the lease duration.

### DORA Diagram

```text
              DHCP CLIENT                         DHCP SERVER
                  |                                     |
                  |                                     |
                  |---------- DISCOVER ---------------->|
                  |                                     |
                  |<----------- OFFER ------------------|
                  |                                     |
                  |---------- REQUEST ----------------->|
                  |                                     |
                  |<------------ ACK -------------------|
                  |                                     |
                  |                                     |
                  |       IP Configuration Ready        |
                  |                                     |
```

### DORA at a Glance

| Step | Message | Direction | Purpose |
|---|---|---|---|
| 1 | DHCPDISCOVER | Client → Server | Find DHCP servers. |
| 2 | DHCPOFFER | Server → Client | Offer an IP configuration. |
| 3 | DHCPREQUEST | Client → Server | Request the offered configuration. |
| 4 | DHCPACK | Server → Client | Confirm the configuration. |

**Important:** DORA describes the typical initial configuration process. A client does not necessarily perform the complete DORA sequence every time it reconnects to a network.

---

## 5. DHCP Ports and Transport Protocol

DHCP for IPv4 uses UDP (User Datagram Protocol).

It uses two UDP ports:

| Port | Used By | Purpose |
|---|---|---|
| UDP 67 | DHCP Server | Receives DHCP client requests. |
| UDP 68 | DHCP Client | Receives DHCP server responses. |

### Communication Diagram

```text
        DHCP CLIENT                    DHCP SERVER

        UDP Port 68                    UDP Port 67
             |                              |
             |-------- DHCPDISCOVER ------->|
             |                              |
             |<--------- DHCPOFFER ---------|
             |                              |
             |-------- DHCPREQUEST ------->|
             |                              |
             |<---------- DHCPACK ----------|
             |                              |
```

**Why UDP?**

A client requesting its initial IP configuration may not yet have an IP address.

DHCP therefore uses UDP and broadcast communication where needed, rather than requiring an already-established TCP connection.

During initial DHCP acquisition, a client can use:

```text
Source IP:      0.0.0.0
Destination IP: 255.255.255.255
Source Port:    UDP 68
Destination:    UDP 67
```

`0.0.0.0` represents the client before it has obtained its IPv4 address.

`255.255.255.255` is the limited IPv4 broadcast address.

---

## 6. DHCP Lease

A **DHCP Lease** is the period during which a client is allowed to use the IP configuration assigned by the DHCP server.

DHCP does not necessarily assign an IP address permanently.

Instead, the server provides the configuration for a specific duration.

### Example

Suppose your laptop connects to your home Wi-Fi.

The DHCP server assigns:

```text
IP Address:     192.168.1.10
Lease Duration: 24 Hours
```

This means the client has a lease for that configuration lasting 24 hours, subject to successful renewal.

After the lease is established, the client can use that IP configuration normally.

### Common Lease Duration Examples

Lease duration depends on network requirements and administrator configuration.

| Network Type | Example Lease Duration |
|---|---|
| Home Network | 24 Hours |
| Office Network | 8–24 Hours |
| Guest Wi-Fi | 1–8 Hours |
| Enterprise Network | Hours to Several Days |

These are illustrative examples, not mandatory defaults.

### Why Does DHCP Use Leases?

Imagine 50 visitors connect to a guest Wi-Fi network.

If every visitor receives a permanent IP address, addresses may remain allocated long after visitors leave.

Leases help DHCP servers manage and reuse IP addresses.

---

## 7. Lease Renewal — T1 and T2

A DHCP client does not normally wait until the lease expires before trying to renew it.

DHCP uses two important renewal milestones:

- **T1 — Renewal Time**
- **T2 — Rebinding Time**

For the standard DHCPv4 defaults:

| Milestone | Lease Percentage | Purpose |
|---|---:|---|
| T1 | 50% | Try to renew with the original DHCP server. |
| T2 | 87.5% | Try to renew with any available DHCP server. |

These are default timing ratios and may be configured differently.

### Example: 24-Hour Lease

Suppose a laptop receives a 24-hour lease.

```text
Lease Duration = 24 Hours

T1 = 50% of 24 Hours
   = 12 Hours

T2 = 87.5% of 24 Hours
   = 21 Hours
```

### T1 — Renewal

At T1, the client normally sends a unicast DHCPREQUEST to the DHCP server that originally provided its lease.

If the server approves the request, it responds with DHCPACK.

The lease is extended.

### T2 — Rebinding

If the client does not receive a successful renewal at T1, it continues trying.

At T2, it enters the rebinding stage and broadcasts a DHCPREQUEST so that another available DHCP server may respond.

If a server approves the request, it sends DHCPACK and the lease is extended.

### T1 and T2 Diagram

```text
       0 Hours          12 Hours          21 Hours          24 Hours
          |                 |                 |                 |
          |                 |                 |                 |
       LEASE             T1 RENEWAL        T2 REBINDING      EXPIRY
       START             Unicast           Broadcast
          |                 |                 |                 |
          +-----------------+-----------------+-----------------+
```

**Important:** T1 and T2 are renewal milestones, not lease expiration times.

If renewal succeeds, the server provides a new lease duration. The old expiration time is superseded.

---

## 8. Lease Expiration

What happens if a DHCP lease expires and the client has not successfully renewed it?

The client must stop using the expired IPv4 configuration.

However, this does not necessarily mean the IP address instantly disappears from the device's displayed network settings.

### Example

Suppose:

```text
Client:       Laptop A
IP Address:   192.168.1.10
Lease:        24 Hours
```

After 24 hours, the lease expires without successful renewal.

The following points are important:

1. Laptop A may still display its previous IP address temporarily.
2. The old lease is no longer valid.
3. Laptop A must obtain valid DHCP configuration before continuing to use that address.
4. The DHCP server may eventually make the expired address available for reassignment.
5. Another client may receive the same IP address later.

**Remember:** An IP address being visible in a device's configuration does not automatically mean that the client still has a valid DHCP lease for it.

### Can the Client Get the Same IP Again?

Yes.

Suppose Laptop A's lease expires, but the DHCP server has not assigned `192.168.1.10` to another device.

Laptop A may attempt to verify its previous address by sending DHCPREQUEST in the INIT-REBOOT state.

If the server accepts the request, it responds with DHCPACK.

The client can then use the same IP address under a valid lease.

If the server rejects the address with DHCPNAK, the client must obtain valid configuration, normally by starting the DHCP discovery process.

**Important distinction:**

- DHCPREQUEST: A request sent by the client.
- DHCPACK: Server approval.
- DHCPNAK: Server rejection.

An expired lease does not automatically become valid just because another device has not requested that IP address.

---

## 9. Wi-Fi Authentication vs DHCP

Wi-Fi authentication and DHCP are two separate processes.

Understanding the difference is important.

### Example: A Friend Connects to Your Home Wi-Fi

Imagine your friend visits your home and connects their laptop to your Wi-Fi.

### Step 1 — Wi-Fi Authentication

Your friend enters the Wi-Fi password.

The laptop authenticates with the wireless network and may save the Wi-Fi credentials for future connections.

### Step 2 — DHCP Configuration

After joining the network, the laptop needs valid IP configuration.

It can obtain that configuration from the DHCP server.

### Comparison

| Wi-Fi Authentication | DHCP |
|---|---|
| Connects the device to the wireless network. | Provides IP configuration. |
| Uses saved Wi-Fi credentials when available. | Uses DHCP messages to obtain or renew configuration. |
| Does not assign an IP address. | Assigns IP configuration. |
| Handles wireless network access. | Handles network-layer configuration. |

### Important Scenario

Suppose your friend returns after several days.

The laptop may automatically connect using its saved Wi-Fi password.

However, its previous DHCP lease may have expired.

The laptop may therefore need to obtain or verify its IP configuration again.

**Being connected to Wi-Fi does not guarantee that a device has a valid IP configuration or internet access.**

---

## 10. Quick Revision

| Concept | Remember |
|---|---|
| DHCP | Automatically provides IP configuration. |
| DHCP Client | Device requesting configuration. |
| DHCP Server | Service providing configuration. |
| DORA | Discover, Offer, Request, ACK. |
| UDP 67 | DHCP Server port. |
| UDP 68 | DHCP Client port. |
| DHCP Lease | Period for which assigned configuration is valid. |
| T1 | Default renewal milestone at 50%. |
| T2 | Default rebinding milestone at 87.5%. |
| DHCPACK | Server approves requested configuration. |
| DHCPNAK | Server rejects requested configuration. |
| Lease Expiration | Client must stop using expired configuration. |

### Key Takeaways

- DHCP automates IP configuration.
- DORA is the typical process for obtaining a new DHCP configuration.
- DHCP uses UDP ports 67 and 68.
- DHCP leases are time-limited.
- Clients attempt renewal before lease expiration.
- T1 and T2 are renewal milestones.
- Wi-Fi authentication and DHCP configuration are different processes.
- A client may receive the same IP address again if the DHCP server approves it.

---

## 11. DHCP Scope and Address Pool

### What is a DHCP Scope?

A **DHCP Scope** is a defined network range along with the configuration settings that a DHCP server uses to provide IP configuration to clients.

It tells the DHCP server which network it is responsible for and what configuration should be provided to clients in that network.

### Example

Imagine a home network with the following configuration:

| Setting | Value |
|---|---|
| Network | `192.168.1.0/24` |
| Default Gateway | `192.168.1.1` |
| DHCP Address Range | `192.168.1.100 – 192.168.1.200` |
| DNS Server | `192.168.1.1` |

When a device requests an IP address, the DHCP server uses this scope to determine which configuration and address range apply.

### What is an Address Pool?

An **Address Pool** is the range of IP addresses available for dynamic assignment to DHCP clients.

For example:

```text
DHCP Address Pool:

192.168.1.100
       |
       |
192.168.1.150
       |
       |
192.168.1.200
```

The DHCP server selects an available address from this pool when a client requests network configuration.

### Scope vs Address Pool

| DHCP Scope | Address Pool |
|---|---|
| Defines the DHCP configuration area for a network. | Contains addresses available for dynamic assignment. |
| Includes network settings and allocation rules. | Represents the available IP address range. |
| Can include exclusions and reservations. | Provides addresses to DHCP clients. |

**Remember:** An Address Pool is part of the DHCP Scope. They are related, but they are not exactly the same thing.

---

## 12. DHCP Exclusion

### What is DHCP Exclusion?

A **DHCP Exclusion** is a configuration that prevents a DHCP server from dynamically assigning specific IP addresses within its address range.

Administrators use exclusions to keep certain IP addresses available for devices that use manually configured static IP addresses.

### Example

Imagine a network with this DHCP pool:

```text
DHCP Pool:
192.168.1.100 – 192.168.1.200
```

A network printer has been manually configured with:

```text
Printer IP:
192.168.1.150
```

The administrator does not want the DHCP server to assign this address to another device.

The administrator can configure an exclusion:

```text
Excluded Address:
192.168.1.150
```

Now the DHCP server will not dynamically allocate `192.168.1.150` from that scope.

### Why Do We Need DHCP Exclusion?

Without an exclusion, the DHCP server might assign an address that is already being used by a manually configured device.

This can cause an **IP address conflict**.

An IP conflict occurs when two devices use the same IP address on the same network.

### Example Diagram

```text
DHCP Address Pool
192.168.1.100 – 192.168.1.200
             |
             |
      DHCP Exclusion
       192.168.1.150
             |
             |
   Not dynamically assigned
```

**Important:** DHCP Exclusion does not assign an IP address to the printer. It only prevents the DHCP server from dynamically allocating that address.

---

## 13. DHCP Reservation

### What is DHCP Reservation?

A **DHCP Reservation** allows an administrator to associate a specific client identity with a particular IP address.

The DHCP server uses this reservation to provide the same IP address to that client whenever it requests DHCP configuration, subject to the server's configuration and successful DHCP exchange.

Reservations are commonly based on a client's MAC address or DHCP Client Identifier.

### Example

Imagine an office has a network printer.

The printer has the following identity:

```text
Device:       Office Printer
MAC Address:  AA:BB:CC:11:22:33
Reserved IP:  192.168.1.150
```

The administrator creates a DHCP reservation associating the printer's identity with `192.168.1.150`.

When the printer requests an IP address, the DHCP server recognizes its identity and provides the reserved address.

### DHCP Reservation Flow

```text
+--------------------------+
|      Network Printer     |
|                          |
| MAC: AA:BB:CC:11:22:33   |
+--------------------------+
             |
             | DHCP Request
             |
             v
+--------------------------+
|       DHCP Server        |
|                          |
| Checks Client Identity   |
| Matches Reservation     |
+--------------------------+
             |
             | DHCP Configuration
             |
             v
+--------------------------+
|       192.168.1.150      |
|                          |
|      Reserved IP         |
+--------------------------+
```

### Why Do We Need DHCP Reservations?

Reservations are useful for devices that need predictable IP addresses.

Examples include:

- Network printers.
- CCTV cameras.
- File servers.
- Network-attached storage devices.
- Other infrastructure devices.

**Remember:** With DHCP Reservation, the device still obtains its IP configuration through DHCP. The address is not manually configured on the device.

---

## 14. Static IP vs DHCP Reservation

Both Static IP and DHCP Reservation can provide a device with a consistent IP address.

However, their configuration methods are different.

### What is a Static IP?

A **Static IP** is an IP address manually configured on a device instead of being dynamically obtained from a DHCP server.

### Example

An administrator manually configures a network printer:

```text
IP Address:      192.168.1.155
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:      192.168.1.1
```

The printer uses this manually configured network information.

### Static IP vs DHCP Reservation

| Feature | Static IP | DHCP Reservation |
|---|---|---|
| Configuration | Manually on the device. | On the DHCP server. |
| IP assignment | Device uses its configured address. | DHCP server provides the reserved address. |
| DHCP required for address assignment? | No. | Yes. |
| Central management | Less centralized. | Centrally managed. |
| Consistent IP | Yes, if configuration remains unchanged. | Yes, subject to successful DHCP operation. |

### Simple Example

Imagine you want your office printer to always use `192.168.1.150`.

**Static IP:**

You open the printer's network settings and manually configure `192.168.1.150`.

**DHCP Reservation:**

You configure the DHCP server to associate the printer's identity with `192.168.1.150`.

The result can be similar, but the method is different.

### Important: Avoid IP Conflicts

A manually configured Static IP should not be accidentally assigned to another DHCP client.

Administrators can prevent this by excluding the static address from the DHCP allocation range or by designing the address allocation ranges carefully.

**Remember:** Static IP is configured on the device, while DHCP Reservation is configured on the DHCP server.

---

## 15. DHCP Relay Agent

### The Problem: DHCP Clients on Different Networks

DHCP clients normally use broadcast messages to discover DHCP servers during initial address acquisition.

However, routers do not normally forward local broadcast traffic between different IP networks.

Imagine a company with two networks:

```text
Network A:
192.168.10.0/24

Network B:
192.168.20.0/24
```

The DHCP server is located in Network A, while an employee's laptop is connected to Network B.

The laptop broadcasts DHCPDISCOVER, but the router does not normally forward that broadcast to Network A.

As a result, the DHCP server cannot receive the client's request through normal routing.

### What is a DHCP Relay Agent?

A **DHCP Relay Agent** is a network device or service that forwards DHCP messages between clients and DHCP servers located on different subnets.

It is commonly configured on routers or Layer 3 switches.

Instead of forwarding the client's broadcast as a broadcast, the relay agent forwards the DHCP message to the DHCP server using unicast communication.

### Example Network

```text
+---------------------------+
| Network A                 |
| 192.168.10.0/24           |
|                           |
| DHCP Server               |
| 192.168.10.10             |
+---------------------------+
              |
              |
       +-------------+
       |   Router    |
       |             |
       | DHCP Relay  |
       |   Agent     |
       +-------------+
              |
              |
+---------------------------+
| Network B                 |
| 192.168.20.0/24           |
|                           |
| Employee Laptop           |
| DHCP Client               |
+---------------------------+
```

### How DHCP Relay Works

The simplified process is:

1. The client broadcasts DHCPDISCOVER on its local network.
2. The DHCP Relay Agent receives the broadcast.
3. The relay agent forwards the DHCP message to the DHCP server using unicast.
4. The DHCP server processes the request and selects the appropriate address pool.
5. The server sends DHCPOFFER back through the relay agent.
6. The relay agent delivers the offer to the client.
7. DHCPREQUEST and DHCPACK complete the configuration process through the relay.

### What is giaddr?

DHCP messages contain a field called **giaddr (Gateway IP Address)**.

The DHCP Relay Agent uses this field to identify the subnet from which the client's request originated.

### Example

```text
DHCP Server:
192.168.10.10

Client Network:
192.168.20.0/24

Relay Interface:
192.168.20.1

giaddr:
192.168.20.1
```

The relay agent sets `giaddr` to its client-facing interface address.

The DHCP server uses this information to identify the client's subnet and select the appropriate DHCP Scope.

For example, it can select the address range:

```text
192.168.20.100 – 192.168.20.200
```

### DHCP Server vs DHCP Relay Agent

| DHCP Server | DHCP Relay Agent |
|---|---|
| Provides IP configuration. | Forwards DHCP messages. |
| Manages DHCP leases. | Does not manage client leases. |
| Maintains scopes and address pools. | Helps clients on remote subnets reach the server. |
| Generates DHCP offers and acknowledgments. | Relays messages between clients and servers. |

**Remember:** A DHCP Relay Agent does not assign IP addresses. It acts as a messenger between DHCP clients and DHCP servers on different networks.

---

## 16. DHCP Security

DHCP is designed to provide network configuration automatically, but unauthorized or malicious DHCP activity can affect network availability and client communication.

### 16.1 Rogue DHCP Server

A Rogue DHCP Server is an unauthorized DHCP server operating on a network.

It may provide clients with incorrect network configuration, including:

| DHCP Option | Purpose | Potential Risk |
|---|---|---|
| Option 3 | Default Gateway | Traffic may be redirected through an unauthorized gateway. |
| Option 6 | DNS Servers | DNS queries may be sent to an unauthorized resolver. |

**Example:**

A legitimate network uses:

- Gateway: `192.168.1.1`
- DNS: `192.168.1.1`

An unauthorized DHCP server offers:

- IP Address: `192.168.1.120`
- Gateway: `192.168.1.50`
- DNS: `192.168.1.50`

If a client accepts this configuration, its traffic routing and DNS resolution may be affected.

A Rogue DHCP Server does not automatically intercept traffic. However, malicious configuration can create opportunities for traffic manipulation, redirection, or disruption.

### 16.2 DHCP Starvation Attack

A DHCP Starvation Attack attempts to exhaust the available DHCP address pool.

**How it works:**

1. An attacker generates numerous DHCP requests using different client identities.
2. The DHCP server may allocate or reserve addresses for those clients.
3. Available addresses become exhausted.
4. Legitimate clients may be unable to obtain IP configuration.

**Impact:** DHCP address pool exhaustion can cause network connectivity disruption for legitimate clients.

### 16.3 DHCP Snooping

DHCP Snooping is a Layer 2 security feature supported by managed switches.

It helps prevent unauthorized DHCP servers from providing configuration to network clients.

Switch ports are classified into two categories:

| Port Type | Purpose |
|---|---|
| Trusted | Ports connected to authorized DHCP servers or approved DHCP relay paths. |
| Untrusted | Normal client-facing ports. |

**Example:**

| Switch Port | Connected Device | DHCP Snooping Status |
|---|---|---|
| Port 1 | Authorized DHCP Server | Trusted |
| Port 2 | Office Laptop | Untrusted |
| Port 3 | Employee Desktop | Untrusted |
| Port 5 | Unauthorized DHCP Server | Untrusted |

A switch configured with DHCP Snooping can block server-originated messages such as DHCPOFFER and DHCPACK arriving on an untrusted port.

Client-originated DHCP messages, such as DHCPDISCOVER and DHCPREQUEST, are normally permitted on untrusted ports.

### 16.4 DHCP Snooping Binding Table

A DHCP Snooping-enabled switch can maintain a binding table containing information about DHCP-assigned clients.

Typical fields include:

| Field | Example |
|---|---|
| MAC Address | AA:BB:CC:11:22:33 |
| IP Address | 192.168.1.120 |
| VLAN | 10 |
| Interface | Port 2 |
| Lease Time | Remaining lease duration |

This information can also support other network security features, including IP Source Guard and Dynamic ARP Inspection.

**Security Summary:**

- Rogue DHCP Server: Unauthorized DHCP configuration.
- DHCP Starvation: DHCP address pool exhaustion.
- DHCP Snooping: Helps block unauthorized DHCP server messages.

---

## 17. DHCP Practical Commands

These commands help inspect network configuration during troubleshooting and authorized security assessments.

### 17.1 Linux Commands

#### Inspect Network Interfaces and IP Addresses

```bash
ip addr
```

Displays network interfaces and their assigned IP addresses.

Important information:

- Interface name
- IPv4 and IPv6 addresses
- Network prefix
- Interface state

An assigned IP address alone does not prove that DHCP provided it.

#### Inspect Routing Table

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link
```

Interpretation:

- `default`: Default route.
- `via 192.168.1.1`: Default gateway.
- `dev eth0`: Interface used for the route.
- `192.168.1.0/24`: Directly connected network.

#### Inspect DNS Configuration

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 192.168.1.1
nameserver 1.1.1.1
```

Displays configured DNS resolver addresses.

Note: This file may be managed by NetworkManager or another network configuration service.

#### Inspect NetworkManager Devices

```bash
nmcli device status
```

Displays network device status.

#### Inspect Saved Connections

```bash
nmcli connection show
```

Displays saved network connections.

#### Inspect a Specific Connection

```bash
nmcli connection show "Wired connection 1"
```

Useful IPv4 fields include:

- `ipv4.method`
- `ipv4.addresses`
- `ipv4.gateway`
- `ipv4.dns`

An `ipv4.method` value of `auto` normally indicates automatic IPv4 configuration, commonly through DHCP.

Note: NetworkManager commands are only available when NetworkManager is installed and managing the connection.

### 17.2 Windows Commands

#### Display Network Configuration

```cmd
ipconfig /all
```

Displays detailed network configuration, including:

- DHCP Enabled
- IPv4 Address
- Subnet Mask
- Default Gateway
- DHCP Server
- DNS Servers
- Lease Obtained
- Lease Expires

#### Release DHCP Configuration

```cmd
ipconfig /release
```

Releases the current DHCP-assigned IPv4 configuration.

#### Renew DHCP Configuration

```cmd
ipconfig /renew
```

Requests DHCP configuration or renewal from the DHCP server.

#### Inspect DNS Cache

```cmd
ipconfig /displaydns
```

Displays cached DNS resolver records.

Note: This command inspects DNS cache, not DHCP leases.

**Practical Caution:** Release and renew operations can temporarily interrupt network connectivity. Perform them only on systems and networks you own or are authorized to test.

### 17.3 Pentesting Relevance

During an authorized internal assessment, network configuration commands can help identify:

- Target IP address and subnet.
- Default gateway.
- DHCP server.
- DNS resolvers.
- Network interfaces.
- Routing information.

This information helps understand the target's network environment and supports further network enumeration.

---

## 18. Wireshark DHCP Packet Analysis

**Status: Pending — Hands-on packet capture required.**

Wireshark can capture and inspect DHCP traffic to help understand how clients obtain IPv4 configuration.

The initial DHCP acquisition process normally follows DORA:

1. DHCPDISCOVER
2. DHCPOFFER
3. DHCPREQUEST
4. DHCPACK

### Useful Wireshark Display Filter

```text
dhcp
```

On some older Wireshark versions, the protocol field may be displayed as:

```text
bootp
```

### Packet Analysis Checklist

When a working computer and packet capture environment are available, inspect:

- DHCP message type.
- Client MAC address.
- Offered IP address.
- DHCP Server Identifier.
- Requested IP Address.
- Subnet Mask (Option 1).
- Router (Option 3).
- DNS Servers (Option 6).
- IP Address Lease Time (Option 51).
- DHCP Message Type (Option 53).
- Renewal and rebinding information where present.

Do not mark this section complete until actual packet captures have been inspected.

---

## 19. DHCP Knowledge Assessment

**Status: Pending.**

The assessment should verify understanding of:

- DHCP purpose and client/server model.
- DORA sequence.
- DHCP ports and transport protocol.
- Lease duration, renewal, T1 and T2.
- Lease expiration.
- Wi-Fi authentication versus DHCP.
- DHCP Scope and Address Pool.
- Exclusion versus Reservation.
- Static IP versus DHCP Reservation.
- DHCP Relay and `giaddr`.
- Rogue DHCP Server.
- DHCP Starvation Attack.
- DHCP Snooping.
- Linux and Windows DHCP inspection commands.
- Basic DHCP packet identification.

The assessment should focus on understanding, interpreting network information, and applying DHCP concepts in realistic scenarios.

---

## 20. Further Learning

Useful references:

- [RFC 2131 — Dynamic Host Configuration Protocol](https://datatracker.ietf.org/doc/html/rfc2131)
- [RFC 2132 — DHCP Options and BOOTP Vendor Extensions](https://datatracker.ietf.org/doc/html/rfc2132)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [Linux iproute2 Documentation](https://www.kernel.org/doc/html/latest/networking/index.html)
- [Microsoft ipconfig Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)

**Learning Note:** DHCP fundamentals and command-line inspection have been covered. Hands-on Wireshark packet analysis and the final knowledge assessment remain pending.working-Notes](https://github.com/sigintrecon/Networking-Notes)
