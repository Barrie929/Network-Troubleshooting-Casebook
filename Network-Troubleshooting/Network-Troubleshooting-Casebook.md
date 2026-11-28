---
title: Network Troubleshooting Casebook
date: 2026-11-28
tags: [networking, troubleshooting, wireshark, dns, routing, linux, windows, soc, homelab]
status: complete
---

# Network Troubleshooting Casebook

> **Home lab project.** Four realistic help-desk tickets, each created on purpose in a lab I own and then troubleshot step by step from a Kali Linux client.
> Every ticket follows the same flow: **Symptoms → Evidence → Root cause → Fix → Verification**.
> All addresses shown are private lab addresses (RFC 1918) or public services (Cloudflare/Google DNS, example.com). MAC addresses, public IPv6 addresses, ISP routers, usernames and hostnames have been removed.

---

## Goal

Practice structured, evidence-based network troubleshooting the way a help desk / SOC analyst works:

- Reproduce what the **user** experiences, not just what a quick test shows
- Troubleshoot **bottom-up** through the OSI layers (Layer 2 → 3 → 4 → 7)
- Prove each conclusion with **two sources of evidence** (client + server, capture + config, tool A + tool B)
- Always compare against a **known-good baseline**, then **restore and verify**

## Skills demonstrated

| Area | What I used |
|---|---|
| Layer 2 | ARP / neighbor table (`ip neigh`), unanswered ARP in Wireshark |
| Layer 3 | `ping`, `traceroute`, `ip route`, `ip route get`, route metrics, IPv4 vs IPv6 |
| Layer 4 | `nc`, `Test-NetConnection`-style port checks, TCP handshake / retransmissions, `ss`, `Get-NetTCPConnection`, `netstat` |
| DNS | `dig`, `dig @server`, `getent`, `resolvectl`, systemd-resolved, nsswitch order, DNS over TCP fallback |
| Packet analysis | Wireshark + `tshark` (capture filters, display filters, multi-interface capture) |
| Host firewalls | Windows Defender Firewall (PowerShell), Linux `iptables` / `ip6tables` with counters |
| Integrity / forensics | `diff` against baselines, `sha256sum` (file integrity monitoring idea), `stat` timestamps |
| Scripting | Bash loops and parallel jobs, PowerShell TCP listener |

---

## Lab environment

| Role | Device | Address |
|---|---|---|
| Client (troubleshooting workstation) | Kali Linux, Wi-Fi `wlan0` | `192.168.1.35/24` |
| Printer / server (Ticket 1) | Windows 11 laptop acting as `PRINTER-01` | `192.168.1.52` |
| Gateway + local DNS | Home router | `192.168.1.1` |
| Upstream DNS | Cloudflare | `1.1.1.1` |
| "Wrong" gateway (Ticket 3) | Unused address, verified empty with ARP | `192.168.1.254` |

```text
 [Kali client .35] ---- Wi-Fi ---- [Router .1] ---- ISP ---- Internet (1.1.1.1, 8.8.8.8, example.com)
        |
        +---- Wi-Fi ---- [Windows PRINTER-01 .52]  (TCP 9100)
```

**How DNS works on the Kali client** (important for Tickets 2 and 4):

```text
app (curl, ping, browser, dig) → 127.0.0.53 (systemd-resolved: cache + reads /etc/hosts) → 1.1.1.1 / 192.168.1.1
```

Name-resolution order (`/etc/nsswitch.conf`): `hosts: files mdns4_minimal [NOTFOUND=return] dns` → **`/etc/hosts` is checked before DNS**.

### Baseline (known-good state)

| Check | Result |
|---|---|
| `ip route` | `default via 192.168.1.1 dev wlan0 proto dhcp metric 600` |
| DNS servers | `1.1.1.1`, `192.168.1.1` (+ router IPv6, redacted) |
| `dig example.com` | NOERROR, ~12–20 ms, `SERVER: 127.0.0.53` |
| Parallel burst of 15 lookups | 15/15 answered, 8–60 ms |
| `traceroute -n 8.8.8.8` | hop 1 `192.168.1.1`, then ISP hops (redacted), reaches `8.8.8.8` at hop 9 |
| `iptables -S OUTPUT` | `-P OUTPUT ACCEPT` (no rules) |
| `/etc/hosts` | stock file, SHA-256 recorded |
| Ping Windows `.52` | **100 % loss**, but ARP shows a MAC → host is up, Windows Firewall (Public profile) drops ICMP |

