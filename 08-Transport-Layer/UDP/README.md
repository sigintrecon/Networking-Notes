# UDP — User Datagram Protocol

## 1. What Is UDP?

UDP stands for User Datagram Protocol.

It is a connectionless Transport Layer protocol that sends data in individual units called datagrams.

Unlike TCP, UDP does not establish a connection before sending data.

UDP provides best-effort delivery. It does not guarantee that data will arrive, arrive only once, or arrive in the correct order.

Think of UDP like sending an ordinary postcard:

- You write the message.
- You send it.
- You do not establish a session with the receiver first.
- You do not receive a built-in delivery acknowledgment.
- The postcard may arrive, but delivery is not guaranteed.

UDP is useful when an application prefers low protocol overhead and can tolerate loss or handle reliability itself.

Examples of applications and services that use UDP include:

- DNS queries
- DHCP
- NTP
- SNMP
- Voice and video communication
- Online gaming
- QUIC (which provides its own transport features over UDP)

---

## 2. Main Characteristics of UDP

| Feature | Explanation |
|---|---|
| Connectionless | No connection establishment handshake |
| Best-effort | No built-in delivery guarantee |
| Ordering | No built-in ordering guarantee |
| Acknowledgments | No built-in acknowledgments |
| Retransmission | No built-in retransmission |
| Flow Control | No built-in TCP-style flow control |
| Header Size | 8 bytes |
| Data Format | Individual datagrams |
| Checksum | Used for error detection |

**Important:** UDP is not automatically faster than TCP in every situation. It has a smaller header and less built-in protocol machinery, but actual performance depends on the application and network conditions.

---

## 3. How UDP Communication Works

UDP does not require a three-way handshake.

The sender can create a UDP datagram and send it to the destination.

### Example

Your computer sends a DNS query to a DNS server:

```text
Client                         DNS Server
192.168.1.5                    8.8.8.8
     |                             |
     |------ UDP DNS Query ------->|
     |                             |
     |<----- UDP DNS Response -----|
```

The application sends and receives datagrams without establishing a TCP-style connection.

The application may implement its own retries, timeouts, or reliability mechanisms when needed.

---

## 4. UDP Header

UDP has a fixed header size of 8 bytes.

It contains four fields:

| Field | Size | Purpose |
|---|---:|---|
| Source Port | 16 bits | Identifies the sending endpoint |
| Destination Port | 16 bits | Identifies the receiving endpoint |
| Length | 16 bits | Length of the UDP header and data |
| Checksum | 16 bits | Error detection |

### UDP Header Structure

```text
  0              15 16             31
 +----------------+----------------+
 |   Source Port  | Destination Port|
 +----------------+----------------+
 |     Length     |    Checksum     |
 +----------------+----------------+
 |             Data                 |
 +----------------------------------+
```

### Header Fields Explained

**Source Port**

Identifies the sender's communication endpoint. It can be zero when no reply is expected and the application chooses not to provide a source port.

**Destination Port**

Identifies the destination application endpoint.

**Length**

Specifies the total length of the UDP header and its data.

**Checksum**

Helps detect corruption in the UDP datagram.

UDP does not use this checksum to provide retransmission or reliable delivery.

---

## 5. UDP vs TCP

| Feature | UDP | TCP |
|---|---|---|
| Communication | Connectionless | Connection-oriented |
| Handshake | No | Three-way handshake |
| Reliability | Best-effort | Reliable delivery mechanisms |
| Ordering | No built-in ordering | Ordered byte stream |
| Acknowledgments | No built-in ACKs | Uses ACKs |
| Retransmission | No built-in retransmission | Yes |
| Header Size | 8 bytes | Minimum 20 bytes |
| Data Format | Datagrams | Byte stream |
| Flow Control | No built-in TCP-style flow control | Yes |
| Common Use | DNS, DHCP, real-time traffic | SSH, HTTP over TCP, FTP |

Neither protocol is universally better. Applications choose based on their communication requirements.

---

## 6. Why Do Applications Use UDP?

Some applications prioritize low overhead, timely delivery, or control over their own transport behavior.

For example, in a live voice call:

- A delayed audio packet may no longer be useful.
- Waiting for retransmission may increase latency.
- The application may prefer to continue with newer audio data.

UDP provides a simple datagram transport. The application can decide how to handle loss, ordering, and recovery.

Other applications, such as DNS, use UDP for common queries because it can provide efficient request-response communication.

---

## 7. Common UDP Services and Ports

| Port | Service | Purpose |
|---|---|---|
| 53 | DNS | Domain name resolution |
| 67 | DHCP Server | DHCP server communication |
| 68 | DHCP Client | DHCP client communication |
| 69 | TFTP | Trivial File Transfer Protocol |
| 123 | NTP | Network time synchronization |
| 161 | SNMP | Network management queries |
| 162 | SNMP Trap | Network management notifications |
| 500 | IKE | IPsec key exchange |
| 514 | Syslog | Commonly used for UDP syslog |
| 1434 | MS SQL Browser | SQL Server discovery |

