
# Module 08 — Transport Layer

## Learning Objectives

By the end of this module, you should be able to:

- Explain the Transport Layer and its purpose.
- Understand the differences between TCP and UDP.
- Explain the TCP Three-Way Handshake.
- Understand TCP Sequence and Acknowledgment Numbers.
- Identify important TCP flags and their functions.
- Explain TCP connection termination.
- Understand ports and their different ranges.
- Identify common network ports and services.
- Use Linux `ss` and Windows `netstat` commands.
- Understand the security importance of ports and network connections.

---

# 1. What is the Transport Layer?

The Transport Layer is Layer 4 of the OSI Model.

Its primary responsibility is communication between applications running on different devices.

For example:

- Your browser communicates with a web server.
- An SSH client communicates with an SSH server.
- An email application communicates with a mail server.

The Transport Layer uses two major protocols:

1. TCP — Transmission Control Protocol
2. UDP — User Datagram Protocol

It also uses port numbers to identify the applications or services involved in communication.

---

# 2. TCP vs UDP

TCP and UDP both operate at the Transport Layer, but they handle communication differently.

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | Best-effort delivery |
| Ordering | Maintains data order | No delivery-order guarantee |
| Acknowledgment | Yes | No built-in acknowledgment |
| Retransmission | Yes | No built-in retransmission |
| Overhead | Higher | Lower |
| Common Uses | SSH, HTTP, HTTPS, Email | DNS, VoIP, Gaming, Streaming |

### TCP — Reliable Communication

TCP establishes a connection before exchanging application data.

It uses:

- Acknowledgments (ACK)
- Sequence numbers
- Retransmissions
- Error detection
- Flow control

These mechanisms help TCP deliver data reliably and in the correct order.

**Example:**

Imagine downloading a file.

If some data is lost during transmission, TCP can retransmit the missing data.

This helps ensure that the application receives the complete file correctly.

### UDP — Connectionless Communication

UDP sends data without establishing a TCP-style connection.

It does not provide built-in:

- Delivery acknowledgments
- Retransmission
- Guaranteed ordering

**Example:**

During a live voice call, receiving audio with very low delay is often more important than retransmitting every lost packet.

UDP is commonly suitable for such real-time applications.

**Important:** UDP is not always faster than TCP. Its lower protocol overhead can make it suitable for applications where low latency is important.

---

# 3. TCP Three-Way Handshake

Before TCP data communication begins, the client and server establish a connection.

This process is called the Three-Way Handshake.

It contains three steps:

1. SYN
2. SYN-ACK
3. ACK

### Handshake Diagram

```text
       CLIENT                         SERVER
          |                              |
          | -------- SYN -------------> |
          |                              |
          | <------ SYN-ACK ----------- |
          |                              |
          | -------- ACK -------------> |
          |                              |
          |       CONNECTION            |
          |       ESTABLISHED            |
```

### Step 1 — SYN

The client sends a SYN packet to the server.

It means:

"I want to establish a TCP connection."

Example:

```text
Client ISN = 1000
```

ISN means Initial Sequence Number.

### Step 2 — SYN-ACK

The server responds with SYN-ACK.

It means:

"I received your request. I also want to establish a connection."

Example:

```text
Server ISN = 2000
Acknowledgment Number = 1001
```

Why 1001?

Because the client's SYN consumes one sequence number.

```text
1000 + 1 = 1001
```

### Step 3 — ACK

The client sends the final ACK.

Example:

```text
Acknowledgment Number = 2001
```

Why 2001?

Because the server's SYN also consumes one sequence number.

```text
2000 + 1 = 2001
```

Now the TCP connection is established.

### Complete Numerical Example

| Step | Sender | Sequence Number | Acknowledgment Number |
|---|---|---:|---:|
| SYN | Client | 1000 | - |
| SYN-ACK | Server | 2000 | 1001 |
| ACK | Client | 1001 | 2001 |

**Remember:**

- SYN consumes one sequence number.
- ACK acknowledges the next sequence number expected.
- The handshake establishes the TCP connection.

---

# 4. TCP Flags

TCP flags are control bits inside the TCP header.

They help manage connection establishment, acknowledgment, termination and data handling.

The six important flags:

| Flag | Full Name | Purpose |
|---|---|---|
| SYN | Synchronize | Initiates a TCP connection |
| ACK | Acknowledgment | Acknowledges received data or sequence numbers |
| FIN | Finish | Gracefully closes a connection |
| RST | Reset | Abruptly resets a connection |
| PSH | Push | Requests prompt delivery of received data to the application |
| URG | Urgent | Indicates that urgent data is present |

## 4.1 SYN — Synchronize

SYN is used to initiate a TCP connection.

Example:

```text
Client → Server: SYN
```

Meaning:

"I want to establish a connection."

