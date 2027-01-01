# Telnet

## Overview

Telnet is an application-layer protocol used to access a remote machine through a text-based terminal session.

- **Default port:** TCP 23
- **Transport:** TCP
- **Purpose:** Remote terminal access and command-line interaction
- **Security:** Traditional Telnet does not encrypt the session.

Telnet is largely superseded by SSH for remote administration because Telnet sends session data, including credentials, without built-in encryption.

## How Telnet Works

1. The client establishes a TCP connection to the server, traditionally on port 23.
2. The client and server negotiate terminal options using Telnet control commands.
3. The user interacts with the remote terminal.
4. Input and output travel over the Telnet connection.

## Security Weaknesses

Traditional Telnet traffic is sent in plaintext. An attacker who can capture the relevant network traffic may be able to read:

- Usernames and passwords.
- Commands entered by the user.
- Server responses and other session data.

The risk depends on the attacker's ability to observe the traffic. An open Telnet port alone does not mean credentials are publicly visible.

### Common Security Findings

| Finding | Security impact |
|---|---|
| Telnet exposed on an untrusted network | Increases remote attack surface |
| Cleartext credential transmission | Credentials may be disclosed through traffic capture |
| Weak account credentials | May allow unauthorized access |
| Unnecessary Telnet service | Avoidable attack surface |

Changing Telnet from its default port does **not** add encryption or fix its plaintext weakness.

## Enumeration

### 1. Check whether TCP port 23 is open

```bash
nmap -p 23 TARGET_IP
```

### 2. Identify the service and version

```bash
nmap -sV -p 23 TARGET_IP
```

Example:

```text
PORT   STATE SERVICE VERSION
23/tcp open  telnet  Linux telnetd
```

This identifies the reported service/software. It does not by itself prove that the host is vulnerable.

### 3. Check Telnet encryption negotiation support

```bash
nmap -p 23 --script telnet-encryption TARGET_IP
```

Interpret the result carefully: support for an encryption option is not proof that the session is actually protected end-to-end.

### 4. Connect manually

```bash
telnet TARGET_IP 23
```

Use only an authorized lab or assessment target. Do not enter real credentials into an untrusted Telnet session.

## Telnet vs SSH

| Feature | Telnet | SSH |
|---|---|---|
| Default port | TCP 23 | TCP 22 |
| Remote terminal | Yes | Yes |
| Built-in session encryption | No | Yes |
| Server host-key verification | No SSH-style host keys | Yes |
| Recommended for untrusted networks | No | Yes |

## Pentesting Takeaways

- Recognize TCP/23 as the default Telnet port.
- Use Nmap to identify the service and reported version.
- Treat cleartext credential transmission as a security concern when verified.
- Do not infer weak credentials, successful access, or a vulnerability from an open port alone.
- Recommend replacing Telnet with SSH for remote administration.

## Key Takeaways

- Telnet provides remote terminal access.
- Its traditional default port is TCP 23.
- Traditional Telnet sends session data in plaintext.
- SSH is the preferred secure alternative.
- Enumeration results must be validated; an open port is not automatically a vulnerability.

> **Practical status:** Concepts and enumeration commands documented. Live-lab verification is pending.