> **Lesson from the baseline:** *no ping reply ≠ host down.* ARP (Layer 2) can't be blocked by the host firewall, so a MAC in the neighbor table proves the device is alive.

---

## Troubleshooting method (used for every ticket)

1. **Layer 2:** is the device on the network? (`ip neigh`)
2. **Layer 3:** can I reach the IP? Which route is used? (`ping`, `ip route get`, `traceroute`)
3. **Layer 4:** is the service port accepting connections? (`nc -zv`, Wireshark handshake)
4. **Layer 7:** does the application work? (`curl`, `dig`)
5. Compare with the **baseline** (`diff`), confirm on **both ends**, fix, then re-run the **same test that failed**.

---

## Ticket #1001: "I can't print to PRINTER-01"

> *"It worked earlier today. Nothing comes out and the print job just fails."*

**Lab setup:** `PRINTER-01` is a Windows laptop running a small PowerShell listener on **TCP 9100** (raw printing / JetDirect), see `scripts/printer.ps1`. Two Windows Firewall rules allow ICMP and TCP 9100 **only from the client IP** (least privilege). The fault: the print service was stopped.

### Symptoms
- Print jobs fail; the printer "looks" online.

### Evidence (client side, bottom-up)

| Layer | Test | Result |
|---|---|---|
| 2 | `ip neigh show 192.168.1.52` | `lladdr xx:xx:xx:xx:xx:xx DELAY` ✅ |
| 3 | `ping -c 4 192.168.1.52` | 4/4 replies, `ttl=128` (Windows) ✅ |
| 4 | `nc -zvn -w 3 192.168.1.52 9100` | `Connection timed out` after 3 s ❌ |

Wireshark: Kali's `[SYN]` to port 9100 followed by two `[TCP Retransmission] [SYN]` (≈1 s, then ≈2 s later, exponential backoff, same source port). **No SYN/ACK and no RST came back.**

![Ticket 1: SYN retransmissions, no reply from the printer](screenshots/tc1-wireshark-service-down.png)

**Why a timeout and not "connection refused"?** A closed port normally answers with a RST. Windows Firewall instead **silently drops** packets to ports with no listener, so from the client, *service stopped* and *firewall blocking* look identical. The only way to tell them apart is to check the server.

### Evidence (server side)

```powershell
Get-NetTCPConnection -LocalPort 9100 -State Listen   # (no output)
netstat -ano | findstr :9100                         # (no output)
Get-NetFirewallRule -DisplayName "LAB-Casebook Printer 9100" | Format-Table DisplayName, Enabled, Action
# LAB-Casebook Printer 9100   True   Allow
```

Two tools agree that nothing is listening; the firewall rule is enabled and allowing.

### Root cause
The print service on PRINTER-01 was stopped, so nothing was listening on TCP 9100. The firewall was not the cause.

### Fix
Restarted the print service (`printer.ps1`).

### Verification
- Server: `0.0.0.0:9100 Listen`, owning PID → `powershell` (the print service).
- Client: `nc -zvn` → `open`; test page printed on PRINTER-01.
- Wireshark: full handshake `SYN → SYN/ACK → ACK`, then `[PSH, ACK] Len=33` (the 33-byte test page: 32 characters + newline), then a clean FIN close. Source ports in the capture match the printer log.

![Ticket 1: healthy handshake and print job after the fix](screenshots/tc1-wireshark-fixed.png)

### Lessons
- On Windows hosts, a TCP **timeout** can mean *service down* **or** *firewall block*, so **check the server**.
- Confirm with two tools (`Get-NetTCPConnection` + `netstat`).
- Side finding during setup: a firewall rule that "didn't work" had a **typo in its name**. Always verify a fix actually exists (`Get-NetFirewallRule`).

---