It is the first step of the Three-Way Handshake.

## 4.2 ACK — Acknowledgment

ACK is used to acknowledge received data or sequence numbers.

Example:

```text
Client sends:  SYN (Seq=1000)

Server replies: SYN-ACK (Seq=2000, Ack=1001)
```

The server acknowledges the client's SYN.

## 4.3 FIN — Finish

FIN indicates that a device has finished sending data and wants to close its sending direction of the connection.

Example:

```text
Client → Server: FIN
```

Meaning:

"I have finished sending data."

FIN is used in graceful TCP connection termination.

## 4.4 RST — Reset

RST is used to abruptly reset a TCP connection.

Example:

```text
Client → Server: RST
```

Meaning:

"Reset this connection."

FIN and RST are different:

| FIN | RST |
|---|---|
| Graceful termination | Abrupt reset |
| Normal connection closing | Immediate connection reset |
| Allows orderly shutdown | Does not perform normal graceful shutdown |

## 4.5 PSH — Push

PSH requests that received data be delivered promptly to the application rather than unnecessarily waiting in a buffer.

Example:

A client sends application data with the PSH flag set.

The receiving TCP stack is requested to make the data available to the application promptly.

**Remember:** PSH does not mean that data bypasses TCP or that delivery is guaranteed immediately.

## 4.6 URG — Urgent

URG indicates that urgent data is present in the TCP segment.

TCP uses the Urgent Pointer field to identify the boundary of urgent data.

Example:

A TCP segment has:

```text
URG = 1
Urgent Pointer = 50
```

This indicates that the segment contains urgent data information, with the pointer identifying its boundary according to TCP's urgent-data mechanism.

URG is rarely important in ordinary modern application traffic.

### Easy Flag Revision

| Situation | TCP Flag |
|---|---|
| Start a connection | SYN |
| Acknowledge data | ACK |
| Close normally | FIN |
| Reset immediately | RST |
| Request prompt application delivery | PSH |
| Indicate urgent data | URG |

---

# 5. TCP Connection Termination

TCP normally uses a Four-Way Termination process to close a connection gracefully.

### Four-Way Termination Diagram

```text
       CLIENT                         SERVER
          |                              |
          | -------- FIN -------------> |
          |                              |
          | <-------- ACK ------------- |
          |                              |
          | <-------- FIN ------------- |
          |                              |
          | -------- ACK -------------> |
          |                              |
          |       CONNECTION            |
          |         CLOSED               |
```

### Step-by-Step Explanation

**Step 1 — Client sends FIN**

The client has finished sending data and wants to close its sending direction.

**Step 2 — Server sends ACK**

The server acknowledges the client's FIN.

**Step 3 — Server sends FIN**

When the server is also ready to close its sending direction, it sends its own FIN.

**Step 4 — Client sends ACK**

The client acknowledges the server's FIN.

The connection can now be fully closed.

### Important: FIN vs RST

- FIN = Graceful connection termination.
- RST = Abrupt connection reset.

---

# 6. Ports

An IP address identifies a device on a network.

A port number helps identify the application or service communicating on that device.

Port numbers are 16-bit values.

Their range is:

```text
0 – 65535
```

### Port Ranges

| Range | Type | Description |
|---|---|---|
| 0–1023 | Well-known | Common standard services |
| 1024–49151 | Registered | Registered application services |
| 49152–65535 | Dynamic / Private (Ephemeral) | Commonly used for temporary client-side ports |

### Example

Imagine your computer connects to an SSH server.

```text
Client IP: 192.168.1.10
Client Port: 51500

Server IP: 192.168.1.20
Server Port: 22
```

Here:

- `192.168.1.10` = Client IP
- `51500` = Temporary client-side port
- `192.168.1.20` = Server IP
- `22` = SSH server port

The client uses a temporary source port, while the SSH server listens on port 22.

**Remember:** TCP and UDP have separate port spaces. The same numerical port can be used by both protocols.

---

# 7. Common Ports and Services

These are some important ports to recognize during networking and cybersecurity work.

| Port | Protocol | Service | Purpose |
|---|---|---|---|
| 20 | TCP | FTP Data | FTP data transfer (active mode) |
| 21 | TCP | FTP | File Transfer Protocol |
| 22 | TCP | SSH | Secure remote access |
| 23 | TCP | Telnet | Unencrypted remote access |
| 25 | TCP | SMTP | Sending email |
| 53 | TCP/UDP | DNS | Domain name resolution |
| 67 | UDP | DHCP Server | Assigning IP addresses |
| 68 | UDP | DHCP Client | Receiving IP configuration |
| 80 | TCP | HTTP | Web communication |
| 110 | TCP | POP3 | Receiving email |
| 123 | UDP | NTP | Time synchronization |
| 143 | TCP | IMAP | Email access |
| 161 | UDP | SNMP | Network management |
| 389 | TCP/UDP | LDAP | Directory services |
| 443 | TCP | HTTPS | Secure web communication |
| 445 | TCP | SMB | File and printer sharing |
| 3306 | TCP | MySQL / MariaDB | Database communication |
| 3389 | TCP/UDP | RDP | Remote Desktop Protocol |
| 5432 | TCP | PostgreSQL | Database communication |

