# Day 1: Network Basics and DNS

**Date:** 2 December 2026
**Environment:** Kali Linux in VirtualBox (NAT) and Wireshark on Windows

## What I did

I ran six Linux commands in Kali to inspect my network, then captured a DNS lookup in Wireshark on Windows and read it packet by packet. Raw output is in [`day-01-output.txt`](day-01-output.txt) and the capture is in [`day1.pcapng`](day1.pcapng).

## Commands and results

| Command | What it shows | My result |
|---|---|---|
| `ip a` | Interfaces and IP addresses | `eth0` has `10.0.2.15/24` (a private address) |
| `ip route` | Routing table | default route via `10.0.2.2` |
| `ping -c 4 8.8.8.8` | Reachability and latency | 4 of 4 replies, 0% loss, average 112.9 ms (min 54.0, max 279.2) |
| `dig example.com` | DNS A records | `172.66.147.243` and `104.20.23.154`, TTL 61 s, query time 44 ms |
| `traceroute example.com` | Path to the destination | hop 1 is `10.0.2.2` (about 4 ms), hops 2 to 30 show `* * *` |
| `ip neigh` | Local neighbours (ARP for IPv4, NDP for IPv6) | the gateway `10.0.2.2` is `REACHABLE` |

Notes on the results:

- The first ping took 279 ms and the others about 55 ms, which is normal warm-up.
- `10.0.2.0/24` is VirtualBox's default NAT network, so `10.0.2.15` is the VM's address, not my laptop's real address.
- `* * *` in traceroute does not mean the network is broken, because ping worked. VirtualBox NAT often swallows traceroute's probes.

## Wireshark DNS capture (`day1.pcapng`)

I ran `nslookup example.com 8.8.8.8` on Windows and exported only the six DNS packets. My PC (`10.99.254.70`) talked to Google's DNS server (`8.8.8.8`) over UDP port 53.

| # | Time | Direction | Source port to destination port | What it is |
|---|---|---|---|---|
| 1 | 0.000 s | PC to 8.8.8.8 | 59844 to 53 | PTR query for `8.8.8.8.in-addr.arpa`, ID `0x0001` |
| 2 | 0.032 s | 8.8.8.8 to PC | 53 to 59844 | Answer `dns.google`, TTL 8141 s |
| 3 | 0.034 s | PC to 8.8.8.8 | 59845 to 53 | A query for `example.com`, ID `0x0002` |
| 4 | 0.082 s | 8.8.8.8 to PC | 53 to 59845 | `104.20.23.154` and `172.66.147.243`, TTL 300 s |
| 5 | 0.085 s | PC to 8.8.8.8 | 59846 to 53 | AAAA query for `example.com`, ID `0x0003` |
| 6 | 0.122 s | 8.8.8.8 to PC | 53 to 59846 | `2606:4700:9765:72db:f29e:0:ef6b:ff98`, TTL 60 s |

What I noticed:

- `nslookup` first asked for the name of `8.8.8.8` (the PTR query) so it could print `dns.google` on its `Server:` line, then asked for IPv4 (A) and IPv6 (AAAA) separately.
- Each question used a new source port (59844, 59845, 59846) and its own transaction ID, which is how my PC matches each answer to the right question.
- The A answers match what `dig` returned in Kali. The IPv6 address changed between lookups because the site sits behind a CDN that hands out different addresses.
- The TTLs differ: 8141 s for the reverse lookup, 300 s for IPv4 and 60 s for IPv6.
- DNS here is plain text over UDP, so anyone on the path could read which names my PC looked up.

## Mistakes I made and fixed

- I pasted Windows commands (`ipconfig`, `explorer`, `scp` with a Windows path) into the Kali terminal. They only work in Windows PowerShell or Command Prompt, so always check which prompt I am in.
- A stray `~` after `example.com` made `nslookup` look up a domain that does not exist and return `NXDOMAIN`. One extra character changes the question.
- `ipconfig /flushdns` needs an administrator Command Prompt.
- My first cleaned output file still had colour codes. I regenerated it without them by running the commands in a loop and writing straight to a file.
- My Wireshark capture contained thousands of unrelated packets, so I exported only the displayed DNS packets before publishing.

## What I learned

- A private address like `10.0.2.15` only works inside my local network, and the gateway is the device that forwards my traffic to the internet.
- DNS turns a name into IP addresses, and the same name can return more than one address (and both IPv4 and IPv6).
- A transaction ID and a changing source port let my PC match each DNS answer to the right question.
- TTL tells a resolver how long it may cache an answer, and different records can have very different TTLs.
- Reading real packets in Wireshark and then checking them against `dig` made the theory much clearer than reading about it.
