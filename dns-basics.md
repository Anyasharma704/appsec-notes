# DNS basics (Day 8)

- DNS turns a domain name like google.com into an IP address so the browser can connect to the right server.

## Record types

- A — domain to IPv4 address
- AAAA — domain to IPv6 address
- CNAME — one domain name to another domain name
- MX — mail servers for a domain (with a priority number)
- TXT — free text, e.g. to prove domain ownership or list allowed mail senders

## How a request travels

1. Check your local cache first — if the IP is there, use it.
2. Ask the recursive DNS server.
3. Recursive asks the root server, then the TLD server (.com), then the authoritative server.
4. The authoritative server gives the IP; the answer comes back and is cached for the TTL time.