**Note:** These are standard/default ports. Services can be configured to use different ports.

---

# 8. Practical Commands — Linux

Linux provides the `ss` command to inspect sockets and network connections.

`ss` means Socket Statistics.

## 8.1 Show Listening TCP and UDP Ports

```bash
ss -tuln
```

Options:

| Option | Meaning |
|---|---|
| -t | TCP sockets |
| -u | UDP sockets |
| -l | Listening sockets |
| -n | Numeric IP addresses and port numbers |

Example output:

```text
Netid  State   Local Address:Port
tcp    LISTEN  0.0.0.0:22
tcp    LISTEN  127.0.0.1:3306
udp    UNCONN  0.0.0.0:53
```

Understanding the output:

- `0.0.0.0:22` = TCP port 22 is listening on all IPv4 interfaces.
- `127.0.0.1:3306` = Port 3306 is bound to localhost.
- `0.0.0.0:53` = UDP port 53 is bound to all IPv4 interfaces.

**Important:** A listening port is not automatically accessible from the internet. Firewall, NAT and network configuration also matter.

## 8.2 Show All TCP and UDP Sockets

```bash
ss -tuan
```

- `-t` = TCP
- `-u` = UDP
- `-a` = All sockets
- `-n` = Numeric addresses and ports

This displays listening and non-listening sockets.

## 8.3 Show Established TCP Connections

```bash
ss -tn state established
```

This displays TCP connections whose state is ESTABLISHED.

Useful when investigating which remote systems your machine is currently connected to.

## 8.4 Show Listening TCP Ports With Process Information

```bash
sudo ss -ltnp
```

Options:

| Option | Meaning |
|---|---|
| -l | Listening |
| -t | TCP |
| -n | Numeric |
| -p | Process information |

Example:

```text
State   Local Address:Port   Process
LISTEN  0.0.0.0:22           sshd, pid=850
```

This tells us:

- Service: SSH (`sshd`)
- Port: 22
- PID: 850
- State: LISTEN

`sudo` helps display process information for services owned by other users.

## 8.5 Show TCP Connections Only

```bash
ss -tan
```

Displays all TCP sockets using numeric addresses and ports.

## 8.6 Show UDP Sockets Only

```bash
ss -uan
```

Displays UDP sockets using numeric addresses and ports.

**Important:** UDP does not have TCP-style connection states such as ESTABLISHED or LISTEN. `ss` may display UDP sockets as `UNCONN`.

---

# 9. Practical Commands — Windows

Windows provides the `netstat` command to inspect network connections and listening ports.

## 9.1 Show All Connections and Listening Ports

```cmd
netstat -an
```

Options:

- `-a` = All connections and listening ports.
- `-n` = Numeric IP addresses and port numbers.

## 9.2 Show Connections With Process IDs

```cmd
netstat -ano
```

Options:

| Option | Meaning |
|---|---|
| -a | All connections and listening ports |
| -n | Numeric addresses and ports |
| -o | Owning Process ID (PID) |

Example:

```text
Proto  Local Address       Foreign Address      State         PID
TCP    192.168.1.5:22      192.168.1.10:5000    ESTABLISHED   1250
TCP    0.0.0.0:443         0.0.0.0:0            LISTENING     900
```

Understanding the output:

- `ESTABLISHED` = TCP connection is established.
- `LISTENING` = TCP service is waiting for incoming connections.
- `1250` = Process ID associated with that connection.
- `900` = Process ID associated with the listening service.

## 9.3 Identify a Process Using Its PID

Suppose `netstat -ano` shows:

```text
PID = 1250
```

Find the process name:

```cmd
tasklist /FI "PID eq 1250"
```

This helps identify which application owns the network connection.

## 9.4 Show Listening Ports Only

```cmd
netstat -an | findstr LISTENING
```

This filters the output to show TCP listening entries.

## 9.5 Show Established Connections Only

```cmd
netstat -an | findstr ESTABLISHED
```

This filters the output to show established TCP connections.

---

# 10. Understanding Connection States

When inspecting TCP connections, you may see different states.