## Ticket #1002: "DNS works intermittently"

> *"Some websites load right away, others take forever or say 'server not found'. Refreshing sometimes works."*

**Lab setup (the misconfiguration):** an over-aggressive host firewall "hardening" policy on the client. It rate-limits outgoing UDP/53 to 2 per second (burst 4), drops the rest, and drops **all** TCP/53.

### Symptoms
- A single test lookup works fine:
  ```text
  dig google.com   →   Query time: 16 msec   ✅
  ```
- A browser-like burst (15 lookups at the same time) fails:
  ```text
  apple.com      Query time: 20 msec
  spotify.com    Query time: 20 msec
  paypal.com     Query time: 16 msec
  imbd.com       Query time: 44 msec
  reddit.com     FAILED (timeout)
  nytimes.com    FAILED (timeout)
  ... (11 FAILED in total)
  ```
  A second run: again ~4 succeed, but **different domains**. That's the user's "intermittent".

Test used (all lookups in parallel, like a browser opening a page):

```bash
sudo resolvectl flush-caches
{ for d in amazon.com apple.com bing.com cnn.com ebay.com espn.com imbd.com linkedin.com netflix.com nytimes.com paypal.com reddit.com spotify.com yahoo.com zoom.us; do
    ( r=$(dig +noall +stats +tries=1 +timeout=2 $d | grep -o "Query time: [0-9]* msec")
      printf "%-14s %s\n" "$d" "${r:-FAILED (timeout)}" ) &
  done; wait; } | cat
```

### Evidence
1. **Where do the queries disappear?** Captured on loopback **and** Wi-Fi at the same time:
   ```bash
   sudo tshark -i lo -i wlan0 -f "port 53" -a duration:15 -w /tmp/capture.pcapng
   ```
   | Point on the path | Queries seen |
   |---|---|
   | app → resolver (`127.0.0.53`, on `lo`) | **15** |
   | resolver → internet (on `wlan0`) | **4** |

   11 queries vanished **inside the host**, before reaching the network card. The resolver even switched from `1.1.1.1` to `192.168.1.1` with no improvement, so the DNS servers weren't the problem.

   ![Ticket 2: 15 queries reach the local resolver, only 4 leave the computer](screenshots/tc2-wireshark-queries-not-leaving.png)

2. **What changed?** Compared the host firewall with the baseline:
   ```text
   $ sudo iptables -S OUTPUT | diff baseline-iptables.txt -
   1a2,4
   > -A OUTPUT -o wlan0 -p udp --dport 53 -m limit --limit 2/sec --limit-burst 4 -j ACCEPT
   > -A OUTPUT -o wlan0 -p udp --dport 53 -j DROP
   > -A OUTPUT -o wlan0 -p tcp --dport 53 -j DROP
   ```
3. **Proof it is dropping real traffic:** rule counters showed **243 UDP + 233 TCP = 476 DNS packets dropped** during normal use.

**Interesting finding while building the lab:** with only UDP rate-limited, the problem was **hidden**. `tshark -f "tcp port 53"` showed systemd-resolved quietly **falling back to DNS over TCP** (one reused TCP connection carrying 11 queries, even using TCP Fast Open). Blocking TCP/53 removed that fallback, a classic real-world mistake ("DNS only uses UDP").

### Root cause
A host firewall policy rate-limited outgoing UDP/53 (2/s, burst 4) and blocked TCP/53, so DNS failed whenever more than a few lookups happened at once.

### Fix
Removed the three rules from `iptables` and `ip6tables`; restarted `systemd-resolved` so it went back to its primary server.

### Verification
- `iptables -S OUTPUT | diff baseline -` → **identical**
- `Current DNS Server: 1.1.1.1`
- Parallel burst → **15/15 answered**, 12–36 ms, no failures
- NetworkManager DNS settings unchanged from the backup

### Lessons
- **Reproduce the user's workload.** One `nslookup` can pass while real browsing fails.
- **DNS uses TCP too.** Never block TCP/53.
- Packets dropped by the local firewall never appear in a NIC capture, so *"seen on `lo`, missing on `wlan0`"* points to the host itself.
- A resilient client (TCP fallback) can **mask** a network fault; less capable devices on the same network would still break.

