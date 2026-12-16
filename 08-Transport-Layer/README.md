# Module 08 — Transport Layer

## 1. Introduction

The Transport Layer is the fourth layer of the OSI Model and is responsible for communication between applications running on different devices.

It receives data from the Application Layer, divides it into smaller units when required, and delivers it to the Network Layer.

Its main responsibilities include:

- Application-to-application communication.
- Segmentation and reassembly.
- Port addressing.
- Transport-level error detection.
- Flow control and reliable delivery (TCP).
- Connection management (TCP).

The Transport Layer primarily uses two protocols:

1. TCP (Transmission Control Protocol)
2. UDP (User Datagram Protocol)

---

## 2. Where Does the Transport Layer Fit?

The Transport Layer sits between the Application Layer and the Network Layer.

```text
+---------------------------+
|      Application Layer    |
|       HTTP, DNS, SSH      |
+---------------------------+
             |
             v
+---------------------------+
|      Transport Layer      |
|          TCP / UDP        |
+---------------------------+
             |
             v
+---------------------------+
|       Network Layer       |
|           IPv4            |
+---------------------------+
             |
             v
+---------------------------+
|       Data Link Layer     |
|        Ethernet           |
+---------------------------+
```

### Example

When you open an HTTPS website:

1. The Application Layer generates HTTPS application data.
2. The Transport Layer uses TCP to transport the data.
3. TCP adds its header, including source and destination ports.
4. The Network Layer adds an IP header.
5. Lower layers prepare the data for transmission over the network.

At the receiving device, the process is reversed.

---

## 3. Main Responsibilities

### A. Application-to-Application Communication

IP addresses identify devices, but the Transport Layer uses port numbers to identify communication endpoints associated with applications.

For example:

```text
192.168.1.5:53000 → 142.250.190.14:443
```

- `192.168.1.5` = Client IP address.
- `53000` = Client-side source port.
- `142.250.190.14` = Server IP address.
- `443` = Destination port commonly used by HTTPS.

More details: [Ports](Ports/README.md)

### B. Segmentation and Reassembly

Large application data may be divided into smaller transport-level units for transmission.

At the receiving end, the data is processed and delivered to the appropriate application.

TCP provides an ordered byte stream and handles sequencing and reassembly of received data.

UDP preserves individual message boundaries (datagrams) rather than providing a TCP-style byte stream.

### C. Error Detection

TCP and UDP both include checksums to detect corruption in their transport data.

TCP additionally provides mechanisms such as acknowledgments and retransmissions to support reliable delivery.

UDP does not provide built-in retransmission or delivery guarantees.

### D. Connection Management

TCP establishes and manages connections between endpoints.

UDP does not establish a connection before sending datagrams.

---

## 4. TCP vs UDP

The two main Transport Layer protocols are designed for different communication requirements.

| Feature | TCP | UDP |
|---|---|---|
| Communication | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | Best-effort |
| Ordering | Maintains ordered byte stream | No built-in ordering |
| Acknowledgments | Yes | No built-in acknowledgments |
| Retransmission | Yes | No built-in retransmission |
| Flow Control | Yes | No built-in flow control |
| Connection Setup | Three-way handshake | No handshake |
| Data Format | Byte stream | Datagrams |
| Header Size | Minimum 20 bytes | 8 bytes |

Neither protocol is universally better. The correct choice depends on application requirements.

Detailed explanations:

- [TCP — Transmission Control Protocol](TCP/README.md)
- [UDP — User Datagram Protocol](UDP/README.md)

---

## 5. Transport Layer and Ports

Ports allow multiple applications and services to communicate over the network simultaneously.

For example:

| Port | Common Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 445 | SMB |
| 3389 | RDP |

TCP and UDP have separate port spaces. The same numerical port can be used independently by both protocols.

For detailed explanations of port numbers, source and destination ports, ephemeral ports, listening ports, and Nmap port states:

[Read Ports Documentation](Ports/README.md)

---

## 6. Transport Layer and Firewalls

Firewalls can filter network traffic using information such as:

- Source and destination IP addresses.
- Source and destination ports.
- Transport protocols.
- Traffic direction.
- Connection state.

Understanding TCP, UDP, and ports helps explain how firewall rules control network communication.

For detailed explanations:

[Read Firewalls Documentation](Firewalls/README.md)

---

## 7. Transport Layer in Cybersecurity

The Transport Layer is important in network reconnaissance and penetration testing.

Understanding it helps security professionals:

- Identify exposed TCP and UDP services.
- Understand TCP connection behavior.
- Interpret packet captures in Wireshark.
- Perform port scanning with Nmap.
- Understand firewall filtering.
- Identify unexpected or unnecessary network services.
- Investigate suspicious network connections.

Common tools:

| Tool | Purpose |
|---|---|
| Nmap | Port scanning and service discovery |
| Wireshark | Network packet analysis |
| Netcat | TCP/UDP connections and listeners |
| ss | Inspect Linux sockets |
| netstat | Inspect network connections |

Only perform scanning and testing on systems you own or have explicit authorization to assess.

---

## 8. Learning Resources

| Topic | Documentation |
|---|---|
| TCP | [TCP README](TCP/README.md) |
| UDP | [UDP README](UDP/README.md) |
| Ports | [Ports README](Ports/README.md) |
| Firewalls | [Firewalls README](Firewalls/README.md) |

---

## 9. Quick Revision

- Transport Layer is Layer 4 of the OSI Model.
- It provides communication between application endpoints.
- TCP and UDP are its two primary protocols.
- TCP provides reliable, ordered byte-stream communication.
- UDP provides connectionless, best-effort datagram communication.
- Port numbers identify transport communication endpoints.
- Firewalls can filter traffic using ports, protocols, addresses, and connection state.
- Nmap and Wireshark are important tools for understanding Transport Layer behavior.

---

## 10. Module Completion Checklist

- [x] OSI Transport Layer fundamentals
- [x] TCP fundamentals
- [x] UDP fundamentals
- [x] TCP vs UDP comparison
- [x] Source and destination ports
- [x] Ephemeral ports
- [x] Listening vs open ports
- [x] Firewall fundamentals
- [x] Stateful vs stateless firewalls
- [x] Nmap port states and firewall behavior

**Module 08 Status: Completed**

Next Module: **Module 09 — Network Services**
