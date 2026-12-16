# TCP — Transmission Control Protocol

## 1. What Is TCP?

TCP stands for Transmission Control Protocol.

It is a connection-oriented Transport Layer protocol that provides reliable and ordered communication between two endpoints.

TCP is commonly used when applications need reliable delivery of data.

Examples:

- SSH
- HTTP (traditional HTTP over TCP)
- HTTPS over TCP
- FTP
- SMTP

Think of TCP like sending a registered parcel:

- The sender sends the parcel.
- The receiver acknowledges its arrival.
- If delivery fails, the sender may send it again.
- The receiver gets the data in the correct order.

TCP provides similar mechanisms for network communication.

---

## 2. Main Characteristics of TCP

| Feature | Explanation |
|---|---|
| Connection-oriented | Establishes a connection before normal data transfer |
| Reliable | Uses acknowledgments and retransmissions |
| Ordered | Delivers data as an ordered byte stream |
| Error Detection | Uses checksums to detect corruption |
| Flow Control | Helps prevent overwhelming the receiver |
| Congestion Control | Adjusts transmission behavior according to network conditions |
| Full Duplex | Both endpoints can send and receive data |

**Important:** TCP provides a reliable byte stream, not individual application message boundaries.

---

## 3. How TCP Establishes a Connection

TCP uses a process called the Three-Way Handshake.

Before normal TCP data communication begins, both endpoints synchronize their initial sequence numbers and establish connection state.

The three steps are:

### Step 1: SYN

The client sends a SYN packet to request a TCP connection.

```text
Client → Server
SYN
```

### Step 2: SYN-ACK

The server responds with SYN-ACK.

It acknowledges the client's SYN and sends its own SYN.

```text
Client ← Server
SYN-ACK
```

### Step 3: ACK

The client sends an ACK to acknowledge the server's SYN.

```text
Client → Server
ACK
```

The connection is now established.

### Complete Three-Way Handshake

```text
Client                         Server
  |                               |
  |----------- SYN -------------->|
  |                               |
  |<--------- SYN-ACK ------------|
  |                               |
  |----------- ACK -------------->|
  |                               |
  |       Connection Established  |
```

### Example with Sequence Numbers

Suppose:

- Client initial sequence number = 1000
- Server initial sequence number = 2000

```text
Client → Server:
SYN, Seq=1000

Server → Client:
SYN-ACK, Seq=2000, Ack=1001

Client → Server:
ACK, Seq=1001, Ack=2001
```

Why does the acknowledgment increase by one?

Because SYN consumes one sequence number.

---

## 4. TCP Flags

TCP headers contain control flags that help manage connections and data communication.

The six commonly discussed flags are:

| Flag | Meaning |
|---|---|
| SYN | Synchronize sequence numbers and initiate a connection |
| ACK | Acknowledgment field is valid |
| FIN | Sender has finished sending data |
| RST | Reset or abruptly terminate a connection |
| PSH | Request prompt delivery of received data to the application |
| URG | Indicates urgent data; Urgent Pointer identifies its boundary |

### SYN

Used during connection establishment.

```text
Client → Server: SYN
```

### ACK

Used to acknowledge received data or connection setup information.

### FIN

Used during graceful connection termination.

### RST

Used to reset a connection, for example when a connection cannot be accepted.

### PSH

Requests that received data be passed promptly to the receiving application.

It does not bypass TCP or guarantee immediate delivery.

### URG

Indicates that urgent data is present. The Urgent Pointer identifies the relevant boundary.

---

## 5. TCP Connection Termination

TCP commonly uses a four-step process for graceful connection termination.

### Step 1: FIN

The client indicates that it has finished sending data.

### Step 2: ACK

The server acknowledges the FIN.

### Step 3: FIN

The server sends its own FIN when it is ready to close its sending direction.

### Step 4: ACK

The client acknowledges the server's FIN.

### Four-Way Termination

```text
Client                         Server
  |                               |
  |------------- FIN ------------>|
  |                               |
  |<------------ ACK -------------|
  |                               |
  |<------------ FIN -------------|
  |                               |
  |------------- ACK ------------>|
  |                               |
  |       Connection Closed       |
```

A TCP connection is full duplex, so each direction can be closed independently.

RST can terminate a connection abruptly rather than through graceful FIN-based termination.

---

## 6. TCP Reliability

TCP uses several mechanisms to provide reliable communication.

### A. Sequence Numbers

TCP assigns sequence numbers to bytes in the data stream.

They help the receiver identify the order of data.

### B. Acknowledgments

The receiver sends acknowledgments to indicate which data has been received.

### C. Retransmissions

If data is considered lost, TCP can retransmit it.

Retransmissions may be triggered by timeouts or other loss-detection mechanisms.

### D. Ordered Delivery

TCP ensures that data is delivered to the application in the correct order.

If segments arrive out of order, TCP handles their ordering before delivering the byte stream.

---

## 7. Flow Control

Flow control prevents a sender from overwhelming the receiving system.

TCP uses a receive window to communicate how much additional data the receiver can accept.

For example:

```text
Receiver advertises:
Receive Window = 8000 bytes
```

The sender uses this information to control how much unacknowledged data it sends.

TCP uses a sliding-window mechanism to manage data transmission.

**Remember:** Flow control protects the receiver. It is different from congestion control, which deals with conditions in the network.

---

## 8. Congestion Control

Congestion control helps TCP avoid overwhelming the network.

