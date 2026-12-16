# Ports — Understanding Network Communication

## 1. What Is a Port?

A port is a logical communication endpoint used by TCP and UDP.

An IP address identifies a device on a network, while a port number helps identify the particular application or service that should receive network traffic on that device.

Think of it like this:

- IP address = Building address
- Port number = Apartment number
- Service = Person or department inside that apartment

For example:

```text
192.168.1.10:80
```

- `192.168.1.10` identifies the device.
- `80` identifies the destination port.
- An HTTP service may be listening on that port.

**Important:** A port number does not guarantee which application is running. Port 80 is commonly used by HTTP, but another application can use it too.

---

## 2. Why Do We Need Ports?

Imagine your computer is using multiple network services simultaneously:

- Browsing a website
- Connecting to an SSH server
- Sending an email
- Making a DNS query

All these communications can happen at the same time.

Ports help the operating system deliver incoming data to the correct application or communication endpoint.

Without ports, the operating system would have difficulty distinguishing which application should receive particular network data.

---

## 3. Port Numbers and Their Ranges

TCP and UDP port numbers range from `0` to `65535`.

The port number is 16 bits long.

IANA divides port numbers into three ranges:

| Range | Name | Purpose |
|---|---|---|
| 0–1023 | System / Well-Known Ports | Commonly used by standard services |
| 1024–49151 | User / Registered Ports | Registered for particular applications and services |
| 49152–65535 | Dynamic / Private Ports | Commonly available for temporary client-side use |

### Important: Ephemeral Ports

An ephemeral port is a temporary port commonly assigned by the operating system to a client application when it initiates a connection.

Example:

```text
192.168.1.5:53000 → 142.250.190.14:443
```

Here:

- `192.168.1.5` = Client IP
- `53000` = Temporary client-side source port
- `142.250.190.14` = Remote server IP
- `443` = Destination port for HTTPS

The client operating system selects an available temporary port.

The ephemeral port range can vary depending on the operating system and its configuration. It is not always the same as the entire IANA dynamic/private range.

---

## 4. Source Port vs Destination Port

Every TCP or UDP packet contains source and destination port information.

### Source Port

Identifies the port associated with the sending application's communication endpoint.

For a typical client connection, this is an ephemeral port.

### Destination Port

Identifies the port on the receiving device to which the traffic is being sent.

For a typical client connection, this is the server's service port.

### Example

```text
Client                         Server
192.168.1.5                    142.250.190.14
Port: 53000                    Port: 443

       HTTPS Request
53000 -----------------------> 443

       HTTPS Response
53000 <----------------------- 443
```

In packet notation:

```text
192.168.1.5:53000 → 142.250.190.14:443
```

The response reverses the direction:

```text
142.250.190.14:443 → 192.168.1.5:53000
```

The server uses port 443, while the client's communication endpoint uses port 53000.

---

## 5. TCP Ports vs UDP Ports

TCP and UDP both use port numbers, but they are separate transport protocols.

For example:

- TCP port 53
- UDP port 53

These are distinct transport endpoints.

A service can use both TCP and UDP on the same numerical port.

### TCP

TCP provides reliable, ordered, connection-oriented communication.

Examples:

- HTTP over TCP
- HTTPS over TCP
- SSH over TCP
- FTP over TCP

### UDP

UDP provides connectionless, best-effort communication without built-in delivery guarantees or ordering.

Examples:

- DNS commonly uses UDP
- DHCP uses UDP
- Many real-time applications use UDP

**Remember:** TCP port 53 and UDP port 53 are not the same socket.

---

## 6. Common Network Ports

| Port | Protocol | Common Service |
|---|---|---|
| 20/21 | TCP | FTP data/control |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161/162 | UDP | SNMP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3389 | TCP/UDP | RDP |

These are common defaults, not proof that a particular service is running on a port.

---

## 7. Listening Ports vs Open Ports

These terms are related, but they describe different perspectives.

### Listening Port

A service is listening when it has opened a local socket and is waiting for incoming connections.

Example:

```bash
nc -lvnp 4444
```

This starts Netcat in listening mode on port 4444.

Another example:

```bash
ss -ltn
```

This displays listening TCP sockets on Linux.

### Open Port

In Nmap's scanning terminology, a port is `open` when Nmap determines that an application is accepting connections or packets on that port.

Example:

```bash
nmap -p 80 192.168.1.10
```

Possible result:

```text
PORT   STATE SERVICE
80/tcp open  http
```

### Important Difference

A service can be listening locally while a firewall prevents remote systems from reaching it.

For example:

```text
Server:
SSH listening on TCP 22

Firewall:
Blocks incoming TCP 22

Remote Nmap:
22/tcp filtered
```

Therefore:

- Listening describes the local socket.
- Open describes the result from a scanner's perspective.

---

## 8. Nmap Port States

Nmap commonly reports these port states:

| State | Meaning |
|---|---|
| Open | A service is accepting connections or packets |
| Closed | The port is reachable, but no application is accepting connections |
| Filtered | Filtering prevents Nmap from determining whether the port is open or closed |
| Unfiltered | The port is accessible, but Nmap cannot determine whether it is open or closed |
| Open\|Filtered | Nmap cannot determine whether the port is open or filtered |
| Closed\|Filtered | Nmap cannot determine whether the port is closed or filtered |

### Open

A service is reachable and accepting connections.

### Closed

The host responds, but no application is accepting connections on that port.

For TCP scans, a closed port commonly responds with TCP RST.

### Filtered

A firewall, ACL, or another filtering mechanism may be preventing probes from reaching the service or responses from returning.

### Open|Filtered

This state commonly appears in UDP scanning.

UDP services do not always respond to probes. When Nmap receives no response, it may be unable to distinguish an open UDP port from a filtered one.

**Remember:** Filtered does not mean definitely open or definitely closed.

---

## 9. Checking Ports on Linux

### Display Listening TCP and UDP Ports

```bash
ss -tuln
```

Options:

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Show numerical addresses and ports |

### Display Listening TCP Ports with Process Information

```bash
sudo ss -ltnp
```

The `-p` option displays process information when available.

### Display All TCP and UDP Sockets

```bash
ss -tuan
```

The `-a` option displays all sockets rather than only listening sockets.

### Display Established TCP Connections

```bash
ss -tn state established
```

This helps identify currently established TCP connections.

---

## 10. Checking Ports on Windows

### Display Network Connections and Listening Ports

```powershell
netstat -an
```

### Display Connections with Process IDs

```powershell
netstat -ano
```

### Identify a Process by PID

```powershell
tasklist /FI "PID eq 1234"
```

Replace `1234` with the PID shown by `netstat`.

Common states include:

- LISTENING
- ESTABLISHED
- TIME_WAIT
- CLOSE_WAIT

A local `LISTENING` state does not prove that the service is reachable from the internet.

---

## 11. Port Enumeration with Nmap

Nmap helps discover which ports are open, closed, or filtered on a target system.

Only scan systems you own or have explicit permission to assess.

### Scan Common Ports

```bash
nmap 192.168.1.10
```

### Scan Specific Ports

```bash
nmap -p 22,80,443 192.168.1.10
```

### Scan All TCP Ports

```bash
nmap -p- 192.168.1.10
```

### Detect Service Versions

```bash
nmap -sV 192.168.1.10
```

### Scan TCP Ports with SYN Scan

```bash
sudo nmap -sS -p 22,80,443 192.168.1.10
```

A SYN scan uses TCP SYN probes and interprets responses to determine port states.

---

## 12. Why Ports Matter in Cybersecurity

Port enumeration is an important part of network reconnaissance.

An attacker or authorized penetration tester may use port information to identify:

- Exposed network services
- Remote administration services
- File-sharing services
- Web servers
- Database services
- Potentially unnecessary exposed services

For example:

| Port | Possible Security Concern |
|---|---|
| 22 | Exposed SSH service |
| 23 | Insecure Telnet communication |
| 80 | Web application exposure |
| 445 | SMB exposure |
| 3306 | Exposed MySQL service |
| 3389 | Exposed RDP service |

An open port is not automatically a vulnerability. The service, configuration, authentication, software version, and exposure all matter.

---

## 13. Common Mistakes

1. Assuming every port has a service running.
2. Assuming port 443 always means HTTPS.
3. Confusing a listening port with a remotely reachable port.
4. Assuming filtered means closed.
5. Treating TCP port 53 and UDP port 53 as identical.
6. Assuming every ephemeral port comes from 49152–65535.
7. Assuming an open port automatically indicates a vulnerability.

---

## 14. Quick Revision

- A port is a logical communication endpoint.
- Port numbers range from 0 to 65535.
- Source port identifies the sending endpoint.
- Destination port identifies the receiving endpoint.
- Ephemeral ports are commonly used temporarily by clients.
- TCP and UDP have separate port spaces.
- Listening describes a local service waiting for traffic.
- Open is an Nmap port state.
- Filtered means Nmap cannot determine the port's state because of filtering.
- Nmap is commonly used for port discovery and service enumeration.

---

## 15. Practice Questions

Try answering without looking at the notes.

1. What is the difference between an IP address and a port number?
2. What is an ephemeral port?
3. In `192.168.1.5:53000 → 10.0.0.20:80`, which is the source port?
4. Why can a service be listening locally while Nmap reports the port as filtered?
5. What is the difference between TCP port 53 and UDP port 53?
6. What does Nmap's `closed` state mean?
7. Why can UDP scans return `open|filtered`?
8. Which Linux command displays listening TCP and UDP sockets?
9. Does an open port automatically mean a vulnerability exists?
10. What is the difference between a listening port and an open port?

**Completion Goal:** Understand port addressing, client/server communication, local socket inspection, Nmap port states, and the security relevance of exposed services.
