# DNS — Domain Name System

> A beginner-friendly, practical reference covering DNS fundamentals, records, lookup tools, enumeration, and security considerations.

## Table of Contents

1. [What Is DNS?](#1-what-is-dns)
2. [Why DNS Is Needed](#2-why-dns-is-needed)
3. [DNS Architecture](#3-dns-architecture)
4. [DNS Resolution Process](#4-dns-resolution-process)
5. [DNS Caching and TTL](#5-dns-caching-and-ttl)
6. [Common DNS Record Types](#6-common-dns-record-types)
7. [DNS Tools](#7-dns-tools)
8. [Forward and Reverse DNS Lookup](#8-forward-and-reverse-dns-lookup)
9. [DNS Enumeration](#9-dns-enumeration)
10. [Passive Subdomain Discovery](#10-passive-subdomain-discovery)
11. [DNS Security](#11-dns-security-and-cybersecurity-relevance)
12. [Practical Command Reference](#12-practical-command-reference)
13. [Quick Revision](#13-quick-revision)
14. [Knowledge Check](#14-knowledge-check)
15. [References](#15-references)

---

## 1. What Is DNS?

**DNS (Domain Name System)** is a distributed naming system that translates human-readable domain names into information used by networks, most commonly IP addresses.

For example, people can remember:

`tryhackme.com`

But computers communicate across IP networks. DNS helps resolve that hostname to an IPv4 or IPv6 address.

**In simple words:** DNS works like the internet's naming directory. It helps a client find the network address associated with a hostname.

DNS is not limited to translating names into IP addresses. It also stores information about mail servers, authoritative name servers, aliases, verification data, and other services.

## 2. Why DNS Is Needed

Without DNS, users would need to remember IP addresses for the services they want to access. DNS provides a consistent naming layer.

Example:

```text
User enters:       www.example.com
                         |
                         v
                    DNS lookup
                         |
                         v
                  93.184.216.34
                         |
                         v
                 Client connects to IP
```

The returned address is then used by the client to establish a connection.

DNS resolution and connecting to the service are separate steps: a successful DNS answer does not guarantee that the destination is reachable or that a service is available.

## 3. DNS Architecture

DNS is a distributed, hierarchical system. Its main components have different responsibilities.

| Component | Responsibility |
|---|---|
| Stub resolver | The client-side component that sends DNS questions to a configured resolver |
| Recursive resolver | Finds an answer on behalf of the client, using cache or querying other DNS servers |
| Root name server | Directs the resolver toward the relevant Top-Level Domain (TLD) name servers |
| TLD name server | Directs the resolver toward the domain's authoritative name servers |
| Authoritative name server | Holds DNS data for a zone and provides authoritative answers |

### DNS hierarchy

Consider the domain `www.example.com`:

- `.` — Root
- `com` — Top-Level Domain (TLD)
- `example.com` — Registered domain / domain zone
- `www.example.com` — Hostname

```text
                         Root (.)
                            |
                            v
                       TLD (.com)
                            |
                            v
                    example.com zone
                            |
                            v
                   www.example.com
```

**Important distinction:**

- A **registrar** is a company through which a domain name is registered.
- A **DNS hosting provider** operates DNS infrastructure that hosts a domain's DNS records.
- An **authoritative name server** answers authoritatively for a DNS zone.
- A **web host** runs or serves the website/application.

These roles may be provided by different companies. A domain's registrar or authoritative DNS provider is not automatically its web hosting provider.

## 4. DNS Resolution Process

When a client needs to resolve a hostname, it generally asks its configured recursive resolver. The resolver may already have a cached answer. If not, it can perform the lookup process.

### Simplified resolution flow

```text
Client / Stub Resolver
          |
          | Query: www.example.com A
          v
   Recursive Resolver
          |
          | Check cache
          |
          +------ Cached answer? ------ Yes -----> Return answer
          |
          No
          |
          v
       Root Server
          |
          | Referral to .com name servers
          v
       TLD Server
          |
          | Referral to example.com name servers
          v
 Authoritative Name Server
          |
          | Authoritative A record answer
          v
   Recursive Resolver
          |
          | Cache according to TTL
          v
         Client
```

### Recursive vs. iterative queries

| Query type | Meaning |
|---|---|
| Recursive query | The client asks the resolver to obtain a final answer or report that it cannot resolve the query |
| Iterative query | A DNS server returns the best information it has, which may be a referral to another DNS server |

A client commonly sends a recursive query to its configured resolver. The resolver can then use iterative queries while following referrals through the DNS hierarchy.

### Useful DNS response flags

| Flag | Meaning |
|---|---|
| `QR` | Identifies the message as a query or response; `QR=1` means response |
| `RD` | Recursion Desired — the client requested recursion |
| `RA` | Recursion Available — the responding server supports recursion |
| `AA` | Authoritative Answer — the response is authoritative for the queried name |
| `TC` | Truncated response — the response did not fit and was truncated |

A flag describes the DNS message or server behavior; it should not be interpreted as proof that the destination website is working.

## 5. DNS Caching and TTL

DNS caching stores answers temporarily so that repeated queries can be answered faster and with fewer upstream queries.

**TTL (Time To Live)** tells DNS caches how long a record may be retained before it should be queried again.

Example:

```text
www.example.com.  300  IN  A  93.184.216.34
```

Here, `300` is the record's TTL in seconds (5 minutes).

- A higher TTL can reduce repeated DNS queries.
- A lower TTL allows cached information to expire sooner.
- A TTL does not guarantee that a host will remain reachable for that duration.
- Different resolvers may show different remaining TTL values because their caches may have been populated at different times.

## 6. Common DNS Record Types

DNS records store different kinds of information. The most useful record types for networking and reconnaissance are listed below.

| Record | Purpose | Example use |
|---|---|---|
| A | Maps a hostname to an IPv4 address | `example.com → 93.184.216.34` |
| AAAA | Maps a hostname to an IPv6 address | Returns an IPv6 address |
| MX | Identifies mail servers for a domain | Incoming email routing |
| CNAME | Makes one hostname an alias of another hostname | `www → web.example.net` |
| NS | Identifies authoritative name servers for a zone | DNS delegation |
| TXT | Stores text data | Domain verification and SPF |
| SOA | Contains administrative information about a DNS zone | Zone serial and timers |
| PTR | Maps an IP address to a hostname in reverse DNS | Reverse lookup |
| SRV | Identifies a host and port for a named service | Service discovery |
| CAA | Specifies which certificate authorities may issue certificates for a domain | Certificate issuance policy |

### Important record details

#### A and AAAA

- **A** returns an IPv4 address.
- **AAAA** returns an IPv6 address.
- A hostname can have more than one A or AAAA record.
- An empty AAAA answer only means no AAAA answer was returned for that query; it does not prove that the entire service or organization has no IPv6 deployment.

#### MX

MX records identify mail exchangers for a domain.

Example:

```text
example.com.  3600  IN  MX  10 mail.example.com.
```

The number `10` is the preference value. **Lower preference numbers are preferred** over higher numbers when selecting among available MX records.

An MX record identifies inbound mail routing; it does not, by itself, prove which provider sends every outgoing email.

#### CNAME

A CNAME record aliases one hostname to another hostname.

```text
www.example.com.  IN  CNAME  example.net.
```

A CNAME points to another name, not directly to an IP address. The target name must be resolved separately.

A CNAME pointing to a third-party service is not automatically a vulnerability. A takeover risk may exist only when the target resource is unclaimed or misconfigured and the provider's conditions allow another party to claim it.

#### TXT and SPF

TXT records store arbitrary text. Common uses include domain ownership verification and email authentication policies.

An SPF record is published as TXT data and starts with `v=spf1`.

Example:

```text
v=spf1 include:_spf.example.net ~all
```

Common SPF mechanisms and qualifiers:

| Term | Meaning |
|---|---|
| `include:` | Incorporates another domain's SPF policy |
| `ip4:` | Authorizes an IPv4 address or range |
| `ip6:` | Authorizes an IPv6 address or range |
| `-all` | Fail — explicitly unauthorized sources |
| `~all` | SoftFail — likely unauthorized sources |
| `?all` | Neutral |
| `+all` | Pass — permissive and generally unsafe |

The receiving mail system decides how to handle SPF results. `~all` does not itself guarantee rejection.

SPF also has a DNS-query limit of 10 lookups during evaluation; mechanisms and modifiers that trigger DNS queries can contribute to that limit.

#### NS

NS records identify the authoritative name servers for a DNS zone.

They tell resolvers where to obtain authoritative DNS information. They do not identify the website's web server.

#### SOA

The Start of Authority record contains administrative information about a DNS zone.

Example:

```text
example.com. 1800 IN SOA ns1.example.net. hostmaster.example.com. (
    2026121701 ; Serial
    3600       ; Refresh
    900        ; Retry
    1209600    ; Expire
    300        ; Minimum / negative caching parameter
)
```

| Field | Purpose |
|---|---|
| MNAME | Primary/master name server for the zone |
| RNAME | Responsible party's email address, represented using DNS name syntax |
| Serial | Zone version number used by secondary servers to detect updates |
| Refresh | How often a secondary server checks for updates |
| Retry | How long to wait before retrying a failed refresh |
| Expire | How long a secondary may continue serving the zone without a successful refresh |
| Minimum | Used in negative caching behavior under modern DNS semantics |

The leading `1800` in the example is the SOA record's TTL. It is separate from the final SOA field.

The serial is commonly increased when a zone changes, but its format and update process depend on the DNS operator's configuration.

#### PTR

PTR records support reverse DNS lookups. For IPv4, reverse DNS names are placed under `in-addr.arpa`; IPv6 uses `ip6.arpa`.

A PTR record is configured by the administrator responsible for the relevant reverse DNS zone. Not every IP address has a PTR record.

## 7. DNS Tools

The following tools help inspect DNS records and domain registration information.

### 7.1 WHOIS and RDAP

**WHOIS** is a query protocol and command-line tool commonly used to retrieve domain registration information.

Example:

```bash
whois tryhackme.com
```

Information may include:

- Registrar
- Domain creation, update, and expiration dates
- Domain status codes
- Name servers
- Registrant information, if publicly available

Example interpretation:

| Field | Meaning |
|---|---|
| Registrar | Company through which the domain is registered |
| Creation Date | Date the domain registration was created |
| Registry Expiry Date | Current registration expiry date |
| Name Server | DNS server listed for the domain |
| Domain Status | Registration or transfer status |

**RDAP (Registration Data Access Protocol)** is the modern standardized protocol for registration data. It provides structured responses and is replacing WHOIS in many registration-data services. Availability and fields vary by registry and registrar.

Privacy services or data protection rules may hide registrant details. A missing registrant name does not automatically indicate suspicious activity.

**Security relevance:** Registration data can provide useful context during reconnaissance, but it does not establish who operates a website or where its application is hosted.

### 7.2 dig

`dig` (Domain Information Groper) is a command-line DNS query tool. It is especially useful for inspecting DNS records and understanding responses.

#### Basic syntax

```bash
dig [@DNS_SERVER] DOMAIN [RECORD_TYPE] [OPTIONS]
```

- `@DNS_SERVER` — optional resolver to query.
- `DOMAIN` — hostname or domain being queried.
- `RECORD_TYPE` — record type such as A, MX, or TXT.
- `OPTIONS` — output or query behavior options.

#### Common queries

```bash
# A record
dig tryhackme.com A

# AAAA record
dig tryhackme.com AAAA

# MX record
dig tryhackme.com MX

# Name servers
dig tryhackme.com NS

# TXT records
dig tryhackme.com TXT

# SOA record
dig tryhackme.com SOA

# CNAME record
dig www.tryhackme.com CNAME

# Reverse lookup
dig -x 8.8.8.8

# Query a specific resolver
dig @1.1.1.1 tryhackme.com A

# Concise answer only
dig tryhackme.com A +short

# Display answer section only
dig tryhackme.com A +noall +answer
```

#### Understanding dig output

A typical response contains several sections:

```text
; <<>> DiG <<>> tryhackme.com A
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;tryhackme.com.          IN      A

;; ANSWER SECTION:
tryhackme.com.   300     IN      A       192.0.2.10

;; Query time: 20 msec
;; SERVER: 1.1.1.1#53(1.1.1.1)
;; WHEN: ...
;; MSG SIZE  rcvd: ...
```

The addresses and query ID above are illustrative.

| Output field | Meaning |
|---|---|
| `status: NOERROR` | The DNS query completed without a DNS-level error; it does not guarantee that an answer record exists |
| `NXDOMAIN` | The queried name does not exist according to the responding DNS server |
| `SERVFAIL` | The server could not complete the query |
| `REFUSED` | The server refused the query |
| `qr` | This message is a response |
| `rd` | Recursion was requested |
| `ra` | Recursion is available |
| `ANSWER` | Number of answer records |
| `Query time` | Time taken to receive the response |
| `SERVER` | DNS server that answered the query |

**Important:** `NOERROR` with an empty answer section can occur, for example, when the name exists but has no record of the requested type. Do not confuse this with `NXDOMAIN`.

Multiple A records mean the DNS response returned multiple IPv4 records for that queried name. This alone does not prove that there are multiple websites or explain why multiple addresses are configured.

### 7.3 nslookup

`nslookup` is another command-line DNS query tool. It is available on Windows and on many Linux systems.

#### Basic syntax

```bash
nslookup DOMAIN
nslookup -type=RECORD_TYPE DOMAIN
nslookup -type=RECORD_TYPE DOMAIN DNS_SERVER
```

#### Examples

```bash
# Default lookup
nslookup tryhackme.com

# A record
nslookup -type=A tryhackme.com

# AAAA record
nslookup -type=AAAA tryhackme.com

# MX record
nslookup -type=MX tryhackme.com

# NS record
nslookup -type=NS tryhackme.com

# TXT record
nslookup -type=TXT tryhackme.com

# Query a specific DNS server
nslookup -type=A tryhackme.com 1.1.1.1

# Reverse lookup
nslookup 8.8.8.8
```

`dig` and `nslookup` can query many of the same DNS record types. `dig` generally provides more detailed DNS response information and flexible output controls; `nslookup` is a useful cross-platform utility and quick lookup tool.

### 7.4 host

`host` is a simple DNS lookup utility, commonly available on Linux.

#### Examples

```bash
# Basic lookup
host tryhackme.com

# Specific record type
host -t A tryhackme.com
host -t AAAA tryhackme.com
host -t MX tryhackme.com
host -t NS tryhackme.com
host -t TXT tryhackme.com
host -t SOA tryhackme.com

# Reverse lookup
host 8.8.8.8

# Use a specific DNS server
host tryhackme.com 1.1.1.1
```

### Tool comparison

| Tool | Main use | Strength |
|---|---|---|
| `whois` | Registration data | Registrar and domain registration context |
| `dig` | DNS queries | Detailed output and flexible query options |
| `nslookup` | DNS queries | Widely available and straightforward |
| `host` | DNS queries | Short, readable answers |
| RDAP client / web service | Registration data | Structured registration information |

## 8. Forward and Reverse DNS Lookup

### Forward DNS lookup

Forward lookup resolves a hostname to an IP address.

```text
Hostname  ───────>  IP address
          A / AAAA
```

Examples:

```bash
# Forward lookup for IPv4
dig tryhackme.com A

# Forward lookup for IPv6
dig tryhackme.com AAAA
```

### Reverse DNS lookup

Reverse lookup starts with an IP address and asks DNS for its associated hostname using a PTR record.

```text
IP address  ───────>  Hostname
             PTR
```

Example:

```bash
dig -x 8.8.8.8
```

The `-x` option tells `dig` to perform a reverse lookup. For IPv4, the query uses the corresponding `in-addr.arpa` name.

### Forward vs. reverse

| Feature | Forward lookup | Reverse lookup |
|---|---|---|
| Input | Hostname | IP address |
| Output | IP address | Hostname |
| Record | A / AAAA | PTR |
| Example | `dig example.com A` | `dig -x 8.8.8.8` |

A PTR result is an association published by the administrator of the reverse DNS zone. It is not proof that the hostname currently resolves back to the same IP, that a service is running, or that the host is reachable.

## 9. DNS Enumeration

**DNS enumeration** is the process of collecting DNS-related information about a domain and its infrastructure.

During an authorized assessment, this can help identify:

- IP addresses associated with a domain
- Mail servers and name servers
- DNS aliases and service-related records
- Publicly visible subdomains
- Potentially exposed or misconfigured DNS data

### Basic record enumeration

Use individual record queries to understand what information is publicly returned.

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com TXT
dig example.com SOA
```

### Reverse DNS on an IP

```bash
dig -x 8.8.8.8
```

Reverse DNS may reveal a provider-assigned or administrator-configured hostname. It does not reveal every domain hosted on that IP.

### DNS Zone Transfer (AXFR)

A DNS zone transfer copies zone data between DNS servers, commonly from a primary server to a secondary server.

AXFR is a DNS query type used to request a full zone transfer.

```bash
dig @NAMESERVER example.com AXFR
```

Replace `NAMESERVER` with an authoritative name server for the zone.

**Security note:** Zone transfers should normally be restricted to authorized secondary DNS servers. If a server permits an unauthorized party to retrieve a zone, internal naming information and subdomains may be exposed.

Only test AXFR against systems you own or have explicit authorization to assess. A refused transfer is a normal and expected result on properly restricted servers.

## 10. Passive Subdomain Discovery

A domain may have many subdomains, such as:

```text
example.com
├── www.example.com
├── mail.example.com
├── vpn.example.com
├── dev.example.com
└── staging.example.com
```

A normal DNS query resolves a hostname that is already known. It does not automatically list every subdomain belonging to a domain.

**Passive subdomain discovery** collects names from public sources without directly probing the target's infrastructure for those names.

Passive methods can include:

- Public DNS datasets
- Certificate Transparency logs
- Search engines and public code repositories
- Public asset and internet intelligence services

Passive discovery may still involve sending requests to third-party data providers. The key distinction is that the collection does not directly probe the target infrastructure.

### 10.1 DNSDumpster

DNSDumpster is a public DNS reconnaissance service that aggregates DNS-related information.

It may show:

- Discovered subdomains
- Resolved IP addresses
- Name servers and mail servers
- TXT and CNAME records
- Hosting or network-provider context
- Service and banner observations
- A visual relationship map

**Important limitations:**

- Results depend on the service's data sources and collection methods.
- A displayed IP or banner may be outdated.
- A banner is a fingerprint or observation, not proof of a vulnerability.
- A CDN or reverse proxy address may not be the origin server.

### 10.2 Certificate Transparency (CT) and crt.sh

Certificate Transparency is a public logging system for certificates issued by participating Certificate Authorities. Publicly trusted TLS certificates are commonly recorded in CT logs.

Certificates can contain hostnames in their **Subject Alternative Name (SAN)** extension. Searching CT data can therefore reveal hostnames that have appeared in certificates.

Example search:

[https://crt.sh/?q=%25.example.com](https://crt.sh/?q=%25.example.com)

The wildcard search can return certificates associated with names under `example.com`.

A certificate entry can reveal that a certificate was issued for a hostname, but it does **not** prove that:

- The hostname currently resolves in DNS.
- The host is currently online.
- A service is listening.
- The certificate is currently valid or deployed.
- The hostname is still in use.

Certificate Transparency records can be historical. Always validate important findings separately.

### 10.3 Other discovery tools

| Tool / Service | Purpose |
|---|---|
| crt.sh | Search Certificate Transparency certificate records |
| Censys | Search internet-facing hosts and certificate information |
| SecurityTrails | DNS history and domain intelligence |
| Subfinder | Aggregate passive subdomain discovery from configured public sources |

Subfinder is an aggregation tool. Its results depend on configured sources and available data; use passive mode and understand which sources are being queried.

### Discovery vs. validation

Keep these observations separate:

| Question | Suitable next step |
|---|---|
| Has a certificate been issued for this hostname? | Search CT logs |
| Does the hostname currently resolve? | Query DNS |
| Is the destination reachable? | Perform an authorized connectivity check |
| Is a particular service listening? | Perform an authorized port/service check |

One observation does not prove the others.

## 11. DNS Security and Cybersecurity Relevance

DNS is essential infrastructure and can be involved in several security issues.

| Threat / Issue | Explanation |
|---|---|
| DNS spoofing / cache poisoning | Attempts to cause a resolver or client to accept false DNS information |
| DNS tunneling | Encodes data inside DNS queries or responses to create a covert communication channel |
| Dangling DNS record | A record points to a third-party resource that may no longer be claimed by its owner |
| Unauthorized zone transfer | Exposes zone records to an unauthorized requester |
| Subdomain takeover | A risk that may arise when a dangling DNS record points to a claimable external resource |
| DNS misconfiguration | Incorrect or overly permissive records can expose services or disrupt availability |

### Defensive practices

- Restrict zone transfers to authorized secondary name servers.
- Review DNS records and remove obsolete entries.
- Monitor Certificate Transparency logs for unexpected certificate issuance.
- Review third-party DNS targets and verify that referenced resources remain controlled.
- Use DNSSEC where appropriate to help validate DNS data authenticity and integrity.
- Monitor DNS query patterns for unusual volume or suspicious encoded data.
- Apply appropriate access controls and logging to DNS administration systems.

**DNSSEC does not encrypt DNS traffic.** It provides mechanisms for validating the authenticity and integrity of DNS data through digital signatures.

## 12. Practical Command Reference

Use these commands only against domains and systems you are authorized to investigate.

### Record lookups

```bash
# A and AAAA
dig example.com A
dig example.com AAAA

# Mail and name servers
dig example.com MX
dig example.com NS

# Text and zone information
dig example.com TXT
dig example.com SOA

# Alias and reverse lookup
dig www.example.com CNAME
dig -x 8.8.8.8

# Concise output
dig example.com A +short
```

### Choose a resolver

```bash
dig @1.1.1.1 example.com A
dig @8.8.8.8 example.com MX
```

Different resolvers may return different answers because of caching, geolocation, split-horizon DNS, load distribution, or changes over time. A single differing answer is not enough to identify the cause.

### nslookup equivalents

```bash
nslookup -type=A example.com
nslookup -type=AAAA example.com
nslookup -type=MX example.com
nslookup -type=NS example.com
nslookup -type=TXT example.com
nslookup 8.8.8.8
```

### host equivalents

```bash
host -t A example.com
host -t AAAA example.com
host -t MX example.com
host -t NS example.com
host -t TXT example.com
host 8.8.8.8
```

### Registration information

```bash
whois example.com
```

WHOIS/RDAP services may redact information or return different fields depending on the registry and privacy settings.

## 13. Quick Revision

### Core concepts

| Concept | Remember |
|---|---|
| DNS | Distributed system for resolving names and storing domain-related records |
| Recursive resolver | Obtains an answer for the client |
| Root server | Directs queries toward TLD name servers |
| TLD server | Directs queries toward authoritative name servers |
| Authoritative server | Provides authoritative data for a DNS zone |
| TTL | How long a DNS answer may be cached |
| Forward lookup | Hostname to IP using A / AAAA |
| Reverse lookup | IP to hostname using PTR |
| AXFR | DNS zone transfer |
| CT logs | Public records of certificates issued by participating CAs |

### Record cheat sheet

| Record | Quick meaning |
|---|---|
| A | IPv4 |
| AAAA | IPv6 |
| MX | Mail exchanger |
| CNAME | Alias |
| NS | Name server |
| TXT | Text data / verification / SPF |
| SOA | Zone authority and timing information |
| PTR | Reverse DNS |
| SRV | Service location |
| CAA | Permitted certificate authorities |

### Tool cheat sheet

| Goal | Command |
|---|---|
| Basic DNS query | `dig example.com` |
| IPv4 record | `dig example.com A` |
| IPv6 record | `dig example.com AAAA` |
| Mail server | `dig example.com MX` |
| Name servers | `dig example.com NS` |
| Text records | `dig example.com TXT` |
| Zone information | `dig example.com SOA` |
| Reverse lookup | `dig -x 8.8.8.8` |
| Short answer | `dig example.com A +short` |
| Specific resolver | `dig @1.1.1.1 example.com A` |
| Registration info | `whois example.com` |

## 14. Knowledge Check

1. What is the difference between a recursive resolver and an authoritative name server?
2. Which record maps a hostname to an IPv4 address?
3. Which record is used for reverse DNS lookup?
4. What does the TTL value control?
5. What is the difference between an MX record and an NS record?
6. Does `NOERROR` always mean that an answer record was returned?
7. What is the purpose of a DNS zone transfer?
8. Why does a hostname found in a CT log not prove that it is currently online?
9. What is the difference between passive subdomain discovery and direct DNS validation?
10. Does DNSSEC encrypt DNS queries?

## 15. References

- [ICANN — Registration Data Access Protocol (RDAP)](https://www.icann.org/rdap)
- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2308 — Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308)
- [RFC 4033 — DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 7208 — Sender Policy Framework (SPF)](https://www.rfc-editor.org/rfc/rfc7208)
- [ISC — BIND 9 Documentation](https://bind9.readthedocs.io/)
- [DiG Manual](https://bind9.readthedocs.io/en/latest/manpages.html)
- [Certificate Transparency — Google](https://certificate.transparency.dev/)
- [crt.sh](https://crt.sh/)

---

*Part of [Networking-Notes](https://github.com/sigintrecon/Networking-Notes) — SigintRecon.*