---

## Ticket #1003: "Connected to Wi-Fi, but some websites won't load"

> *"Full Wi-Fi bars. Some sites load fine, others don't load at all."*

**Lab setup (the misconfiguration):** a leftover **static default route** to a gateway that doesn't exist (`192.168.1.254`), with a **better metric (100)** than the correct DHCP route (600).

### Symptoms

| Test | Result |
|---|---|
| `ping 192.168.1.1` (router) | ✅ 3/3, ~4 ms. The local network works |
| `ping 8.8.8.8` | ❌ `From 192.168.1.35 ... Destination Host Unreachable` |
| `curl https://example.com` | ✅ HTTP 200 |
| `curl https://github.com` | ❌ `Failed to connect ... Could not connect to server` |

### Evidence
- **The error comes from the client itself** (`From 192.168.1.35`), so it can't even reach its next hop.
- **IPv4 vs IPv6:**
  ```text
  curl -4 https://example.com   →  Failed to connect (≈3 s)
  curl -6 https://example.com   →  HTTP 200
  dig +short AAAA github.com    →  (empty: GitHub is IPv4-only)
  ```
  Dual-stack sites escape over IPv6; IPv4-only sites fail. That's why the user sees "some sites work". DNS still worked because the router's DNS is on the local subnet, so a quick `nslookup` would wrongly say "network is fine".
- **Which route is actually used?**
  ```text
  $ ip route get 8.8.8.8
  8.8.8.8 via 192.168.1.254 dev wlan0 src 192.168.1.35

  $ ip route
  default via 192.168.1.254 dev wlan0 metric 100
  default via 192.168.1.1 dev wlan0 proto dhcp src 192.168.1.35 metric 600
  ```
  The correct gateway **is** in the table, but it's out-voted (lower metric wins).
- **Does that gateway exist?** `ip neigh show 192.168.1.254` → `FAILED`
- **Where does the path stop?**
  ```text
  traceroute -n -m 5 8.8.8.8
   1  192.168.1.35  3071 ms !H  3071 ms !H  3071 ms !H
  ```
  Hop 1 is the client itself with `!H` (host unreachable) after ~3 s of ARP attempts. Baseline hop 1 was `192.168.1.1`.
- **Wireshark:** repeated `Who has 192.168.1.254? Tell 192.168.1.35` with **no reply** (3 ARP attempts per round).

![Ticket 3: unanswered ARP requests for the wrong gateway](screenshots/tc3-wireshark-arp-no-reply.png)

### Root cause
A static default route to a nonexistent gateway (`192.168.1.254`, metric 100) overrode the correct DHCP route via `192.168.1.1` (metric 600), so all IPv4 internet traffic was sent to a dead next hop.

### Fix
```bash
sudo ip route del default via 192.168.1.254 dev wlan0 metric 100
```

### Verification
- `ip route | diff baseline -` → **identical**
- `ip route get 8.8.8.8` → `via 192.168.1.1`
- `ping 8.8.8.8` → 0 % loss; `curl -4 example.com` → 200; `curl github.com` → 200
- `traceroute` hop 1 → `192.168.1.1`

### Lessons
- `ip route get <IP>` shows the route **actually used**; don't stop at "the right gateway is in the table".
- **Lowest metric wins.**
- "Destination Host Unreachable" **from your own IP** = can't reach the next hop (wrong/dead gateway, wrong subnet).
- **Dual-stack can hide an IPv4 outage.** Test with `curl -4` and `curl -6`.
- Side finding: NetworkManager immediately re-adds its own routes, so manual `ip route del/add` on its routes can be undone behind your back.

---

## Ticket #1004: "example.com keeps taking me to the wrong page"

> *"When I go to example.com I get a strange page. Every other site is fine. My coworker can open it normally."*

**Lab setup (simulated tampering):** a line added to `/etc/hosts` redirects `example.com` to `127.0.0.1`, where a local web server (`python3 -m http.server`, bound to loopback only) serves a clearly labelled fake page. Hosts-file redirection is a real attacker / malware technique. `example.com` is reserved for documentation, so nothing real was affected.

