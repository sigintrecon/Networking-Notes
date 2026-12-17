# DNS — Domain Name System

> **Module:** Network Services  
> **Learning Track:** eJPT  
> **Level:** Beginner → Intermediate  
> **Focus:** DNS Fundamentals, DNS Enumeration, Passive Reconnaissance, and Practical Analysis

---

## Table of Contents

1. [Learning Objectives](#1-learning-objectives)
2. [What is DNS?](#2-what-is-dns)
3. [Domain Name Hierarchy](#3-domain-name-hierarchy)
4. [How DNS Resolution Works](#4-how-dns-resolution-works)
5. [DNS Components](#5-dns-components)
6. [Common DNS Record Types](#6-common-dns-record-types)
7. [DNS Enumeration Tools](#7-dns-enumeration-tools)
   - [WHOIS](#71-whois)
   - [dig](#72-dig)
   - [curl](#73-curl)
   - [nslookup](#74-nslookup)
   - [host](#75-host)
   - [Tool Comparison](#76-tool-comparison)
8. [Reverse DNS Lookup](#8-reverse-dns-lookup)
9. [DNS Zone Transfers](#9-dns-zone-transfers)
10. [Passive Subdomain Discovery](#10-passive-subdomain-discovery)
11. [DNS Security and Common Misconfigurations](#11-dns-security-and-common-misconfigurations)
12. [Practical Workflow](#12-practical-workflow)
13. [TryHackMe Labs](#13-tryhackme-labs)
14. [Quick Revision](#14-quick-revision)
15. [Knowledge Check](#15-knowledge-check)
16. [References](#16-references)

---

## 1. Learning Objectives

By completing this module, you should be able to:

- Explain the purpose of DNS and why it is required.
- Understand the DNS hierarchy and resolution process.
- Differentiate recursive, root, TLD, and authoritative DNS servers.
- Identify and query common DNS record types.
- Use `whois`, `dig`, `curl`, `nslookup`, and `host`.
- Understand DNS caching and TTL.
- Perform basic DNS enumeration.
- Understand reverse DNS and PTR records.
- Explain DNS zone transfers and their security implications.
- Discover subdomains using passive reconnaissance techniques.
- Interpret DNS information from a security and reconnaissance perspective.

---

## 2. What is DNS?

DNS stands for **Domain Name System**.

It is a distributed naming system that translates human-readable domain names into IP addresses.

Computers communicate across networks using IP addresses. Remembering an IP address for every website would be inconvenient, so DNS allows users to access services using domain names.

For example:

```text
Domain Name:  example.com
IPv4 Address: 93.184.216.34
```

When you enter `example.com` into your browser, DNS helps your system discover the IP address associated with that hostname.

### Why is DNS important?

Without DNS, users would need to remember IP addresses instead of domain names.

DNS also provides information about other network services, including:

- Mail servers
- Authoritative nameservers
- Domain verification
- Email authentication policies
- Service discovery

### DNS in a Simple Communication Flow

```text
User enters:
https://example.com

        |
        v

DNS Resolution

        |
        v

example.com → IP Address

        |
        v

Client connects to the server

        |
        v

HTTP/HTTPS Communication
```

**Important:** DNS resolution and connecting to a web server are two separate processes. A successful DNS lookup does not guarantee that the web server is reachable.

---

## 3. Domain Name Hierarchy

DNS uses a hierarchical structure. It is organized into multiple levels, starting from the root.

Consider:

```text
www.example.com
```

Its hierarchy is:

```text
                    .
                 (Root)
                    |
                   com
                    |
                 example
                    |
                   www
```

### 3.1 Root Domain

The root is represented by a dot (`.`).

It is the highest level in the DNS hierarchy.

Root DNS servers help resolvers find the appropriate Top-Level Domain (TLD) nameservers.

### 3.2 Top-Level Domain (TLD)

The TLD is the rightmost part of a domain name.

Examples:

| TLD | Meaning |
|---|---|
| `.com` | Commercial |
| `.org` | Organizations |
| `.net` | Network-related |
| `.edu` | Educational |
| `.pk` | Pakistan |
| `.uk` | United Kingdom |

There are two commonly discussed categories:

- **gTLD:** Generic Top-Level Domain, such as `.com` and `.org`.
- **ccTLD:** Country Code Top-Level Domain, such as `.pk` and `.uk`.

### 3.3 Second-Level Domain

The second-level domain is the name directly below the TLD.

Example:

```text
example.com
```

Here, `example` is the second-level domain.

### 3.4 Subdomain

A subdomain is a domain name below another domain.

Examples:

```text
www.example.com
mail.example.com
admin.example.com
blog.example.com
dev.example.com
```

Subdomains are important during reconnaissance because they may expose additional services, applications, or administrative interfaces.

**Security perspective:** An organization may secure its main website but overlook a forgotten subdomain. That forgotten asset may introduce additional attack surface.

---

## 4. How DNS Resolution Works

When a client requests a domain name, its system needs to discover the corresponding IP address.

A typical DNS resolution process involves the following steps.

### Step 1 — Local DNS Cache

The operating system checks its local DNS cache for a previously resolved result.

If a valid cached answer exists, it may be returned without contacting an external DNS resolver.

### Step 2 — Recursive DNS Resolver

If the answer is not available locally, the client sends a DNS query to its configured recursive resolver.

This resolver is often provided by an ISP or a public DNS provider.

Examples:

| Provider | IPv4 Address |
|---|---|
| Google DNS | `8.8.8.8` |
| Cloudflare DNS | `1.1.1.1` |
| Quad9 | `9.9.9.9` |

The resolver checks its own cache.

If the answer is not cached, it performs the necessary queries to find the answer.

### Step 3 — Root DNS Server

The resolver contacts a root DNS server.

The root server does not normally provide the final IP address. Instead, it directs the resolver toward the appropriate TLD nameservers.

### Step 4 — TLD DNS Server

The resolver contacts the relevant TLD nameserver.

For `example.com`, the relevant TLD is `.com`.

The TLD nameserver provides information about the domain's authoritative nameservers.

### Step 5 — Authoritative DNS Server

The resolver contacts the authoritative nameserver.

This server holds the DNS records for the domain and can provide the requested answer.

For example:

```text
example.com → 93.184.216.34
```

### Step 6 — Response and Caching

The resolver returns the answer to the client.

It may also cache the response according to its TTL.

### Complete Resolution Flow

```text
Client
  |
  | DNS Query
  v
Recursive Resolver
  |
  | Cache Miss
  v
Root DNS Server
  |
  | Referral to TLD
  v
TLD DNS Server
  |
  | Referral to Authoritative NS
  v
Authoritative DNS Server
  |
  | DNS Record
  v
Recursive Resolver
  |
  | DNS Response
  v
Client
```

**Important:** This is the conceptual full-resolution process. In real networks, caching can allow the resolver to skip some or all upstream steps.

---

## 5. DNS Components

Understanding the different DNS server roles is essential.

| Component | Responsibility |
|---|---|
| Recursive Resolver | Finds an answer on behalf of the client |
| Root DNS Server | Directs resolvers toward TLD nameservers |
| TLD DNS Server | Provides delegation information for domains |
| Authoritative DNS Server | Stores and provides DNS records for a domain |

### Recursive vs Authoritative DNS

These terms describe different responsibilities.

**Recursive Resolver:**
- Receives queries from clients.
- Searches its cache.
- Performs additional queries when necessary.
- Returns the final answer to the client.

**Authoritative Server:**
- Stores authoritative DNS information for a zone.
- Provides records for names within that zone.
- Is a source of authoritative DNS answers.

A server may provide more than one DNS-related role, but these concepts should not be confused.

### DNS TTL — Time To Live

TTL specifies how long a DNS record may be cached.

It is generally measured in seconds.

Example:

```text
example.com.  3600  IN  A  93.184.216.34
```

Here:

```text
3600 = TTL in seconds
```

That is one hour.

A resolver can cache the record for the permitted duration.

**Security relevance:** A recently changed DNS record may not be reflected everywhere immediately because different resolvers can hold cached answers until their TTL expires.

---

## 6. Common DNS Record Types

DNS uses different record types to provide different kinds of information.

### 6.1 A Record

An A record maps a hostname to an IPv4 address.

Example:

```text
example.com → 93.184.216.34
```

Query:

```bash
dig example.com A
```

### 6.2 AAAA Record

An AAAA record maps a hostname to an IPv6 address.

Query:

```bash
dig example.com AAAA
```

### 6.3 CNAME Record

CNAME stands for Canonical Name.

It creates an alias from one hostname to another hostname.

Example:

```text
www.example.com → example.com
```

Query:

```bash
dig www.example.com CNAME
```

A CNAME points to another hostname, not directly to an IP address.

### 6.4 MX Record

MX stands for Mail Exchange.

It identifies mail servers responsible for receiving email for a domain.

Example:

```text
example.com → mail.example.com
```

MX records contain a priority value.

Example:

```text
10 mail1.example.com
20 mail2.example.com
```

A lower numerical priority is preferred over a higher one.

Query:

```bash
dig example.com MX
```

**Important:** MX records identify inbound mail servers. They do not, by themselves, prove which service sends every email from that domain.

### 6.5 TXT Record

TXT records store text-based information associated with a domain.

They are commonly used for:

- Domain ownership verification
- SPF
- DKIM-related public keys
- DMARC policies
- Third-party service verification

Query:

```bash
dig example.com TXT
```

#### SPF

SPF stands for Sender Policy Framework.

It specifies which sending systems are authorized by a domain's SPF policy.

Example:

```text
v=spf1 include:_spf.google.com ~all
```

Common mechanisms and qualifiers:

| Value | Meaning |
|---|---|
| `include:` | Incorporates another SPF policy |
| `ip4:` | Authorizes an IPv4 address or range |
| `ip6:` | Authorizes an IPv6 address or range |
| `-all` | Fail |
| `~all` | SoftFail |
| `?all` | Neutral |
| `+all` | Pass |

**Important:** `~all` does not automatically mean that unauthorized messages will be rejected. The receiving mail system decides how to handle the result.

SPF also has a DNS lookup limit of 10 for applicable DNS-querying mechanisms and modifiers. Complex policies can exceed this limit.

### 6.6 NS Record

NS stands for Name Server.

It identifies the authoritative nameservers for a DNS zone.

Example:

```text
example.com → ns1.example.net
example.com → ns2.example.net
```

Query:

```bash
dig example.com NS
```

NS records help identify the DNS infrastructure responsible for a domain.

### 6.7 SOA Record

SOA stands for Start of Authority.

It contains administrative information about a DNS zone.

Query:

```bash
dig example.com SOA
```

Example:

```text
example.com. 1800 IN SOA ns1.example.net. hostmaster.example.com. 2026121701 3600 900 604800 1800
```

SOA fields:

| Field | Meaning |
|---|---|
| MNAME | Primary/master nameserver for the zone |
| RNAME | Responsible party's email address in DNS notation |
| SERIAL | Zone version number |
| REFRESH | How often secondary servers check for updates |
| RETRY | How long to wait before retrying a failed refresh |
| EXPIRE | How long secondary servers may continue using the zone without a successful refresh |
| MINIMUM | Used in negative caching TTL calculations |

The first `1800` in the example is the TTL of the SOA record. The final `1800` is the SOA MINIMUM field.

**Important:** The SERIAL value is a zone version indicator. It is not a timestamp in every DNS implementation.

### 6.8 PTR Record

PTR stands for Pointer Record.

It is used for reverse DNS lookups.

It maps an IP address to a hostname.

Example:

```text
8.8.8.8 → dns.google
```

Query:

```bash
dig -x 8.8.8.8
```

Further explanation is available in [Section 8 — Reverse DNS Lookup](#8-reverse-dns-lookup).

### DNS Record Summary

| Record | Purpose |
|---|---|
| A | Hostname to IPv4 |
| AAAA | Hostname to IPv6 |
| CNAME | Alias to another hostname |
| MX | Mail server |
| TXT | Text-based information |
| NS | Authoritative nameserver |
| SOA | Zone administration information |
| PTR | IP address to hostname |

---

## 7. DNS Enumeration Tools

DNS enumeration is the process of gathering DNS-related information about a domain.

It can reveal:

- IP addresses
- Mail servers
- Nameservers
- Domain registration details
- DNS configuration
- Subdomains
- Potentially exposed infrastructure

We will use several command-line tools to understand and inspect this information.

### 7.1 WHOIS

WHOIS is a query protocol used to retrieve domain registration information.

It can reveal:

- Registrar
- Domain creation date
- Expiration date
- Last updated date
- Nameservers
- Domain status
- Registrant information, when publicly available

Command:

```bash
whois example.com
```

No flags are used in this basic command.

Example information:

```text
Registrar: Example Registrar
Creation Date: 2020-01-01
Expiry Date: 2030-01-01
Name Server: NS1.EXAMPLE.NET
Name Server: NS2.EXAMPLE.NET
```

#### Understanding the Output

| Field | Meaning |
|---|---|
| Registrar | Company through which the domain was registered |
| Creation Date | Original registration date |
| Expiry Date | Current registration expiration date |
| Updated Date | Last registration record update |
| Name Server | Nameservers associated with the domain |
| Domain Status | Registration-related restrictions or states |

**Important distinctions:**

- Registrar is not necessarily the hosting provider.
- Nameserver is not necessarily the web server.
- WHOIS information may be redacted through privacy protection.
- RDAP is the modern standardized registration-data protocol and is increasingly used alongside or instead of traditional WHOIS.

**Security perspective:** WHOIS/RDAP information can help identify an organization's domain infrastructure and registration history.

---

### 7.2 dig

`dig` stands for Domain Information Groper.

It is a command-line tool used to query DNS servers and inspect DNS responses.

#### Basic Query

```bash
dig example.com
```

This normally queries the configured resolver for the domain's A record.

#### Query a Specific Record

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com TXT
dig example.com NS
dig example.com SOA
```

The second argument specifies the record type.

#### Use a Specific DNS Resolver

```bash
dig @1.1.1.1 example.com
```

Explanation:

- `@1.1.1.1` tells `dig` to query the DNS server at `1.1.1.1`.
- `example.com` is the domain being queried.
- No other flags are used.

#### Show Only the Answer

```bash
dig example.com A +short
```

Flag:

| Option | Explanation |
|---|---|
| `+short` | Displays a simplified answer instead of the full DNS response |

This is useful when you only need the resolved IP address.

#### Query Multiple Record Types

```bash
dig example.com MX +short
dig example.com TXT +short
dig example.com NS +short
```

#### Reverse DNS Lookup

```bash
dig -x 8.8.8.8
```

Flag:

| Option | Explanation |
|---|---|
| `-x` | Performs a reverse DNS lookup for the supplied IP address |

#### Trace DNS Resolution

```bash
dig example.com +trace
```

Option:

| Option | Explanation |
|---|---|
| `+trace` | Attempts to trace the DNS delegation path from the root toward the authoritative answer |

This is useful for understanding how DNS resolution follows the hierarchy.

#### Understanding the DNS Response

A typical `dig` response contains several sections:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; flags: qr rd ra;

;; QUESTION SECTION:
;example.com. IN A

;; ANSWER SECTION:
example.com. 3600 IN A 93.184.216.34

;; SERVER:
1.1.1.1#53(1.1.1.1)

;; Query time: 25 msec
```

| Field | Meaning |
|---|---|
| `status: NOERROR` | Query completed without a DNS error |
| `qr` | This message is a response |
| `rd` | Recursion Desired |
| `ra` | Recursion Available |
| `3600` | TTL in seconds |
| `IN` | Internet DNS class |
| `A` | Record type |
| `93.184.216.34` | Returned IPv4 address |
| `SERVER` | DNS server that responded |
| `Query time` | Time taken for the query |

**Important:** `NOERROR` does not necessarily mean that the requested record exists. Check the answer section as well.

---

### 7.3 curl

`curl` is a command-line tool used to transfer data using URLs.

It supports multiple protocols, including HTTP and HTTPS.

It is not a DNS record enumeration tool like `dig`. However, it is useful for understanding how DNS resolution affects actual web connectivity.

When you run:

```bash
curl https://example.com
```

The typical process is:

1. curl processes the URL.
2. The system resolves `example.com` through its configured name-resolution mechanism.
3. curl attempts to connect to the resulting IP address.
4. It sends an HTTPS request.
5. It receives the server's response.

This allows us to examine the relationship between DNS and application-layer communication.

#### Command 1 — Basic HTTP/HTTPS Request

```bash
curl https://example.com
```

Flags: **None.**

Explanation:

- `curl` runs the transfer tool.
- `https://example.com` is the URL being requested.
- HTTPS normally uses TCP port 443.
- By default, curl displays the response body in the terminal.

Use case: Check whether a website responds to an HTTPS request.

#### Command 2 — Fetch Only HTTP Response Headers

```bash
curl -I https://example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-I` | Sends a HEAD request and displays the response headers without downloading the response body |

Use case: Inspect HTTP response headers, status, and server behavior.

**Important:** A HEAD request is not identical to a GET request. Some servers handle them differently.

#### Command 3 — Verbose Output

```bash
curl -v https://example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-v` | Enables verbose output, showing connection details, request headers, response headers, and diagnostic information |

Useful information may include:

- DNS resolution results
- IP address being contacted
- Connection establishment
- TLS handshake details
- HTTP request and response headers

Use case: Troubleshoot whether a failure occurs during name resolution, connection establishment, TLS negotiation, or HTTP communication.

#### Command 4 — Display Only the HTTP Status Code

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

Flags and options:

| Flag / Option | Explanation |
|---|---|
| `-s` | Silent mode; suppresses the progress meter and ordinary error messages |
| `-o /dev/null` | Writes the response body to `/dev/null`, discarding it on Linux |
| `-w` | Writes additional information after the transfer completes |
| `%{http_code}` | curl write-out variable containing the HTTP response status code |
| `\n` | Prints a newline after the status code |

Example output:

```text
200
```

Common HTTP status codes:

| Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found / Temporary Redirect |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

**Important:** `-s` can hide useful diagnostic messages. During troubleshooting, `-v` may be more helpful.

#### Command 5 — Override DNS Resolution for a Request

```bash
curl --resolve example.com:443:93.184.216.34 https://example.com
```

Option:

| Option | Explanation |
|---|---|
| `--resolve` | Supplies a custom address for a specific hostname and port, overriding normal DNS resolution for that request |

The argument format is:

```text
hostname:port:address
```

In this example:

- `example.com` is the hostname.
- `443` is the destination port.
- `93.184.216.34` is the IP address curl should use.

**Why is this useful?**

Suppose DNS points a domain to one IP, but you want to test another server directly.

`--resolve` allows you to do that while retaining the original hostname in the URL. This is important because HTTP Host headers and TLS Server Name Indication (SNI) can still use the hostname.

Use case: Test a specific web server IP without changing the system's DNS configuration or hosts file.

Only use IP addresses belonging to systems you own or are authorized to test.

#### Command 6 — Set a Maximum Time Limit

```bash
curl --max-time 10 https://example.com
```

Option:

| Option | Explanation |
|---|---|
| `--max-time 10` | Sets the maximum total time allowed for the transfer to 10 seconds |

If the transfer exceeds this limit, curl terminates it.

Use case: Prevent a command from waiting indefinitely when a server is slow or unreachable.

#### Command 7 — Follow HTTP Redirects

```bash
curl -L https://example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-L` | Follows HTTP redirects returned by the server |

For example:

```text
http://example.com
        |
        | HTTP 301 Redirect
        v
https://example.com
```

Without `-L`, curl normally displays the redirect response rather than automatically following it.

Use case: Check the final destination of a redirect.

#### Command 8 — Display Response Headers and Body

```bash
curl -i https://example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-i` | Includes HTTP response headers in the output along with the response body |

Difference:

- `-I`: HEAD request; displays headers without the response body.
- `-i`: Performs the normal request and includes headers in the output.

#### Command 9 — Set a Request Method

```bash
curl -X GET https://example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-X GET` | Explicitly sets the HTTP request method to GET |

Other common HTTP methods include:

- GET
- POST
- PUT
- PATCH
- DELETE
- HEAD

`-X` changes the method string. It does not automatically create a request body or configure all behavior associated with a method.

#### Command 10 — Send a Custom HTTP Header

```bash
curl -H "User-Agent: Recon-Lab" https://example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-H` | Adds a custom HTTP request header |

In this example:

```text
User-Agent: Recon-Lab
```

is the header being sent.

Use case: Understand how web servers respond to different HTTP request headers.

Only send custom headers to systems you are authorized to test.

#### curl Command Summary

| Command / Option | Purpose |
|---|---|
| `curl URL` | Basic request |
| `-I` | HEAD request; headers only |
| `-v` | Verbose diagnostic output |
| `-s` | Silent mode |
| `-o` | Write response body to a file or destination |
| `-w` | Display transfer information |
| `--resolve` | Override hostname resolution for a specific host and port |
| `--max-time` | Set maximum transfer duration |
| `-L` | Follow redirects |
| `-i` | Include response headers with body |
| `-X` | Set HTTP method |
| `-H` | Add a custom request header |

**DNS vs curl:**

| Tool | Main Purpose |
|---|---|
| `dig` | Query DNS records |
| `curl` | Test application-layer communication |
| `curl -v` | Inspect connection and request diagnostics |
| `curl --resolve` | Test a chosen IP while retaining the hostname |

Remember: curl is not a replacement for `dig`. It helps us test what happens after name resolution is used by an application.

---

### 7.4 nslookup

`nslookup` is a command-line utility used to query DNS servers.

Basic query:

```bash
nslookup example.com
```

Query a specific record type:

```bash
nslookup -type=A example.com
nslookup -type=AAAA example.com
nslookup -type=MX example.com
nslookup -type=TXT example.com
nslookup -type=NS example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-type=` | Specifies the DNS record type to query |

Query a specific DNS server:

```bash
nslookup example.com 1.1.1.1
```

Here:

- `example.com` is the hostname.
- `1.1.1.1` is the DNS server being queried.

`nslookup` is available on many Windows and Linux systems.

---

### 7.5 host

`host` is a simple command-line DNS lookup utility.

Basic query:

```bash
host example.com
```

Query a specific record type:

```bash
host -t A example.com
host -t AAAA example.com
host -t MX example.com
host -t TXT example.com
host -t NS example.com
host -t SOA example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-t` | Specifies the DNS record type |

Reverse lookup:

```bash
host 8.8.8.8
```

The command attempts to retrieve the PTR record associated with the IP address.

---

### 7.6 Tool Comparison

| Tool | Primary Purpose | Typical Use |
|---|---|---|
| WHOIS | Registration information | Registrar, dates, nameservers |
| dig | Detailed DNS queries | Records, TTL, resolver responses |
| curl | Application communication | HTTP/HTTPS connectivity |
| nslookup | DNS queries | Basic record lookup |
| host | Simple DNS lookup | Quick record and reverse lookup |

**Recommendation:** Learn `dig` deeply because it exposes detailed DNS response information. Understand `curl` separately as an application connectivity and troubleshooting tool.

---

## 8. Reverse DNS Lookup

Forward DNS and reverse DNS perform opposite types of lookups.

### Forward DNS

Forward DNS resolves a hostname to an IP address.

```text
example.com → 93.184.216.34
```

Common records:

- A
- AAAA

### Reverse DNS

Reverse DNS resolves an IP address to a hostname.

```text
8.8.8.8 → dns.google
```

It uses PTR records.

### Reverse Lookup Command

```bash
dig -x 8.8.8.8
```

The `-x` option tells `dig` to perform a reverse lookup.

For IPv4, reverse DNS uses the `in-addr.arpa` domain.

For IPv6, reverse DNS uses the `ip6.arpa` domain.

**Important:** A PTR record does not prove that a hostname is currently reachable or that the hostname identifies the actual owner of a service.

---

## 9. DNS Zone Transfers

A DNS zone contains DNS records associated with a particular DNS namespace.

A zone transfer is a mechanism through which DNS data can be replicated from a primary DNS server to a secondary DNS server.

The common DNS zone transfer types are:

- AXFR — Full zone transfer.
- IXFR — Incremental zone transfer.

### Why Are Zone Transfers Important?

If a DNS server incorrectly allows unauthorized clients to perform a zone transfer, an attacker may retrieve a large portion of the domain's DNS records.

This could reveal:

- Internal hostnames
- Subdomains
- Server names
- Network infrastructure details
- Additional attack surface

### AXFR Query

Syntax:

```bash
dig @NAMESERVER example.com AXFR
```

Explanation:

- `@NAMESERVER` specifies the DNS server to query.
- `example.com` is the DNS zone.
- `AXFR` requests a full zone transfer.

Example using an authorized lab:

```bash
dig @192.0.2.53 example.com AXFR
```

`192.0.2.53` is a documentation-only example address, not a real target.

### Security Note

A properly configured authoritative DNS server should restrict zone transfers to authorized secondary DNS servers.

Never test zone transfers against domains or infrastructure without explicit authorization.

---

## 10. Passive Subdomain Discovery

A normal DNS lookup only resolves a hostname that you already know.

For example:

```bash
dig example.com
```

This does not automatically reveal every subdomain belonging to `example.com`.

Passive subdomain discovery uses publicly available information to identify additional hostnames.

Examples of information sources include:

- Certificate Transparency logs
- DNS aggregation services
- Public search engines
- Internet-wide asset indexes
- Public code repositories

### 10.1 DNSDumpster

DNSDumpster is a DNS reconnaissance and OSINT service.

Website:

https://dnsdumpster.com/

It can help identify:

- Subdomains
- Resolved IP addresses
- Nameservers
- MX records
- TXT records
- CNAME records
- Infrastructure relationships
- Reported services and banners

#### Practical Steps

1. Open DNSDumpster.
2. Search for a domain you are authorized to research.
3. Review the discovered hostnames.
4. Inspect their IP addresses.
5. Review DNS records.
6. Examine the infrastructure map.
7. Record interesting findings for further investigation.

**Important:** A displayed service banner is a fingerprint or observation, not proof that the identified technology is vulnerable.

### 10.2 Certificate Transparency (CT)

Certificate Transparency is a system that makes publicly trusted TLS certificate issuance records publicly auditable.

When a Certificate Authority issues a certificate, information about that certificate can appear in public CT logs.

A certificate may contain multiple hostnames in its Subject Alternative Name (SAN) extension.

Example:

```text
example.com
www.example.com
mail.example.com
dev.example.com
```

These names can help researchers discover additional subdomains.

### 10.3 crt.sh

Website:

https://crt.sh/

It provides a searchable interface for Certificate Transparency log data.

Example search:

```text
%.example.com
```

This searches for certificate entries containing matching names under the domain.

#### Practical Steps

1. Open crt.sh.
2. Search for `%.example.com`.
3. Review the certificate results.
4. Inspect the Common Name and SAN entries.
5. Record interesting subdomains.
6. Compare discovered names with current DNS responses.

**Important:** A certificate entry does not prove that a hostname is currently active or reachable. CT records can contain historical certificates and names.

### 10.4 Subfinder

Subfinder is a command-line tool for discovering subdomains through passive sources.

Example:

```bash
subfinder -d example.com
```

Flag:

| Flag | Explanation |
|---|---|
| `-d` | Specifies the domain to enumerate |

For a passive-only workflow, use passive sources and review the tool's configuration and output.

Subfinder aggregates information from multiple sources. It is not itself a single DNS database.

### Passive vs Active Reconnaissance

| Passive Reconnaissance | Active Reconnaissance |
|---|---|
| Uses publicly available information | Directly interacts with target infrastructure |
| Usually does not probe the target | Sends requests or probes to the target |
| CT log searches | Port scanning |
| DNSDumpster | DNS brute-force enumeration |
| Public WHOIS/RDAP data | Service enumeration |

**Important:** Passive reconnaissance may still involve requests to third-party services. The key distinction is whether you directly interact with the target infrastructure.

---

## 11. DNS Security and Common Misconfigurations

DNS is essential infrastructure, but incorrect configuration can expose useful information or create security problems.

### 11.1 Unauthorized Zone Transfers

If a DNS server allows unrestricted AXFR requests, DNS records may be exposed.

**Defensive measure:** Restrict zone transfers to authorized secondary nameservers.

### 11.2 Dangling DNS Records

A dangling DNS record occurs when a DNS record points to a resource that no longer exists or is no longer controlled by the organization.

Depending on the provider and configuration, this may create a subdomain takeover risk.

**Defensive measure:**

- Regularly audit DNS records.
- Remove unused records.
- Verify third-party resource ownership.
- Monitor DNS changes.

### 11.3 Exposed Subdomains

Forgotten subdomains may expose:

- Development environments
- Administrative interfaces
- Old applications
- Unmaintained services

**Defensive measure:** Maintain an accurate asset inventory and periodically review discovered subdomains.

### 11.4 Weak Email Authentication

Incorrect or incomplete SPF, DKIM, and DMARC configurations can weaken email authentication.

**Defensive measure:**

- Maintain an accurate SPF policy.
- Configure DKIM signing.
- Publish and enforce an appropriate DMARC policy.
- Monitor authentication reports.

### 11.5 DNS Cache Poisoning

DNS cache poisoning is an attack in which false DNS information is inserted into a resolver's cache.

This may cause clients to receive an incorrect IP address for a domain.

**Defensive measures:**

- Use modern DNS resolver software.
- Apply security updates.
- Enable DNSSEC validation where appropriate.
- Follow secure DNS configuration practices.

### 11.6 DNSSEC

DNSSEC stands for Domain Name System Security Extensions.

It adds cryptographic authentication to DNS data.

Its purpose is to help verify that DNS responses are authentic and have not been modified in transit.

DNSSEC does not encrypt DNS queries. It provides data integrity and authentication, not confidentiality.

---

## 12. Practical Workflow

When performing authorized DNS reconnaissance, follow a structured process.

Assume the domain is:

```text
example.com
```

### Step 1 — Registration Information

```bash
whois example.com
```

Review:

- Registrar
- Registration dates
- Nameservers
- Domain status

### Step 2 — Basic DNS Resolution

```bash
dig example.com A
dig example.com AAAA
```

Identify IPv4 and IPv6 records.

### Step 3 — Mail Infrastructure

```bash
dig example.com MX
```

Identify mail servers and priorities.

### Step 4 — TXT Records

```bash
dig example.com TXT
```

Review SPF, verification records, and other public text records.

### Step 5 — Nameservers

```bash
dig example.com NS
```

Identify authoritative nameservers.

### Step 6 — Zone Information

```bash
dig example.com SOA
```

Review the SOA record and its administrative fields.

### Step 7 — Reverse Lookup

```bash
dig -x 8.8.8.8
```

Understand how IP-to-hostname lookups work.

### Step 8 — Passive Subdomain Discovery

Use:

- DNSDumpster
- crt.sh
- Subfinder in passive mode

Record discovered hostnames and compare them against current DNS responses.

### Step 9 — Web Connectivity

```bash
curl -I https://example.com
curl -v https://example.com
```

Inspect HTTP response headers and connection diagnostics.

### Step 10 — Document Findings

A basic reconnaissance report should contain:

| Finding | Example |
|---|---|
| Domain | example.com |
| IPv4 | 93.184.216.34 |
| IPv6 | Not returned |
| Nameservers | ns1.example.net |
| Mail Servers | mail.example.com |
| Subdomains | www.example.com |
| Web Response | HTTP 200 |
| Notes | Additional investigation required |

**Remember:** A DNS finding is not automatically a vulnerability. Validate observations before making security claims.

---

## 13. TryHackMe Labs

The following rooms provide practical exercises related to DNS, reconnaissance, and network services.

### 1. DNS in Detail

https://tryhackme.com/room/dnsindetail

**Recommended:** Start here.

Topics:

- DNS fundamentals
- Domain hierarchy
- DNS resolution
- DNS record types
- Practical DNS queries

### 2. Passive Reconnaissance

https://tryhackme.com/room/passiverecon

Topics:

- WHOIS
- DNS enumeration
- `dig`
- `nslookup`
- DNSDumpster
- Certificate Transparency
- Passive reconnaissance

This room directly supports the reconnaissance techniques covered in these notes.

### 3. Dig Dug

https://tryhackme.com/room/digdug

Topics:

- DNS query investigation
- Using `dig`
- DNS server enumeration
- Practical DNS challenge

A useful lab for applying DNS query knowledge.

### 4. Networking Core Protocols

https://tryhackme.com/room/networkingcoreprotocols

Topics:

- DNS
- WHOIS
- HTTP/HTTPS
- FTP
- SMTP
- POP3
- IMAP

This room helps connect DNS fundamentals with other network services.

### 5. Active Reconnaissance

https://tryhackme.com/room/activerecon

Topics:

- `ping`
- `traceroute`
- `telnet`
- `netcat`
- Active reconnaissance

This is useful after understanding passive reconnaissance.

### Recommended Lab Order

1. DNS in Detail
2. Passive Reconnaissance
3. Dig Dug
4. Networking Core Protocols
5. Active Reconnaissance

Complete the DNS-focused rooms first. The remaining rooms reinforce the wider networking and reconnaissance workflow.

---

## 14. Quick Revision

| Concept | Remember |
|---|---|
| DNS | Resolves domain names to IP addresses |
| Root Server | Directs resolvers toward TLD servers |
| TLD Server | Provides domain delegation information |
| Recursive Resolver | Finds answers on behalf of clients |
| Authoritative Server | Stores authoritative DNS records |
| TTL | DNS cache lifetime in seconds |
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another hostname |
| MX | Mail server |
| TXT | Text-based DNS information |
| NS | Nameserver |
| SOA | Zone administration |
| PTR | Reverse DNS |
| WHOIS | Domain registration information |
| dig | Detailed DNS query tool |
| curl | Application-layer connectivity tool |
| AXFR | Full DNS zone transfer |
| DNSSEC | DNS data authentication and integrity |
| CT Logs | Public certificate issuance records |
| DNSDumpster | DNS reconnaissance service |
| crt.sh | Certificate Transparency search interface |
| Subfinder | Passive subdomain discovery tool |

---

## 15. Knowledge Check

Try answering these questions without looking at the notes.

### Fundamentals

1. What problem does DNS solve?
2. What is the difference between a recursive resolver and an authoritative DNS server?
3. What is the role of a root DNS server?
4. What does TTL represent?
5. Why might two DNS queries return different IP addresses?

### DNS Records

6. Which record maps a hostname to an IPv4 address?
7. Which record maps a hostname to an IPv6 address?
8. What is the difference between A and CNAME?
9. Which DNS record identifies inbound mail servers?
10. What is the purpose of an NS record?
11. Which record is used for reverse DNS?
12. What information does an SOA record contain?

### Tools and Commands

13. Which command queries an MX record using `dig`?
14. What does `+short` do?
15. What does the `-x` option do in `dig`?
16. What is the difference between `curl -I` and `curl -i`?
17. What information does `curl -v` provide?
18. What does `curl --resolve` allow you to do?
19. What is the purpose of the `-t` option in `host`?

### Reconnaissance and Security

20. Why does a normal DNS lookup not reveal every subdomain?
21. What is Certificate Transparency?
22. Why does a certificate entry not prove that a hostname is currently live?
23. What security risk can an unauthorized AXFR response create?
24. What is a dangling DNS record?
25. Does DNSSEC encrypt DNS queries?

---

## 16. References

- [TryHackMe — DNS in Detail](https://tryhackme.com/room/dnsindetail)
- [TryHackMe — Passive Reconnaissance](https://tryhackme.com/room/passiverecon)
- [TryHackMe — Dig Dug](https://tryhackme.com/room/digdug)
- [TryHackMe — Networking Core Protocols](https://tryhackme.com/room/networkingcoreprotocols)
- [TryHackMe — Active Reconnaissance](https://tryhackme.com/room/activerecon)
- [ICANN — Registration Data Lookup / RDAP](https://lookup.icann.org/)
- [Cloudflare — Learning DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Google Public DNS](https://developers.google.com/speed/public-dns)
- [curl Documentation](https://curl.se/docs/)
- [ISC — BIND 9 Documentation](https://bind9.readthedocs.io/)

---

## Completion Criteria

Before marking this module complete, make sure you can:

- [ ] Explain DNS resolution without memorizing blindly.
- [ ] Differentiate recursive and authoritative DNS servers.
- [ ] Identify and query the major DNS record types.
- [ ] Read and interpret `dig` output.
- [ ] Explain the important `curl` flags used in this module.
- [ ] Perform forward and reverse DNS lookups.
- [ ] Explain DNS zone transfers and their risks.
- [ ] Perform passive subdomain discovery.
- [ ] Distinguish an observation from a confirmed vulnerability.
- [ ] Complete the recommended DNS-focused TryHackMe rooms.

**Module Status:** In Progress

**Next Module:** DHCP
