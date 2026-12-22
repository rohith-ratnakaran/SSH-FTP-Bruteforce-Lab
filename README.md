# SSH-FTP-Bruteforce-Lab
Reconnaissance and credential brute-force lab against Metasploitable using Nmap, Hydra, and Wireshark.
# SSH-FTP Brute Force Lab — Metasploitable (Hydra + Wireshark)

A hands-on lab demonstrating reconnaissance, a credential brute-force attack, and full network-traffic analysis against a deliberately vulnerable target (Metasploitable 2), using Kali Linux, Nmap, Hydra, and Wireshark.

## Summary

- Scanned the target with Nmap to identify open services
- Attempted an SSH brute force with Hydra — blocked by a legacy SSH algorithm mismatch
- Pivoted to FTP, ran Hydra against rockyou.txt, then a custom wordlist
- Recovered valid credentials (`msfadmin` / `msfadmin`) and confirmed access via Wireshark's `230 Login successful` response and a Follow TCP Stream reconstruction
- Tested the same credentials against SSH, illustrating password-reuse risk across services

## Full report

All steps, commands, and 15 annotated screenshots are documented in the full PDF report: `SSH-FTP Brute Force Lab — Metasploitable (Hydra + Wireshark).pdf` and also available as Markdown file (in this repo).

## Tools used

Kali Linux, Nmap, Hydra, Wireshark, Metasploitable 2, VirtualBox (NAT Network)
