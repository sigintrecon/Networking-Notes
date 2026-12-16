# Firewalls — Understanding Network Traffic Filtering

## 1. What Is a Firewall?

A firewall is a security mechanism that monitors and controls incoming and outgoing network traffic according to predefined security rules.

Its main purpose is to prevent unauthorized network communication while allowing legitimate traffic.

Think of a firewall like a security guard at a building entrance:

- Authorized visitors are allowed.
- Unauthorized visitors are denied.
- Certain activities may be restricted.
- Rules determine who can enter or leave.

A firewall applies similar decisions to network packets and connections.

---

## 2. Why Do We Need Firewalls?

Imagine a server running several services:

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |

Suppose the server needs to provide a website to the public, but its database should only be accessible internally.

A firewall can enforce rules such as:

- Allow public HTTP traffic on port 80.
- Allow public HTTPS traffic on port 443.
- Restrict SSH to authorized management IP addresses.
- Deny public access to MySQL on port 3306.

This reduces unnecessary exposure and helps protect services.

---

## 3. Inbound vs Outbound Traffic

Firewall rules can control traffic entering or leaving a device or network.

### Inbound Traffic

Traffic coming from another system toward the device or network being protected.

Example:

```text
Internet → Web Server:80
```

A remote user sends an HTTP request to a web server.

From the web server's perspective, this is inbound traffic.

### Outbound Traffic

Traffic leaving the protected device or network toward another system.

Example:

```text
Your PC:53000 → Google:443
```

Your computer sends an HTTPS request to Google.

From your computer's perspective, this is outbound traffic.

### One Communication Can Have Both Directions

```text
Your Computer                 Google
     |                          |
     |------ HTTPS Request ---->|
     |                          |
     |<----- HTTPS Response ----|
     |                          |
```

The request is outbound from your computer.

The response is inbound to your computer.

**Important:** Inbound and outbound are relative to the device or network whose perspective you are considering.

---

## 4. Firewall Actions: Allow, Deny, Drop, and Reject

Firewall rules define what happens when traffic matches a rule.

### ALLOW

Permits matching traffic.

Example:

```text
Allow TCP destination port 443
```

HTTPS traffic matching the rule is permitted.

### DENY

Blocks matching traffic.

The exact behavior depends on the firewall implementation and rule configuration.

### DROP

Silently discards matching packets.

The sender does not receive a direct rejection response from the firewall.

Example:

```text
Client → Firewall → Packet silently discarded
```

This can cause a scanner to receive no response.

### REJECT

Blocks matching traffic and sends a rejection response when supported.

Example:

```text
Client → Firewall → Rejection response
```

The sender receives an indication that the traffic was rejected.

**Remember:**

- ALLOW = Permit traffic.
- DENY = Block traffic.
- DROP = Silently discard traffic.
- REJECT = Block traffic and respond with a rejection indication.

---

## 5. What Information Can Firewall Rules Check?

A firewall may evaluate several packet or connection attributes.

| Attribute | Meaning |
|---|---|
| Source IP | Where traffic comes from |
| Destination IP | Where traffic is going |
| Source Port | Sending communication endpoint |
| Destination Port | Receiving communication endpoint |
| Protocol | TCP, UDP, ICMP, etc. |
| Direction | Inbound or outbound |
| Interface | Network interface receiving or sending traffic |
| Connection State | Whether traffic belongs to a tracked connection |

The exact capabilities depend on the firewall technology.

---

## 6. Types of Firewalls

### A. Host-Based Firewall

A host-based firewall runs on an individual device.

It protects that specific computer or server.

Examples:

- Windows Defender Firewall
- Linux UFW
- Linux nftables or iptables rules

Example:

```text
                 Internet
                    |
                    |
              Windows PC
             [Firewall]
                    |
                 Applications
```

A host-based firewall can control traffic entering or leaving its host.

### B. Network-Based Firewall

A network-based firewall protects a network or controls traffic between network segments.

It is commonly deployed at network boundaries or between internal network zones.

Example:

```text
                Internet
                    |
                    |
             Network Firewall
                    |
              Internal Network
                /    |    \
              PC1   PC2   Server
```

A network-based firewall can enforce security policies for multiple devices.

**Important:** Host-based and network-based describe deployment and protection scope. They do not, by themselves, tell you whether a firewall is stateful or stateless.

---

## 7. Stateless Firewall