| State | Meaning |
|---|---|
| LISTEN | Waiting for incoming connections |
| ESTABLISHED | Connection successfully established |
| SYN-SENT | SYN sent; waiting for response |
| SYN-RECEIVED | SYN received; waiting for final ACK |
| FIN-WAIT-1 | FIN sent; waiting for acknowledgment |
| FIN-WAIT-2 | FIN acknowledged; waiting for peer's FIN |
| TIME-WAIT | Waiting before final cleanup |
| CLOSE-WAIT | Remote side closed its sending direction; local application has not fully closed |
| LAST-ACK | Waiting for acknowledgment of the final FIN |

These states help understand what is happening during TCP communication and termination.

---

# 11. Cybersecurity Relevance

Understanding the Transport Layer is important for network reconnaissance and Red Team operations.

## 11.1 Port Scanning

Port scanning helps identify which ports are open, closed or filtered on a target system.

Example:

```bash
nmap -sT 192.168.1.20
```

This performs a TCP connect scan against the target.

Open ports may reveal services that require further investigation.

## 11.2 TCP SYN Scan

Nmap also supports SYN scanning:

```bash
sudo nmap -sS 192.168.1.20
```

How it works:

1. Nmap sends a SYN packet.
2. If the target responds with SYN-ACK, the port is normally identified as OPEN.
3. Nmap sends RST instead of completing the normal handshake.

Common response interpretation:

| Target Response | Typical Nmap Result |
|---|---|
| SYN-ACK | Open |
| RST | Closed |
| No response or certain ICMP errors | Filtered |

SYN scanning is also called a half-open scan because it does not normally complete the full TCP handshake.

**Important:** A SYN scan is not guaranteed to be invisible. Firewalls and monitoring systems may detect or log it.

Only scan systems for which you have authorization.

## 11.3 SYN Flood

A SYN Flood is a denial-of-service attack.

An attacker sends many SYN requests but does not complete the corresponding handshakes.

The server may accumulate many incomplete connections in its pending connection queue.

This can consume resources and affect legitimate connections.

Common defenses include:

- SYN cookies
- Rate limiting
- Firewall filtering
- DDoS protection

## 11.4 Listening Port Enumeration

During enumeration, listening ports can reveal which services are running.

For example:

```bash
sudo ss -ltnp
```

If port 22 is listening, SSH may be running.

If port 3306 is listening, MySQL or MariaDB may be running.

However, a listening port alone does not prove that the service is vulnerable or externally accessible.

## 11.5 TCP RST Injection

RST injection involves sending forged TCP reset packets to disrupt an existing TCP connection.

A successfully accepted RST can cause the connection to terminate abruptly.

This is one reason TCP flags and connection behavior are relevant to network security.

---

# 12. Quick Revision

| Concept | Remember |
|---|---|
| Transport Layer | OSI Layer 4 |
| TCP | Reliable, ordered, connection-oriented |
| UDP | Connectionless, best-effort delivery |
| Three-Way Handshake | SYN → SYN-ACK → ACK |
| Normal Termination | FIN → ACK → FIN → ACK |
| SYN | Initiate connection |
| ACK | Acknowledge |
| FIN | Graceful termination |
| RST | Abrupt reset |
| PSH | Request prompt application delivery |
| URG | Indicates urgent data |
| Well-known ports | 0–1023 |
| Registered ports | 1024–49151 |
| Ephemeral ports | 49152–65535 |
| Linux listening ports | `ss -tuln` |
| Linux established TCP | `ss -tn state established` |
| Linux process information | `sudo ss -ltnp` |
| Windows connections and PIDs | `netstat -ano` |

---

# 13. Practice Questions

Answer these questions to test your understanding.

1. What is the main difference between TCP and UDP?
2. Why does TCP use a Three-Way Handshake?
3. If the client ISN is 500, what acknowledgment number should the server send in SYN-ACK?
4. What is the difference between FIN and RST?
5. What does the PSH flag indicate?
6. What is the purpose of the URG flag?
7. What are the three TCP connection termination steps after the initial FIN?
8. What is the ephemeral port range?
9. Which Linux command displays listening TCP and UDP ports?
10. Which Linux command displays only established TCP connections?
11. What does `-p` do in `ss -ltnp`?
12. What does `-o` do in Windows `netstat -ano`?
13. What does LISTENING mean?
14. What does SYN-ACK normally indicate during an Nmap SYN scan?
15. Does a listening port automatically mean that it is accessible from the internet? Explain why.

---

# Module Completion Checklist

- [ ] Understand TCP and UDP.
- [ ] Understand the Three-Way Handshake.
- [ ] Understand sequence and acknowledgment numbers.
- [ ] Recognize all six important TCP flags.
- [ ] Understand TCP connection termination.
- [ ] Understand port ranges and common services.
- [ ] Use Linux `ss` commands.
- [ ] Use Windows `netstat` commands.
- [ ] Interpret common TCP connection states.
- [ ] Understand the security relevance of ports and TCP behavior.

**Module 08 — Transport Layer**