Some services use both TCP and UDP, depending on the operation.

---

## 8. UDP and DNS Example

DNS commonly uses UDP port 53 for standard queries.

Example:

```text
Client: 192.168.1.5:53000
DNS Server: 8.8.8.8:53
```

Query:

```text
192.168.1.5:53000 → 8.8.8.8:53
```

Response:

```text
8.8.8.8:53 → 192.168.1.5:53000
```

DNS can also use TCP, including for certain responses and other DNS operations.

Do not assume that DNS always uses UDP.

---

## 9. UDP Scanning with Nmap

Nmap supports UDP scanning through the `-sU` option.

UDP scanning is different from TCP scanning because UDP does not have a handshake and many UDP services do not respond to arbitrary probes.

### Basic UDP Scan

```bash
sudo nmap -sU 192.168.1.10
```

This performs a UDP scan of Nmap's default set of commonly scanned ports.

### Scan Specific UDP Ports

```bash
sudo nmap -sU -p 53,67,123,161 192.168.1.10
```

### Scan Top UDP Ports

```bash
sudo nmap -sU --top-ports 100 192.168.1.10
```

### Detect Service Versions

```bash
sudo nmap -sU -sV 192.168.1.10
```

Service detection can help identify UDP services when responses are available.

Only scan authorized systems.

---

## 10. Understanding UDP Nmap Results

UDP scanning can be challenging because many UDP services do not respond to empty or unexpected probes.

Nmap commonly reports the following states:

### Open

Nmap receives a UDP response indicating that an application is listening and responding on that port.

### Closed

Nmap receives an appropriate ICMP Port Unreachable response.

### Open|Filtered

Nmap receives no response and cannot determine whether:

- The UDP port is open but the service did not respond.
- A firewall or another filtering mechanism dropped the probe.

### Filtered

Nmap receives certain ICMP errors indicating that the probe is blocked or administratively prohibited.

### Example

```text
PORT    STATE         SERVICE
53/udp  open          domain
67/udp  open|filtered dhcps
161/udp filtered      snmp
```

The actual result depends on the target's responses and network filtering.

**Important:** No response does not automatically mean a UDP port is open or filtered. Nmap may need additional probes or service detection to gather more information.

---

## 11. Why UDP Scanning Can Be Slow

UDP services often do not respond to probes they do not recognize.

Nmap may need to wait for timeouts and retransmit probes before determining a port's state.

This can make UDP scans slower than expected.

### Practical Advice

Instead of immediately scanning every UDP port, begin with relevant ports based on the assessment scope and likely services.

For example:

```bash
sudo nmap -sU -p 53,67,69,123,161 192.168.1.10
```

Then perform additional enumeration when appropriate.

---

## 12. UDP and Wireshark

Wireshark can help analyze UDP communication.

Useful things to identify:

- Source port
- Destination port
- UDP length
- UDP checksum
- DNS queries and responses
- DHCP messages
- NTP communication

### Useful Wireshark Display Filters

```text
udp
```

Show UDP traffic.

```text
udp.port == 53
```

Show UDP traffic using port 53 as its source or destination port.

```text
udp.dstport == 53
```

Show UDP packets with destination port 53.

```text
udp.srcport == 53
```

Show UDP packets with source port 53.

```text
dns
```

Show DNS protocol traffic.

---

## 13. UDP Security Relevance

UDP is important during network reconnaissance because many network services use it.

Security professionals may investigate:

- Exposed DNS services.
- Misconfigured SNMP services.
- Unnecessary TFTP exposure.
- DHCP configuration issues.
- Exposed NTP services.
- UDP-based service discovery.

An open UDP port does not automatically indicate a vulnerability. The service configuration, exposure, authentication, and software version must also be evaluated.

---

## 14. Quick Revision

- UDP stands for User Datagram Protocol.
- UDP is connectionless.
- UDP does not use a TCP-style three-way handshake.
- UDP sends individual datagrams.
- UDP has an 8-byte header.
- Its header contains source port, destination port, length, and checksum.
- UDP does not provide built-in acknowledgments.
- UDP does not provide built-in retransmission.
- UDP does not guarantee delivery or ordering.
- Applications can implement their own reliability mechanisms.
- DNS, DHCP, NTP, and SNMP commonly use UDP.
- Nmap uses `-sU` for UDP scanning.
- UDP scans may return `open|filtered` when no response is received.

---

## 15. Practice Questions

1. What does UDP stand for?
2. What is the main difference between connection-oriented and connectionless communication?
3. Does UDP use a three-way handshake?
4. What is the size of the UDP header?
5. Name the four UDP header fields.
6. Does UDP guarantee that data reaches its destination?
7. Why might an application prefer UDP for real-time communication?
8. Which Nmap option performs UDP scanning?
9. Why can UDP scanning be slower than TCP scanning?
10. What does `open|filtered` mean in a UDP scan?
11. Which common UDP port is used by DNS?
12. Does UDP itself encrypt application data?

**Completion Goal:** Understand UDP communication, its header, common services, Nmap UDP scanning, and its security relevance.