### Symptoms
```text
curl -s http://example.com | grep -o "<title>.*</title>"
<title>FAKE PAGE - Lab Ticket 1004</title>      (baseline: <title>Example Domain</title>)

curl -s http://github.com -o /dev/null -w "%{http_code}"
301                                             (other sites fine)
```

### Evidence
- **Authoritative DNS vs what the system uses:**
  ```text
  $ dig @1.1.1.1 +short example.com
  104.20.23.154
  172.66.147.243

  $ getent ahostsv4 example.com
  127.0.0.1       STREAM example.com

  $ ping -c 1 example.com
  PING example.com (127.0.0.1) ...
  ```
  ![Ticket 4: real DNS gives the real IPs, the system goes to 127.0.0.1](screenshots/tc4-dig-vs-getent.png)

- **Trap:** plain `dig example.com` (via the local stub `127.0.0.53`) **also** returned `127.0.0.1`, because systemd-resolved reads `/etc/hosts` too. Only `dig @1.1.1.1` shows what real DNS says.
- **Where did the answer come from?**
  ```text
  $ resolvectl query example.com
  example.com: ::1
               127.0.0.1   (localhost)
  -- Data is authenticated: yes; ...
  -- Data from: synthetic
  ```
  `synthetic` = generated locally from the hosts file. Note: "authenticated: yes" only means *local source*, **not** *legitimate*.
- **Integrity check against the baseline:**
  ```text
  sha256sum /etc/hosts      → hash does NOT match the baseline hash
  diff baseline-hosts /etc/hosts
  7a8
  > 127.0.0.1 example.com
  stat /etc/hosts           → modified: 2026-11-26 16:44:53 -0500  owner: root
  ```
  Editing `/etc/hosts` requires **root**, so this is admin-level tampering, and the modification time is the anchor for searching other logs.
- **What is serving the fake page?**
  ```text
  $ sudo ss -tlnp 'sport = :80'
  LISTEN 0 5 127.0.0.1:80  0.0.0.0:*  users:(("python3",pid=...,fd=3))
  ```

### Root cause
A tampered `/etc/hosts` entry redirected `example.com` to a local fake web server. Because nsswitch checks `files` before `dns`, the hosts file overrides legitimate DNS.

### Fix
Restored `/etc/hosts` from the known-good backup, flushed the resolver cache, stopped the rogue listener.

### Verification
- `diff baseline /etc/hosts` → **identical**; SHA-256 matches the baseline
- `getent ahostsv4 example.com` → real IPs (same as `dig @1.1.1.1`)
- `resolvectl query` → `Data from: cache network` (no longer `synthetic`)
- Page title → `Example Domain`; nothing listening on port 80

### Lessons
- Compare **authoritative DNS** (`dig @server`) with **what the system uses** (`getent`). A mismatch means a local override.
- Know the resolver chain: on systemd-resolved systems even `dig` via the stub sees `/etc/hosts`.
- Hash baselines (file integrity monitoring) catch this kind of tampering instantly.

---

## Summary

| Ticket | Complaint | Key evidence | Root cause | Fix |
|---|---|---|---|---|
| #1001 | Can't print | Ping OK, TCP 9100 SYNs unanswered; no listener on server | Print service stopped | Restart service |
| #1002 | DNS intermittent | 15 queries in, 4 out; new firewall rules; 476 drops | UDP/53 rate limit + TCP/53 block | Remove rules |
| #1003 | Some sites won't load | Host-reported unreachable; `ip route get` → `.254`; ARP FAILED | Bad static default route, lower metric | Delete route |
| #1004 | Site goes to wrong page | `dig @1.1.1.1` ≠ `getent`; hosts hash/diff; `synthetic` | Tampered `/etc/hosts` | Restore from baseline |

## Lessons learned (overall)

