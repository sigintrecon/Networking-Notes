# ICMP — Internet Control Message Protocol

## Table of Contents

1. [What is ICMP?](#1-what-is-icmp)
2. [Why Do We Need ICMP?](#2-why-do-we-need-icmp)
3. [ICMP vs TCP vs UDP](#3-icmp-vs-tcp-vs-udp)
4. [Important ICMP Types](#4-important-icmp-types)
5. [How Ping Works](#5-how-ping-works)
6. [Understanding TTL](#6-understanding-ttl)
7. [Traceroute and ICMP](#7-traceroute-and-icmp)
8. [Ping Commands](#8-ping-commands)
9. [Traceroute Commands](#9-traceroute-commands)
10. [Nmap Host Discovery](#10-nmap-host-discovery)
11. [ICMP Filtering and Firewall Behavior](#11-icmp-filtering-and-firewall-behavior)
12. [Practical Scenarios](#12-practical-scenarios)
13. [Common Mistakes](#13-common-mistakes)
14. [eJPT Quick Revision](#14-ejpt-quick-revision)
15. [Useful Resources](#15-useful-resources)
16. [Learning Progress](#16-learning-progress)

---

## 1. What is ICMP?

**ICMP (Internet Control Message Protocol)** is a network-layer control protocol used by network devices to communicate diagnostic information and report network errors.

It helps devices understand what is happening during IP communication.

For example:

- Is a destination responding to network probes?
- Is a destination unreachable?
- Has a packet exceeded its TTL?
- Which routers are involved in the path to a destination?

ICMP does not carry normal application data like HTTP or FTP.

### Important Facts

| Property | Value |
|---|---|
| Full Name | Internet Control Message Protocol |
| Network Layer | Layer 3 |
| ICMPv4 IP Protocol Number | 1 |
| ICMPv6 Next Header Number | 58 |
| TCP/UDP Port | None |
| Main Uses | Diagnostics and error reporting |

**Important:** ICMP does not use TCP or UDP ports. It is carried directly inside IP packets.

## 2. Why Do We Need ICMP?

Imagine your computer sends a packet to another network, but the destination cannot be reached.

Without useful error reporting, troubleshooting becomes difficult.

ICMP helps communicate problems such as:

- Destination Unreachable
- Time Exceeded
- Other network-related errors

It also provides diagnostic mechanisms such as Echo Request and Echo Reply, which are used by `ping`.

## 3. ICMP vs TCP vs UDP

| Feature | ICMP | TCP | UDP |
|---|---|---|---|
| Purpose | Diagnostics and error reporting | Reliable communication | Connectionless communication |
| Ports | No | Yes | Yes |
| Transport Layer Protocol | No | Yes | Yes |
| IP Protocol Number | 1 (IPv4) | 6 | 17 |
| Common Example | Ping | SSH, HTTPS | DNS, DHCP |

**Remember:** ICMP is not a transport-layer protocol. It works alongside IP to provide control and diagnostic information.

## 4. Important ICMP Types

These ICMP types are particularly useful for understanding Ping and Traceroute.

| ICMP Type | Name | Purpose |
|---|---|---|
| 0 | Echo Reply | Responds to an Echo Request |
| 3 | Destination Unreachable | Reports that a destination or network cannot be reached |
| 8 | Echo Request | Requests a response from a destination |
| 11 | Time Exceeded | Reports that a packet's TTL expired |

### Echo Request and Echo Reply

When a computer runs `ping`, it sends an ICMP Echo Request.

If the destination responds, it sends an ICMP Echo Reply.

```text
Your Computer
     |
     | ICMP Echo Request (Type 8)
     |
     v
Destination
     |
     | ICMP Echo Reply (Type 0)
     |
     v
Your Computer
```

### Destination Unreachable

ICMP Type 3 indicates that a destination or network cannot be reached.

Possible reasons include routing problems or network filtering. The specific ICMP code provides more detail about the reason.

### Time Exceeded

ICMP Type 11 is commonly associated with TTL expiration.

A router may send this message when a packet's TTL reaches zero.

## 5. How Ping Works

`ping` is a network diagnostic utility that commonly uses ICMP Echo Request and Echo Reply.

Example:

```bash
ping 8.8.8.8
```

The basic process:

1. Your computer sends an Echo Request.
2. The destination receives the request.
3. The destination may send an Echo Reply.
4. Your computer measures the round-trip time.

### Understanding Ping Output

Example:

```text
Reply from 8.8.8.8: bytes=32 time=31ms TTL=117
```

| Field | Meaning |
|---|---|
| Reply from | Responding IP address |
| bytes=32 | ICMP data size |
| time=31ms | Round-trip time |
| TTL=117 | Remaining TTL in the received IP packet |

**RTT (Round-Trip Time):** The time taken for a request to reach the destination and its response to return.

### Important Limitation

Ping failure does not prove that a host is offline.

Possible reasons:

- ICMP is blocked by a firewall.
- The destination does not respond to Echo Requests.
- A routing problem exists.
- Network filtering is present.

Always consider other forms of connectivity testing.

## 6. Understanding TTL

**TTL (Time To Live)** is an IP header field that limits how long a packet can remain in the network.

Each router forwarding an IPv4 packet normally decreases its TTL by at least one.

When TTL reaches zero, the router discards the packet and may return ICMP Type 11 — Time Exceeded.

### Example

```text
Computer
  |
  | TTL = 3
  v
Router 1
  | TTL = 2
  v
Router 2
  | TTL = 1
  v
Router 3
  | TTL expires
  v
Packet discarded
  |
  | ICMP Time Exceeded
  v
Source Computer
```

### Why Is TTL Important?

- Prevents packets from circulating indefinitely.
- Helps identify routing problems.
- Makes Traceroute possible.

### Common Initial TTL Values

| Operating System / Device | Common Initial TTL |
|---|---:|
| Linux | 64 |
| Windows | 128 |
| Some network devices | 255 |

These are common defaults, not guaranteed values.

### TTL-Based Hop Estimation

Suppose a response arrives with TTL 117.

If its original TTL was 128:

```text
128 - 117 = 11
```

This suggests approximately 11 forwarding hops.

**Caution:** The original TTL is not always known. TTL alone cannot reliably identify an operating system or establish an exact route.

## 7. Traceroute and ICMP

Traceroute is a diagnostic technique used to discover the routers along the path to a destination.

It works by sending probes with gradually increasing TTL values.

### How It Works

1. First probe is sent with TTL 1.
2. The first router decreases TTL to zero and may return ICMP Time Exceeded.
3. The next probe uses TTL 2.
4. The second router may return ICMP Time Exceeded.
5. The process continues until the destination is reached or the probe limit is reached.

```text
Source
  |
  | TTL 1
  v
Router 1 ---- ICMP Time Exceeded
  |
  | TTL 2
  v
Router 2 ---- ICMP Time Exceeded
  |
  | TTL 3
  v
Destination
```

Traceroute implementations may use UDP, ICMP Echo, or TCP probes. Do not assume every traceroute uses the same probe type.

## 8. Ping Commands

### 8.1 Basic Ping

**Linux:**

```bash
ping 8.8.8.8
```

**Windows:**

```cmd
ping 8.8.8.8
```

**Purpose:** Check whether the destination responds to ICMP Echo Requests.

**When to use:**
- Basic connectivity troubleshooting.
- Checking whether a destination responds to ICMP.
- Measuring approximate round-trip time.

### 8.2 Send a Specific Number of Packets

**Linux:**

```bash
ping -c 4 8.8.8.8
```

**Windows:**

```cmd
ping -n 4 8.8.8.8
```

**Purpose:** Send exactly four Echo Requests.

**When to use:**
- Quick connectivity testing.
- Avoiding an indefinitely running ping.
- Comparing packet loss across tests.

### 8.3 Set the TTL Value

**Linux:**

```bash
ping -t 5 8.8.8.8
```

**Windows:**

```cmd
ping -i 5 8.8.8.8
```

**Purpose:** Set the outgoing IPv4 packet TTL to 5.

**When to use:**
- Understanding TTL behavior.
- Testing how far a packet can travel.
- Learning how TTL expiration works.

Note: These flags differ between Linux and Windows.

### 8.4 Specify Packet Size

**Linux:**

```bash
ping -s 100 8.8.8.8
```

**Windows:**

```cmd
ping -l 100 8.8.8.8
```

**Purpose:** Set the ICMP data payload size to 100 bytes.

**When to use:**
- Basic packet-size testing.
- Investigating possible MTU-related issues.

### 8.5 IPv6 Ping

**Linux:**

```bash
ping -6 2606:4700:4700::1111
```

**Windows:**

```cmd
ping -6 2606:4700:4700::1111
```

**Purpose:** Test IPv6 connectivity using ICMPv6.

**When to use:**
- Checking IPv6 reachability.
- Troubleshooting IPv6 network communication.

## 9. Traceroute Commands

### 9.1 Linux Traceroute

```bash
traceroute 8.8.8.8
```

**Purpose:** Display the routers along the path to a destination.

**When to use:**
- Investigating routing problems.
- Understanding the network path.
- Identifying where probes stop receiving responses.

Some Linux distributions require installing `traceroute` first.

### 9.2 Windows Tracert

```cmd
tracert 8.8.8.8
```

**Purpose:** Perform route tracing on Windows.

**When to use:**
- Troubleshooting network paths on Windows.
- Identifying routers that respond to TTL-limited probes.

### 9.3 Traceroute with a Specific Maximum Hop Count

**Linux:**

```bash
traceroute -m 10 8.8.8.8
```

**Windows:**

```cmd
tracert -h 10 8.8.8.8
```

**Purpose:** Limit the maximum number of hops to 10.

**When to use:**
- Limiting the duration of a route investigation.
- Testing a specific portion of a network path.

### Understanding `* * *`

Example:

```text
1  192.168.1.1
2  * * *
3  10.10.10.1
```

`* * *` means the probes did not receive a response within the timeout.

Possible reasons:

- Firewall filtering.
- Router configured not to respond.
- Probe or response packet loss.
- Rate limiting.

It does not automatically mean that the router is offline.

## 10. Nmap Host Discovery

Nmap can use ICMP and TCP probes to determine whether hosts appear reachable.

Official Nmap documentation:

https://nmap.org/book/man-host-discovery.html

### 10.1 ICMP Echo Discovery

```bash
nmap -sn -PE 192.168.1.0/24
```

**Flags:**

| Flag | Meaning |
|---|---|
| `-sn` | Host discovery only; disable port scanning |
| `-PE` | Send ICMP Echo Request probes |

**Purpose:** Discover hosts that respond to ICMP Echo Requests on a network.

**When to use:**
- Basic network discovery.
- Finding responsive devices in an authorized subnet.
- Checking ICMP-based host discovery behavior.

### 10.2 Skip Host Discovery

```bash
nmap -Pn -p 22,80,443 192.168.1.10
```

**Flags:**

| Flag | Meaning |
|---|---|
| `-Pn` | Skip normal host discovery and assume the target is up |
| `-p` | Specify ports to scan |

**Purpose:** Scan the specified ports without relying on normal host discovery.

**When to use:**
- When Ping or normal discovery probes are filtered.
- When you have reason to scan a target despite missing discovery responses.

**Important:** `-Pn` does not confirm that the host is online. It tells Nmap to proceed as if it is up.

### 10.3 TCP SYN Host Discovery

```bash
nmap -sn -PS22,80,443 192.168.1.0/24
```

**Flag:**

- `-PS`: Send TCP SYN discovery probes.
- `22,80,443`: Destination TCP ports used for the probes.

**Purpose:** Attempt host discovery using TCP SYN probes.

**When to use:**
- When ICMP Echo responses are filtered.
- When testing reachability through commonly accessible TCP services.

### 10.4 TCP ACK Host Discovery

```bash
nmap -sn -PA80,443 192.168.1.0/24
```

**Flag:**

- `-PA`: Send TCP ACK discovery probes.

**Purpose:** Attempt host discovery using TCP ACK probes.

**When to use:**
- When comparing different discovery techniques.
- When testing network behavior involving TCP filtering.

### 10.5 ICMP Timestamp Discovery

```bash
nmap -sn -PP 192.168.1.0/24
```

**Flag:**

- `-PP`: Send ICMP Timestamp Request probes.

**Purpose:** Attempt host discovery using ICMP Timestamp Requests.

**When to use:**
- Learning additional Nmap ICMP discovery techniques.
- Testing environments where this ICMP message type is supported.

### 10.6 ICMP Address Mask Discovery

```bash
nmap -sn -PM 192.168.1.0/24
```

**Flag:**

- `-PM`: Send ICMP Address Mask Request probes.

**Purpose:** Attempt host discovery using ICMP Address Mask Requests.

**When to use:**
- Understanding Nmap's additional ICMP discovery methods.
- Specialized network troubleshooting and lab exercises.

These less-common ICMP discovery probes may be blocked or unsupported. Prioritize `-PE`, `-PS`, `-PA`, and `-Pn` for initial eJPT study.

### 10.7 Disable DNS Resolution

```bash
nmap -sn -n 192.168.1.0/24
```

**Flag:**

- `-n`: Disable DNS resolution.

**Purpose:** Prevent Nmap from performing reverse DNS lookups.

**When to use:**
- Faster network discovery when hostnames are unnecessary.
- Keeping output focused on IP addresses.

### Nmap Discovery Quick Reference

| Command / Flag | Purpose | Typical Use |
|---|---|---|
| `-sn` | Host discovery only | Discover hosts without port scanning |
| `-PE` | ICMP Echo Request | ICMP-based discovery |
| `-Pn` | Skip host discovery | Scan without normal discovery |
| `-PS` | TCP SYN discovery | Alternative when ICMP is filtered |
| `-PA` | TCP ACK discovery | Alternative TCP discovery probe |
| `-PP` | ICMP Timestamp | Additional ICMP discovery |
| `-PM` | ICMP Address Mask | Additional ICMP discovery |
| `-n` | Disable DNS resolution | Avoid DNS lookups |

**Remember:** Nmap may use different discovery probes depending on scan conditions, privileges, and options. The flags above let you control specific discovery behavior.

## 11. ICMP Filtering and Firewall Behavior

A firewall may block ICMP Echo Requests while allowing TCP traffic.

Example:

```text
Target: 192.168.1.25

Ping: Request timed out

TCP Port 80: Open
TCP Port 443: Open
```

### Correct Interpretation

- ICMP Echo did not receive a response.
- TCP connectivity to ports 80 and 443 was established.
- The host is reachable through those TCP services.
- Ping failure does not prove the host is offline.

### eJPT Lesson

Never conclude that a host is offline based only on a failed Ping.

Use other discovery methods and interpret the results carefully.

## 12. Practical Scenarios

### Scenario 1 — Ping Fails

```text
Ping 192.168.1.10
Request timed out.
```

**Question:** Is the host offline?

**Answer:** Not necessarily. ICMP may be blocked, or the host may not respond to Echo Requests.

### Scenario 2 — TCP Ports Are Open

```text
Ping: Request timed out
Port 22: Open
Port 80: Open
```

**Conclusion:** TCP connectivity to the host is demonstrated by the open ports. ICMP Echo did not receive a response.

### Scenario 3 — TTL Expires

A packet is sent with TTL 1 and the first router returns ICMP Type 11.

**Conclusion:** The packet's TTL expired at that router.

### Scenario 4 — Nmap Uses `-Pn`

```bash
nmap -Pn -p 22,80 192.168.1.10
```

**Question:** What does `-Pn` do?

**Answer:** Skips normal host discovery and assumes the target is up for scanning.

### Scenario 5 — Nmap Uses `-sn -PE`

```bash
nmap -sn -PE 192.168.1.0/24
```

**Question:** What does this command do?

**Answer:** Performs host discovery using ICMP Echo Request probes without port scanning.

## 13. Common Mistakes

| Mistake | Correct Understanding |
|---|---|
| Ping failure means host is offline | ICMP may be filtered |
| ICMP uses port 1 | IPv4 protocol number 1, not a TCP/UDP port |
| `-Pn` confirms the host is online | It assumes the host is up for scanning |
| Every traceroute uses ICMP probes | Probe types depend on implementation |
| `* * *` means router is down | It means no probe response was received |
| TTL identifies an OS with certainty | TTL is only a weak heuristic |

## 14. eJPT Quick Revision

1. ICMPv4 uses IP protocol number 1.
2. ICMPv6 uses Next Header number 58.
3. ICMP does not use TCP/UDP ports.
4. Echo Request = Type 8.
5. Echo Reply = Type 0.
6. Destination Unreachable = Type 3.
7. Time Exceeded = Type 11.
8. TTL prevents packets from circulating indefinitely.
9. Traceroute uses progressively increasing TTL values.
10. Ping failure does not prove a host is offline.
11. `-sn` performs host discovery without port scanning.
12. `-PE` sends ICMP Echo Request probes.
13. `-Pn` skips normal host discovery and assumes the target is up for scanning.
14. `-PS` and `-PA` provide TCP-based discovery alternatives.

## 15. Useful Resources

### Nmap Cheatsheet

A dedicated command reference for Nmap flags and usage:

**[SIGINTRECON — Nmap Cheatsheet](https://github.com/sigintrecon/nmap-cheatsheet)**

### Official Documentation

- [Nmap Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Linux Ping Manual](https://man7.org/linux/man-pages/man8/ping.8.html)
- [Traceroute Manual](https://man7.org/linux/man-pages/man8/traceroute.8.html)

### TryHackMe

- [What is Networking?](https://tryhackme.com/room/whatisnetworking)
- [Introductory Networking](https://tryhackme.com/room/introtonetworking)
- [Active Reconnaissance](https://tryhackme.com/room/activerecon)
- [Wireshark 101](https://tryhackme.com/room/wireshark)

Room content and access requirements may change.

## 16. Learning Progress

| Learning Area | Status |
|---|---|
| ICMP Core Theory | Complete |
| ICMP Types | Complete |
| Ping and TTL | Complete |
| Traceroute | Complete |
| Nmap Discovery Theory | Complete |
| eJPT Assessment | 12/12 PASS |
| Linux/Windows Command Execution | Pending |
| Traceroute Practical | Pending |
| Nmap Discovery Practical | Pending |
| Wireshark Packet Analysis | Pending |

**Note:** Practical verification will be completed when a suitable computer is available. Theory completion does not mean practical execution has been completed.

---

*Part of the SIGINTRECON Networking Notes — eJPT Preparation Track.*
