# SSH (Secure Shell)

## Overview

SSH (Secure Shell) is a cryptographic network protocol used to securely access and manage remote systems.

Common use cases include:

- Remote command-line administration.
- Secure remote command execution.
- Secure file transfer through the SFTP subsystem.
- SSH tunneling and port forwarding.

- **Default port:** TCP 22
- **Transport:** TCP
- **Server daemon:** Commonly `sshd`

## How SSH Works

At a high level, an SSH connection involves:

1. **Transport connection:** The client establishes a TCP connection to the SSH server, commonly on port 22.
2. **Algorithm negotiation:** Client and server negotiate supported cryptographic algorithms.
3. **Key exchange:** They establish shared session keys for protecting the connection.
4. **Server authentication:** The client verifies the server's host key, normally by checking its fingerprint against a trusted source or a previously recorded key.
5. **User authentication:** The user authenticates using an allowed method, such as a password or public key.
6. **Protected session:** SSH provides an encrypted channel for terminal sessions and other supported functions.

**Encryption and authentication are different:**
- Encryption protects data exchanged over the connection.
- Authentication verifies the identity of the server and/or user.

## SSH Authentication Methods

### 1. Password-based Authentication

The user authenticates with an account name and password.

```bash
ssh username@TARGET_IP
```

To connect on a non-default port:

```bash
ssh -p 2222 username@TARGET_IP
```

Security considerations include weak or reused passwords and exposure to password-guessing attempts. The SSH transport encrypts the authentication exchange; this does not make weak passwords safe.

### 2. Public-key Authentication

SSH can authenticate a user using an asymmetric key pair:

- **Private key:** Kept securely by the client. It must not be shared.
- **Public key:** Installed for the account on the server, commonly in `~/.ssh/authorized_keys`.

The client proves possession of the corresponding private key through a cryptographic authentication exchange. The private key itself is not sent to the server.

#### Generate an Ed25519 key pair

```bash
ssh-keygen -t ed25519
```

Typical default files:

| File | Purpose |
|---|---|
| `~/.ssh/id_ed25519` | Private key |
| `~/.ssh/id_ed25519.pub` | Public key |

Protect the private key. A passphrase can add protection if the key file is exposed.

#### Install the public key

```bash
ssh-copy-id username@TARGET_IP
```

To specify a public key explicitly:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub username@TARGET_IP
```

This commonly adds the public key to the remote account's `authorized_keys` file. It requires an initial authentication method and suitable server configuration.

#### Connect using a specific private key

```bash
ssh -i ~/.ssh/id_ed25519 username@TARGET_IP
```

A private-key passphrase may still be requested.

## SSH Host Keys and Fingerprints

A host key identifies the SSH server; it is different from a user's authentication key pair.

When connecting to a server for the first time, the client may display a message similar to:

```text
The authenticity of host '192.168.1.10' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting?
```

Verify the fingerprint through a trusted channel before accepting it, particularly in sensitive environments.

An unexpected host-key change can result from a legitimate rebuild or key rotation, but it can also indicate a possible man-in-the-middle attack. Do not blindly accept unexpected changes.

| Key type | Purpose |
|---|---|
| Server host key | Helps the client verify server identity |
| User public key | Used by the server to verify public-key authentication |
| User private key | Kept by the client and used to prove key possession |

## Nmap Enumeration

### 1. Check the SSH port

```bash
nmap -p 22 TARGET_IP
```

### 2. Detect service and version

```bash
nmap -sV -p 22 TARGET_IP
```

Example:

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.2p1
```

This is service/version identification, not proof of a vulnerability.

### 3. Enumerate advertised authentication methods

```bash
nmap -p 22 --script ssh-auth-methods TARGET_IP
```

This can report methods advertised by the SSH server, such as `publickey`, `password`, or `keyboard-interactive`. The result does not establish whether credentials are weak or whether authentication will succeed.

### 4. Retrieve SSH host-key information

```bash
nmap -p 22 --script ssh-hostkey TARGET_IP
```

This retrieves host-key information and fingerprints that can be useful for identification and comparison.

## Security Considerations

| Configuration or condition | Security concern |
|---|---|
| Weak or reused passwords | Increased risk of account compromise |
| Unnecessary password authentication | May increase exposure to password-guessing attacks |
| Insecurely stored private keys | Key theft may enable unauthorized access |
| Unexpected host-key changes | Could indicate key rotation, rebuild, or MITM risk |
| Outdated SSH implementation | May contain known security issues; verify applicability |
| Unnecessary privileged remote login | Increases impact if the account is compromised |

An open SSH port is not automatically a vulnerability. Validate the service, configuration, authentication exposure, and any suspected software issue before reporting a finding.

## Telnet vs SSH

| Feature | Telnet | SSH |
|---|---|---|
| Default port | TCP 23 | TCP 22 |
| Remote terminal | Yes | Yes |
| Built-in session encryption | No | Yes |
| Server host-key verification | No SSH-style host keys | Yes |
| Common authentication | Basic Telnet login mechanisms | Password, public key, and other supported methods |
| Recommended for untrusted networks | No | Yes |

## Pentesting Takeaways

- Recognize TCP/22 as the default SSH port.
- Use `nmap -sV` for service/version identification.
- Use `ssh-auth-methods` to inspect advertised authentication methods.
- Use `ssh-hostkey` to retrieve server host-key information.
- Distinguish server host keys from user authentication keys.
- Never confuse service identification with vulnerability confirmation.
- Keep private keys secret and verify unexpected host-key changes.

## Key Takeaways

- SSH provides encrypted remote access.
- Its default port is TCP 22.
- Public-key authentication uses a client-held private key and a server-installed public key.
- Host keys help clients verify server identity.
- SSH is the preferred replacement for traditional Telnet on untrusted networks.

> **Practical status:** Concepts and enumeration commands documented. Live-lab verification is pending.
