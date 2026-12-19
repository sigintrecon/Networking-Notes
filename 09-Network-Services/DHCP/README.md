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
11. [Further Learning](#11-further-learning)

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

## 11. Further Learning

The following topics will be added to this README as we progress through DHCP.

- [ ] DHCP Scope and Address Pool
- [ ] DHCP Reservation
- [ ] Static IP vs DHCP Reservation
- [ ] DHCP Relay Agent
- [ ] DHCP Starvation Attack
- [ ] Rogue DHCP Server
- [ ] DHCP Snooping
- [ ] DHCP Practical Commands
- [ ] Wireshark DHCP Packet Analysis
- [ ] Knowledge Assessment

---

**Documentation Status:** In Progress

**Learning Path:** Networking → Network Services → DHCP

**Repository:** [SigintRecon/Networking-Notes](https://github.com/sigintrecon/Networking-Notes)