A stateless firewall evaluates packets independently according to configured rules.

It does not need to maintain a connection-tracking table for each communication.

For example, a rule may allow:

```text
Protocol: TCP
Destination Port: 443
Action: ALLOW
```

Each matching packet is evaluated against the configured rules.

A stateless firewall can use source addresses, destination addresses, ports, protocols, and other packet attributes.

### Simple Example

```text
Packet 1 → Firewall → Check rules
Packet 2 → Firewall → Check rules
Packet 3 → Firewall → Check rules
```

Each packet is evaluated independently.

### Advantages

- Simple rule-based filtering.
- Often lightweight.
- Useful for basic packet filtering and network ACLs.

### Limitations

- Does not inherently understand whether a packet belongs to an established connection.
- More detailed rules may be needed to control return traffic.
- Packet-by-packet decisions lack connection context.

---

## 8. Stateful Firewall

A stateful firewall tracks connections and their states.

It maintains connection information, often in a connection-tracking table.

For example, when your computer initiates an HTTPS connection to Google, a stateful firewall can track that connection.

### Example

Your computer:

```text
192.168.1.5:53000 → Google:443
```

Google's response:

```text
Google:443 → 192.168.1.5:53000
```

The firewall recognizes that the incoming response belongs to an existing connection.

It can permit the response according to its stateful rules.

### Connection Tracking

A stateful firewall may track information such as:

- Source IP and port
- Destination IP and port
- Transport protocol
- Connection state
- Timeouts and other tracking details

### Common Connection States

Terminology varies between firewall implementations, but common concepts include:

| State | General Meaning |
|---|---|
| NEW | A new connection is being initiated |
| ESTABLISHED | Traffic belongs to an established connection |
| RELATED | Traffic is associated with an existing connection |
| INVALID | Traffic does not match a valid tracked connection |

### Important

A stateful firewall does not automatically allow every incoming connection.

It can allow returning traffic belonging to an existing permitted connection while blocking unsolicited new inbound connections according to its rules.

---

## 9. Stateful vs Stateless Firewall

| Feature | Stateless | Stateful |
|---|---|---|
| Packet evaluation | Independently | With connection context |
| Connection tracking | Not inherently required | Yes |
| Connection table | Not required for basic filtering | Commonly maintained |
| Return traffic | Requires suitable rules | Can recognize tracked return traffic |
| Complexity | Generally simpler | Generally more complex |

### Easy Way to Remember

**Stateless:**

"Does this packet match my rules?"

**Stateful:**

"Does this packet match my rules, and what do I know about its connection?"

---

## 10. How Firewalls Affect Nmap Scans

Nmap uses responses to determine the state of scanned ports.

A firewall can affect whether Nmap receives those responses.

### Scenario 1: Port Allowed

Suppose:

- SSH is listening on TCP port 22.
- Firewall allows incoming TCP port 22.
- The service accepts the connection.

Nmap may report:

```text
PORT   STATE SERVICE
22/tcp open  ssh
```

### Scenario 2: Port Closed

Suppose:

- The host is reachable.
- No service is listening on TCP port 22.
- The host responds with TCP RST.

Nmap may report:

```text
PORT   STATE SERVICE
22/tcp closed ssh
```

### Scenario 3: Firewall Silently Drops Traffic

Suppose:

- SSH is listening on port 22.
- Firewall silently drops incoming probes.
- Nmap receives no response.

Nmap may report:

```text
PORT   STATE
22/tcp filtered
```

### Scenario 4: Firewall Rejects Traffic

Suppose a firewall rejects incoming traffic and returns an appropriate rejection response.

Nmap may identify the port as filtered.

The exact result depends on the response and scan type.

### Comparison

| Situation | Possible Nmap State |
|---|---|
| Service accepts connections | Open |
| Host responds that port is not accepting connections | Closed |
| Filtering prevents state determination | Filtered |

**Important:** A filtered result does not prove that the port is open or closed.

---

## 11. Why UDP Scanning Can Be Difficult

UDP does not establish connections using a TCP-style handshake.

Many UDP services do not respond to arbitrary probes.

For example:

- Nmap sends a UDP probe.
- The destination sends no response.
- Nmap cannot determine whether the service is running or the packet was filtered.

Nmap may report:

```text
PORT    STATE         SERVICE
53/udp  open|filtered domain
```

