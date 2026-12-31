# FTP — File Transfer Protocol

## 1. Overview

FTP (File Transfer Protocol) is an application-layer protocol used to transfer files between a client and a server.

- **Default control port:** TCP 21
- **Transport:** TCP
- **Traditional FTP encryption:** None; commands, credentials, and data may be sent in plaintext.
- **Common use:** Uploading, downloading, and managing files on a remote FTP server.

FTP commonly uses two connections:

| Connection | Purpose | Port |
|---|---|---|
| Control | Commands and server responses | TCP 21 |
| Data | File contents and directory listings | Depends on transfer mode |

## 2. Active vs Passive FTP

### Active FTP

1. The client establishes the control connection to server TCP 21.
2. The client tells the server which client-side port to use for data.
3. The server initiates the data connection from its TCP 20 port to the client's negotiated port.

The server-initiated data connection can be problematic when the client is behind a firewall or NAT.

### Passive FTP

1. The client establishes the control connection to server TCP 21.
2. The client sends a PASV/EPSV request.
3. The server provides a negotiated data port.
4. The client initiates the data connection to that server port.

Passive mode is commonly more practical for clients behind NAT/firewalls because the client initiates both connections.

> **Pentesting priority:** Know the basic difference. Detailed packet-level mechanics are lower priority than identifying FTP, checking anonymous access, and inspecting exposed files.

## 3. FTP, FTPS, and SFTP

| Protocol | Default port | Security |
|---|---:|---|
| FTP | TCP 21 (control) | Traditional FTP is plaintext |
| FTPS | TCP 21 (explicit TLS) or TCP 990 (implicit TLS) | FTP protected with TLS |
| SFTP | TCP 22 | File-transfer subsystem carried over SSH |

**Important:** SFTP is not an encrypted mode of FTP. It is SSH File Transfer Protocol and uses SSH. FTPS is FTP secured with TLS.

## 4. VSFTPD

**vsftpd** means *Very Secure FTP Daemon*. It is FTP server software commonly used on Linux/Unix systems; it is not a separate file-transfer protocol.

- Common control port: TCP 21
- Main configuration file: `/etc/vsftpd.conf`
- It can provide traditional FTP and, when configured, FTP over TLS.

Common configuration directives:

| Directive | Purpose |
|---|---|
| `anonymous_enable=YES` | Allows anonymous FTP login |
| `local_enable=YES` | Allows local system users to log in |
| `write_enable=YES` | Enables FTP write commands, subject to other restrictions |
| `chroot_local_user=YES` | Restricts local users to a chroot environment |
| `ssl_enable=YES` | Enables SSL/TLS support |

A directive alone does not prove that a particular operation is possible. Effective access also depends on filesystem permissions, other server settings, and the server's TLS configuration.

**Security note:** The name *Very Secure FTP Daemon* does not mean every deployment is secure. Traditional FTP traffic is still unencrypted unless TLS is configured and required appropriately.

## 5. Enumeration

Start by checking whether TCP 21 is open:

```bash
nmap -p 21 TARGET_IP
```

Identify the service and version:

```bash
nmap -sV -p 21 TARGET_IP
```

Check for anonymous FTP access:

```bash
nmap -p 21 --script ftp-anon TARGET_IP
```

Retrieve FTP system information where supported:

```bash
nmap -p 21 --script ftp-syst TARGET_IP
```

Discover available FTP NSE scripts:

```bash
nmap --script-help "ftp-*"
```

Connect with an FTP client:

```bash
ftp TARGET_IP
```

An anonymous login commonly uses the username `anonymous`; the server may accept a blank, `anonymous`, or email-like password. Behaviour varies by server.

Common FTP client commands:

| Command | Purpose |
|---|---|
| `ls` | List remote directory contents |
| `pwd` | Show current remote directory |
| `cd DIR` | Change remote directory |
| `get FILE` | Download a file |
| `put FILE` | Upload a file, if permitted |
| `bye` | Disconnect |

## 6. Pentesting Considerations

When FTP is exposed, check:

- Whether anonymous login is enabled.
- Which directories and files the current account can access.
- Whether sensitive backups, configuration files, or credentials are exposed.
- Whether uploads are permitted and where uploaded files are stored.
- Whether credentials or transferred data are exposed in plaintext.
- Whether FTPS is configured securely when encrypted FTP is expected.

**Do not treat an open FTP port or successful anonymous login as proof of compromise.** Verify actual access, file sensitivity, and permissions. Anonymous access is a finding whose impact depends on what the account can read or write.

## 7. Key Takeaways

1. FTP uses TCP and normally listens for its control connection on port 21.
2. FTP uses separate control and data connections.
3. Active FTP has the server initiate the data connection; passive FTP has the client initiate it.
4. Traditional FTP sends data and credentials without encryption.
5. FTPS is FTP protected by TLS; SFTP is carried over SSH.
6. vsftpd is FTP server software, commonly configured in `/etc/vsftpd.conf`.
7. Nmap's `ftp-anon` script can check for anonymous access, but findings must be manually validated.

## 8. Quick Revision

- **FTP:** TCP 21 control connection.
- **Active FTP:** Server initiates the data connection.
- **Passive FTP:** Client initiates the data connection.
- **FTPS:** FTP + TLS.
- **SFTP:** SSH-based file transfer, normally TCP 22.
- **vsftpd:** FTP server daemon, not a protocol.
- **Anonymous access:** Verify what can actually be read or written.
