# Networking
# Networking Practical Notes

## 1. Introduction

Networking allows computers and other devices to communicate with each other. In this practice, I worked with basic Linux networking commands in Ubuntu WSL to understand network interfaces, IP addresses, routing information, listening ports, DNS, and HTTP responses.

## 2. Checking Network Interfaces and IP Addresses

```bash
ip -brief address
```

**What it does:** Displays network interfaces and their assigned IP addresses in a short format.

**What to look for:**

* Interface names.
* IP addresses.
* Interface status.

## 3. Checking Routing Information

```bash
ip route
```

**What it does:** Displays the routing table and shows how network traffic is directed.

**What to look for:**

* `default via` shows the default gateway, which is the next stop for outgoing traffic.
* `dev` shows the network interface being used.

**Important:** Seeing a route does not automatically mean that the destination is reachable.

## 4. Checking Listening TCP Ports

```bash
ss -lnt
```

**What it does:** Displays TCP ports that are listening for incoming connections.

**Important options:**

* `-l` shows listening sockets.
* `-n` shows numeric addresses and ports.
* `-t` shows TCP sockets.

## 5. Checking Listening UDP Ports

```bash
ss -lun
```

**What it does:** Displays UDP sockets that are listening.

**Important options:**

* `-l` shows listening sockets.
* `-u` shows UDP sockets.
* `-n` shows numeric addresses and ports.

A minimal WSL environment may show few or no listening services.

## 6. DNS Lookup Practice

DNS translates domain names into IP addresses and provides other domain information.

Check the IPv4 address record:

```bash
dig example.com A
```

Check the IPv6 address record:

```bash
dig example.com AAAA
```

Check the mail exchange records:

```bash
dig example.com MX
```

**What to look for:**

* Status.
* ANSWER SECTION.
* TTL values.

**Important:**

* NXDOMAIN means the resolver reports that the queried domain name does not exist.
* An empty answer section does not always mean there is a problem. The requested record may not exist.

## 7. Requesting HTTP Response Headers

```bash
curl -I https://example.com
```

**What it does:** Sends an HTTP HEAD request and displays response headers without downloading the full webpage.

**What to look for:**

* HTTP status code.
* Response headers.
* Possible error messages.

## 8. Basic Troubleshooting Sequence

1. Check network interfaces using `ip -brief address`.
2. Check routing information using `ip route`.
3. Check listening TCP and UDP ports using `ss`.
4. Investigate DNS records using `dig`.
5. Check HTTP response headers using `curl -I`.

## 9. Important Reminders

* Network addresses and outputs can differ between computers.
* A listening port does not automatically mean a service is reachable from another computer.
* A routing entry does not prove that a connection is working.
* Always check command output carefully when troubleshooting.

## 10. What I Learned

This practice helped me understand how to inspect network interfaces, identify routing information, check listening ports, investigate DNS records, and inspect HTTP response headers using Linux commands.

These are basic networking skills that form part of my cloud computing learning journey.

## 11. What I Observed

While practising in Ubuntu WSL, I saw that my eth0 interface was up and that my default route went out through eth0 to the gateway 172.19.80.1. The ss commands showed only local services listening, such as DNS on 127.0.0.53 and 127.0.0.54 and port 323 on localhost, which is normal for a minimal WSL setup.

When I first ran dig, Ubuntu told me the command was not found. My first install attempt failed because I typed app instead of apt. After correcting it, I installed dig with `sudo apt install bind9-dnsutils`.

The DNS lookups for example.com gave these results:

* The A record lookup returned two IPv4 addresses with the status NOERROR.
* The AAAA record lookup returned two IPv6 addresses. My first attempt used AAA by mistake, so I corrected it and ran it again.
* The MX lookup returned a single record with priority 0 and no mail server, which tells me that example.com does not accept email.
* The TXT lookup returned an SPF record that does not allow any server to send email for the domain. This agrees with the MX result.

Every answer came from the DNS server at 172.19.80.1, which is the same address as my default gateway.

Finally, `curl -I` returned HTTP/2 200 with the content type text/html and the server shown as cloudflare, so the website was reachable and responding normally.
<img width="1815" height="697" alt="net 1" src="https://github.com/user-attachments/assets/dc289937-f49f-4b8b-89df-73155a09f9e9" />
<img width="1153" height="1078" alt="net 2" src="https://github.com/user-attachments/assets/f3f4791a-158b-4bcd-ae43-f29918f97530" />
<img width="962" height="1080" alt="net 3" src="https://github.com/user-attachments/assets/69c4b58c-17e6-4bb9-815b-3dbf29c6fe11" />
<img width="982" height="1080" alt="net 4" src="https://github.com/user-attachments/assets/1e2257da-7977-40b6-84ec-5bcf63bfe3a5" />
<img width="1382" height="1080" alt="net 5" src="https://github.com/user-attachments/assets/4fb6861f-4ed2-47be-94fa-cbf567eccc85" />

This practice taught me to read command output carefully and to check my own typing before assuming a command has failed.
This folder contains my networking notes, commands and practical exercises from my cloud computing training.