1. **Baseline first.** `diff` against a known-good state answered "what changed?" in seconds in three of four tickets.
2. **Bottom-up, one layer at a time.** Each layer either passed or pointed to the next check.
3. **Reproduce the user's experience** (parallel DNS lookups, IPv4-only sites), not just a single quick test.
4. **Your tools have their own path.** `dig` via the local stub, captures after the host firewall, IPv6 bypassing IPv4: know what each tool actually tests.
5. **Confirm on both ends** (client capture + server sockets) before naming a root cause.
6. **Always restore and verify** by re-running the exact test that failed.

## What I would improve next time
- Add a second client (phone or VM) to show how devices without DNS-over-TCP fallback behave in Ticket 2.
- Send firewall counters and `/etc/hosts` hash checks to a SIEM (e.g., Splunk / Wazuh) and build alerts for them.
- Repeat Ticket 3 on IPv6 (bad IPv6 default route) to complete the dual-stack picture.

---

## Reproduce the lab (lab use only)

Run only on machines you own. Each fault is fully reversible.

<details>
<summary>Ticket 1: fake printer (Windows, Admin PowerShell)</summary>

```powershell
New-NetFirewallRule -DisplayName "LAB-Casebook ICMP" -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -RemoteAddress <CLIENT_IP> -Action Allow -Profile Any
New-NetFirewallRule -DisplayName "LAB-Casebook Printer 9100" -Direction Inbound -Protocol TCP -LocalPort 9100 -RemoteAddress <CLIENT_IP> -Action Allow -Profile Any
powershell -ExecutionPolicy Bypass -File .\scripts\printer.ps1     # fault = stop it with Ctrl+C
# cleanup
Remove-NetFirewallRule -DisplayName "LAB-Casebook*"
```
</details>

<details>
<summary>Ticket 2: DNS rate limit + TCP/53 block (Kali)</summary>

```bash
for t in iptables ip6tables; do
  sudo $t -A OUTPUT -o wlan0 -p udp --dport 53 -m limit --limit 2/second --limit-burst 4 -m comment --comment "LAB-tc2 dns ratelimit" -j ACCEPT
  sudo $t -A OUTPUT -o wlan0 -p udp --dport 53 -m comment --comment "LAB-tc2 dns drop" -j DROP
  sudo $t -A OUTPUT -o wlan0 -p tcp --dport 53 -m comment --comment "LAB-tc2 dns tcp drop" -j DROP
done
# cleanup
for t in iptables ip6tables; do sudo $t -D OUTPUT 3; sudo $t -D OUTPUT 2; sudo $t -D OUTPUT 1; done
sudo systemctl restart systemd-resolved
```
</details>

<details>
<summary>Ticket 3: bad default route (Kali)</summary>

```bash
sudo ip route add default via <UNUSED_IP> dev wlan0 metric 100
# cleanup
sudo ip route del default via <UNUSED_IP> dev wlan0 metric 100
```
</details>

<details>
<summary>Ticket 4: hosts-file redirect (Kali)</summary>

```bash
sudo cp /etc/hosts ~/hosts-backup.txt
sudo python3 -m http.server 80 --bind 127.0.0.1 --directory ./fakesite
echo "127.0.0.1 example.com" | sudo tee -a /etc/hosts
# cleanup
sudo cp ~/hosts-backup.txt /etc/hosts && sudo resolvectl flush-caches   # then Ctrl+C the server
```
</details>

## Repository structure

```text
Network-Troubleshooting-Casebook/
├── README.md                 ← this note
├── screenshots/
│   ├── tc1-wireshark-service-down.png
│   ├── tc1-wireshark-fixed.png
│   ├── tc2-wireshark-queries-not-leaving.png
│   ├── tc3-wireshark-arp-no-reply.png
│   └── tc4-dig-vs-getent.png
├── scripts/
│   └── printer.ps1
└── fakesite/
    └── index.html
```

Raw captures (`.pcapng`) and raw command outputs are kept **private**: they contain MAC addresses, public IPv6 addresses and ISP router addresses.

## Publishing checklist
- [x] Removed secrets and identifying details (MACs, public IPv6, ISP hops, usernames, hostnames, Wi-Fi name)
- [x] Added a README and setup instructions
- [x] Checked screenshots and logs (no MACs; terminal prompt usernames cropped/edited)
- [x] Clearly labeled this as a lab project