This means Nmap cannot distinguish between an open UDP port and a filtered port.

A response from the UDP service may allow Nmap to identify the port as open.

An appropriate ICMP port-unreachable response may indicate that it is closed.

---

## 12. Basic Firewall Inspection

### Linux: Check UFW Status

```bash
sudo ufw status
```

This displays the current UFW firewall status and configured rules.

### Linux: Display nftables Rules

```bash
sudo nft list ruleset
```

This displays the configured nftables ruleset.

### Linux: Display iptables Rules

```bash
sudo iptables -L -n -v
```

This displays iptables rules, packet counts, and numerical addresses.

Note that modern Linux systems may use nftables or other firewall management tools. UFW may also manage rules through an underlying firewall framework.

### Windows

Windows Defender Firewall can be inspected through:

```text
Windows Security
    → Firewall & network protection
```

Advanced rules can be inspected using:

```text
Windows Defender Firewall with Advanced Security
```

---

## 13. Default Policies and Rule Order

A firewall can have a default policy that applies when traffic does not match a more specific rule.

Two common approaches are:

### Default Allow

Traffic is allowed unless a rule explicitly blocks it.

### Default Deny

Traffic is blocked unless a rule explicitly allows it.

A default-deny approach is commonly preferred for restrictive security configurations because only explicitly permitted traffic is allowed.

Firewall implementations differ in rule ordering and evaluation behavior.

Some process rules in order, while others use different matching and priority mechanisms.

Never assume every firewall evaluates rules identically.

---

## 14. Firewall and Red Team / Penetration Testing Relevance

Understanding firewalls is important during network reconnaissance and penetration testing.

An authorized tester may need to identify:

- Which services are exposed.
- Which ports are filtered.
- Whether a service is accessible from a particular network.
- Whether inbound and outbound traffic restrictions exist.
- Whether network segmentation limits access between systems.
- Whether firewall rules expose unnecessary services.

### Example

An organization may have:

```text
Publicly Accessible:
80/tcp
443/tcp

Restricted:
22/tcp

Internal Only:
3306/tcp
```

A tester should distinguish between:

- A service running locally.
- A service reachable from the testing machine.
- A service blocked by a firewall.
- A service available only from an authorized internal network.

A port being filtered does not prove that the underlying service is absent.

Testing must remain within explicitly authorized scope.

---

## 15. Common Mistakes

1. Assuming every firewall is stateful.
2. Assuming stateful firewalls allow all incoming traffic.
3. Confusing inbound and outbound directions.
4. Assuming DROP and REJECT behave identically.
5. Assuming a listening port must be remotely accessible.
6. Assuming a filtered port is definitely open.
7. Assuming a firewall is the only possible cause of filtering.
8. Assuming an allowed firewall rule guarantees that a service is running.
9. Confusing host-based and network-based deployment with stateful and stateless operation.
10. Assuming every firewall uses the same rule ordering and default policies.

---

## 16. Quick Revision

- A firewall controls network traffic using security rules.
- Inbound traffic enters the protected device or network.
- Outbound traffic leaves the protected device or network.
- ALLOW permits matching traffic.
- DROP silently discards matching packets.
- REJECT blocks traffic and sends a rejection response when supported.
- Host-based firewalls protect individual devices.
- Network-based firewalls protect or control traffic across networks.
- Stateless firewalls evaluate packets independently.
- Stateful firewalls track connections and their states.
- A stateful firewall can recognize returning traffic from an existing connection.
- Nmap may report filtered when filtering prevents it from determining the port state.
- UDP scans can produce open|filtered results because UDP services may not respond to probes.

---

## 17. Practice Questions

Try answering without looking at the notes.

1. What is the main purpose of a firewall?
2. What is the difference between inbound and outbound traffic?
3. What is the difference between DROP and REJECT?
4. What is a host-based firewall?
5. What is a network-based firewall?
6. How does a stateless firewall evaluate packets?
7. How does a stateful firewall track connections?
8. Does a stateful firewall automatically allow every incoming connection?
9. Why might Nmap report a port as filtered?
10. Why can UDP scanning produce an open|filtered result?
11. Can a service be listening locally while remote Nmap reports filtered?
12. Does allowing TCP port 80 guarantee that an HTTP service is running?

**Completion Goal:** Understand firewall rules, traffic direction, firewall types, state tracking, and the effect of filtering on Nmap results.