When network congestion is detected, TCP can adjust its sending rate.

Important concepts include:

- Congestion Window (cwnd)
- Slow Start
- Congestion Avoidance
- Fast Retransmit
- Fast Recovery

For eJPT fundamentals, understand that TCP adjusts transmission behavior when network congestion occurs. Detailed congestion-control algorithms can be studied later.

---

## 9. TCP Connection States

TCP connections pass through different states during their lifecycle.

| State | Meaning |
|---|---|
| LISTEN | Waiting for incoming connections |
| SYN-SENT | SYN has been sent |
| SYN-RECEIVED | SYN received and SYN-ACK sent |
| ESTABLISHED | Connection established |
| FIN-WAIT-1 | FIN sent; waiting for acknowledgment or peer FIN |
| FIN-WAIT-2 | FIN acknowledged; waiting for peer FIN |
| CLOSE-WAIT | Remote endpoint has closed its sending direction |
| LAST-ACK | Waiting for acknowledgment of local FIN |
| TIME-WAIT | Waiting before fully closing to handle delayed segments |
| CLOSED | No active connection |

Not every connection visits every state in the same order.

### Useful Linux Commands

```bash
ss -tn
```

Display TCP sockets.

```bash
ss -tn state established
```

Display established TCP connections.

```bash
ss -ltn
```

Display listening TCP sockets.

---

## 10. SYN Flood Attack

A SYN flood is a denial-of-service technique that abuses TCP connection establishment.

An attacker sends a large number of SYN requests but does not complete the corresponding handshakes.

The server may retain many half-open connection states, consuming resources.

### Simplified Illustration

```text
Attacker                  Server
   |                         |
   |--------- SYN ---------->|
   |<------- SYN-ACK --------|
   |                         |
   |   No final ACK           |
   |                         |
   |   Half-open state        |
```

Repeated requests can exhaust resources.

### Defensive Techniques

- SYN cookies
- Connection rate limiting
- Firewall filtering
- DDoS protection
- Network monitoring

An incomplete handshake is not automatically malicious. It can also occur because of packet loss or network problems.

---

## 11. TCP and Nmap

Nmap uses TCP behavior to identify port states.

### SYN Scan — `-sS`

```bash
sudo nmap -sS -p 22,80,443 192.168.1.10
```

A SYN scan sends TCP SYN probes.

Typical interpretations:

| Response | Possible State |
|---|---|
| SYN-ACK | Open |
| RST | Closed |
| No response or certain ICMP errors | Filtered |

In a typical SYN scan, Nmap does not complete the full TCP handshake when it identifies an open port.

### TCP Connect Scan — `-sT`

```bash
nmap -sT -p 22,80,443 192.168.1.10
```

A TCP connect scan uses the operating system's `connect()` call to establish a full TCP connection when possible.

It is useful when raw-packet privileges are unavailable.

Neither scan type is guaranteed to be invisible to monitoring systems.

Only scan authorized systems.

---

## 12. Inspecting TCP Traffic

Wireshark can help analyze TCP communication.

Useful things to identify:

- SYN
- SYN-ACK
- ACK
- FIN
- RST
- Sequence numbers
- Acknowledgment numbers
- Retransmissions
- TCP connection states

### Useful Wireshark Display Filters

```text
tcp
```

Show TCP traffic.

```text
tcp.flags.syn == 1
```

Show packets with SYN set.

```text
tcp.flags.reset == 1
```

Show TCP RST packets.

```text
tcp.flags.fin == 1
```

Show TCP FIN packets.

```text
tcp.stream eq 0
```

Show packets belonging to a particular TCP stream.

---

## 13. TCP Security Relevance

Understanding TCP helps during:

- Port scanning
- Service enumeration
- Firewall analysis
- Packet analysis
- Network troubleshooting
- Investigation of suspicious connections

Common security considerations:

- Unnecessary exposed TCP services.
- Insecure protocols.
- Weak authentication.
- Unpatched service versions.
- Unexpected listening ports.
- SYN flood attacks.

TCP itself does not encrypt application data. Encryption must be provided by an application-layer protocol or another security mechanism, such as TLS.

---

## 14. Quick Revision

- TCP stands for Transmission Control Protocol.
- TCP is connection-oriented.
- TCP provides reliable, ordered byte-stream communication.
- TCP uses a three-way handshake.
- The handshake uses SYN, SYN-ACK, and ACK.
- TCP uses sequence numbers and acknowledgments.
- TCP can retransmit data.
- Flow control helps protect the receiver.
- Congestion control helps manage network congestion.
- FIN is used for graceful termination.
- RST resets a connection.
- SYN flood attacks target TCP connection establishment.
- Nmap SYN scan uses TCP SYN probes.

---

## 15. Practice Questions

1. What does TCP stand for?
2. Why is TCP called connection-oriented?
3. What are the three steps of the TCP handshake?
4. Why does SYN consume one sequence number?
5. What is the purpose of the ACK flag?
6. What is the difference between FIN and RST?
7. What is the purpose of TCP sequence numbers?
8. What is flow control?
9. How is congestion control different from flow control?
10. What is a SYN flood?
11. What does Nmap usually infer from a SYN-ACK response during a SYN scan?
12. Does TCP encrypt application data by itself?

**Completion Goal:** Understand TCP connection establishment, flags, termination, reliability, connection states, and basic TCP behavior during Nmap scanning.
