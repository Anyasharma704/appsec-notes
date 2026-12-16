# Wireshark (Day 9)

- Wireshark shows every packet my computer sends and receives. Each row is one packet.
- Columns: No., Time, Source, Destination, Protocol, Length, Info.
- I captured my own traffic and found a DNS query for www.exploit-db.com.
- I also found a TCP packet to destination port 443 (HTTPS).
- Why it matters: Burp only sees HTTP. Wireshark sees everything — DNS, TCP, TLS — so I can see what an app really sends.
- 
