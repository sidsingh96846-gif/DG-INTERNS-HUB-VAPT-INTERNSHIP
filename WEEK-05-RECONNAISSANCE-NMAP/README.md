# Week 5 — Reconnaissance and Nmap Fundamentals

**Status:** Completed  
**Practical date recorded in report:** 16 December 2026  
**Environment:** Kali Linux running in Oracle VirtualBox

## Objectives
- Review reconnaissance and DNS resolution.
- Inspect IP configuration and default route.
- Verify network connectivity.
- Perform Nmap scans against the local loopback interface.

## Observed results

| Check | Result |
|---|---|
| Interface | `eth0` — UP |
| IPv4 | `10.0.0.3/24` |
| Broadcast | `10.0.0.255` |
| Default gateway | `10.0.0.1` |
| Connectivity | 4 packets transmitted, 4 received, 0% packet loss |
| DNS | `nslookup example.com` returned IPv4 and IPv6 records |
| Nmap | Version 7.99 |
| Local scan | Host up; 1,000 TCP ports scanned, all closed |
| Service/version scan | Host up; 1,000 TCP ports scanned, all closed |

DNS resolver observed: `10.244.173.74`. Returned IPv4 addresses: `104.20.23.154` and `172.66.147.243`.

## Commands practised

```bash
ip addr
ip route
ping -c 4 example.com
nslookup example.com
nmap 127.0.0.1
nmap -sV 127.0.0.1
```

## Learning outcomes
Practised IP/interface inspection, gateway identification, connectivity checks, DNS lookup and interpretation of Nmap scan output. The localhost scans showed no open TCP ports in the scanned range.

## Ethical-use note
The documented Nmap scans target only `127.0.0.1` (the local loopback interface). Scan only systems and networks that you own or have explicit permission to test.

## Evidence
Add the final report and sanitized VirtualBox screenshots here after upload. Do not publish credentials, personal data or sensitive target information.
