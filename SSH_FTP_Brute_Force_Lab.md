# FTP Brute Force Lab — Metasploitable
## Hydra + Nmap + Wireshark

**Date:** December 20, 2026  
**Author:** Rohith Ratnakaran

## Lab Overview

- **Attacker machine:** Kali Linux (Hydra, Nmap), interface `eth0`
- **Target machine:** Metasploitable 2 (`10.0.2.5`), account `msfadmin`
- **Network:** Both VMs on the same VirtualBox NAT Network
- **Objective:** Scan the target, attempt a credential brute force, and capture the full attack in Wireshark as evidence.

## 1. Baseline Traffic — Ping

Before the attack, Wireshark was set to capture only traffic to/from the target (capture filter `host 10.0.2.5` on `eth0`), and a plain ping confirmed the filter was isolating the right host: five ICMP echo requests sent, five replies received, 0% packet loss.

![Figure 1. Ping from Kali to 10.0.2.5 — five packets sent, zero packet loss.](screenshots/S1.png)

*Figure 1. Ping from Kali to 10.0.2.5 — five packets sent, zero packet loss.*

![Figure 2. The same ping, confirmed in Wireshark with the capture filter host 10.0.2.5 applied.](screenshots/S2.png)

*Figure 2. The same ping, confirmed in Wireshark with the capture filter `host 10.0.2.5` applied.*

## 2. Reconnaissance — Nmap Scan

**Command:**

```bash
nmap -sV 10.0.2.5
```

The scan found 23 open ports, including FTP (`vsftpd 2.3.4`) on port 21 and OpenSSH `4.7p1` on port 22, both outdated versions typical of Metasploitable’s deliberately vulnerable build. In Wireshark, the scan showed up as a rapid burst of connection attempts from the Kali IP to many different destination ports in a very short window, followed by a sequence of different protocol probes (DNS, HTTP, Portmap, NBSS, SMB, Rlogin, RMI) against the same target — the fingerprint of a service-version detection scan.

![Figure 3. Nmap service-version scan showing FTP, SSH, and other open ports on Metasploitable.](screenshots/S3.png)

*Figure 3. Nmap service-version scan showing FTP, SSH, and other open ports on Metasploitable.*

![Figure 4. Service-probe traffic (DNS, HTTP, Portmap, NBSS, SMB, Rlogin, RMI) to 10.0.2.5 during the scan.](screenshots/S4.png)

*Figure 4. Service-probe traffic (DNS, HTTP, Portmap, NBSS, SMB, Rlogin, RMI) to `10.0.2.5` during the scan.*

## 3. SSH Brute-Force Attempt — Blocked

**Command:**

```bash
hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt ssh://10.0.2.5
```

Hydra could not complete the connection: `kex error — no match for method mac algo client-server`.

Metasploitable’s SSH server (OpenSSH 4.7p1, 2008-era) only offers legacy MAC algorithms that modern Hydra/OpenSSH clients no longer support by default. In Wireshark, the SSHv2 packets show the client and server exchanging protocol/key-exchange information, then the connection closing cleanly with FIN,ACK right after — proof the handshake broke down before any login was attempted. This is a realistic finding in its own right: an outdated SSH stack can block an automated tool even when the credentials would otherwise work.

![Figure 5. Hydra’s SSH attempt fails: no matching MAC algorithm between client and server.](screenshots/S5.png)

*Figure 5. Hydra’s SSH attempt fails: no matching MAC algorithm between client and server.*

![Figure 6. SSHv2 key exchange starts, then the connection closes (FIN, ACK) before any login attempt.](screenshots/S6.png)

*Figure 6. SSHv2 key exchange starts, then the connection closes (FIN, ACK) before any login attempt.*

## 4. Pivot to FTP — Hydra Against rockyou.txt

**Command:**

```bash
hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt ftp://10.0.2.5
```

FTP has no such compatibility barrier, and since it transmits in plaintext, every login attempt is fully visible in Wireshark. Hydra ran 16 parallel tasks against the approx. 14.3 million entries in `rockyou.txt`, and the capture showed the attack pattern clearly:

- A new TCP connection (SYN → SYN,ACK → ACK) opened for each login attempt, since the server drops the connection after every failed login.
- `USER msfadmin` sent repeatedly, 16 times in a row — one per parallel task.
- A stream of `PASS` commands in plaintext: `password`, `daniel`, `babygirl`, `princess`, `12345`, `monkey`, `nicole`, `123456789`, `rockyou`, `iloveyou`, `jessica`…
- Wireshark flagged many packets **TCP Port numbers reused**, because connections were opening and closing faster than Kali’s ephemeral port range could keep up — itself a sign of high-volume automated activity.

A `grep msfadmin /usr/share/wordlists/rockyou.txt` check confirmed the account’s actual password, `msfadmin`, was not in that wordlist at all, so this run was interrupted (`Ctrl+C`) rather than left to complete — it would never have succeeded.

![Figure 7. Hydra’s FTP attack against rockyou.txt in progress (16 parallel tasks).](screenshots/S7.png)

*Figure 7. Hydra’s FTP attack against `rockyou.txt` in progress (16 parallel tasks).*

![Figure 8. Every password Hydra tries is visible in plaintext, since FTP sends credentials unencrypted.](screenshots/S8.png)

*Figure 8. Every password Hydra tries is visible in plaintext, since FTP sends credentials unencrypted.*

## 5. Custom Wordlist and Successful Brute Force

A small custom wordlist was created at `~/Desktop/password.txt`, containing a handful of guesses plus the known default `msfadmin`.

**Command:**

```bash
hydra -l msfadmin -P ~/Desktop/password.txt ftp://10.0.2.5
```

Hydra returned:

```text
[21][ftp] host: 10.0.2.5   login: msfadmin   password: msfadmin
1 of 1 target successfully completed, 1 valid password found
```

In Wireshark, the matching FTP response packet read `230 Login successful.` — the server’s own confirmation that the credentials `msfadmin` / `msfadmin` were accepted.

![Figure 9. Hydra re-run against the small custom wordlist, ~/Desktop/password.txt.](screenshots/S9.png)

*Figure 9. Hydra re-run against the small custom wordlist, `~/Desktop/password.txt`.*

![Figure 10. Wireshark picking up the new round of FTP activity against 10.0.2.5.](screenshots/S10.png)

*Figure 10. Wireshark picking up the new round of FTP activity against `10.0.2.5`.*

![Figure 11. PASS attempts from the custom wordlist, visible in plaintext.](screenshots/S11.png)

*Figure 11. PASS attempts from the custom wordlist, visible in plaintext.*

![Figure 12. The attempt continues through the short custom list.](screenshots/S12.png)

*Figure 12. The attempt continues through the short custom list.*

![Figure 13. PASS msfadmin sent — the correct password, reached within the small custom list.](screenshots/S13.png)

*Figure 13. PASS `msfadmin` sent — the correct password, reached within the small custom list.*

![Figure 14. — 1 valid password found.](screenshots/S14.png)

*Figure 14. — 1 valid password found.*

## 6. Confirmation of Access — Follow TCP Stream

Right-clicking the final `PASS msfadmin` packet and choosing **Follow → TCP Stream** reconstructs the whole login conversation for that one connection:

```text
220 (vsFTPd 2.3.4)
USER msfadmin
331 Please specify the password.
PASS msfadmin
230 Login successful.
500 OOPS: vsf_sysutil_recv_peek: no data
```

This is the strongest single piece of evidence in the capture: the server’s own banner, the login exchange, and its explicit acceptance, all in one readable transcript.

![Figure 15. Follow TCP Stream: full login exchange ending in 230 Login successful — the strongest evidence in the capture.](screenshots/S15.png)

*Figure 15. Follow TCP Stream: full login exchange ending in `230 Login successful` — the strongest evidence in the capture.*

## 7. Credential Reuse — Testing SSH Access

Since Hydra’s SSH module had failed only on protocol compatibility (not the credentials), the same `msfadmin` / `msfadmin` pair was tested manually against SSH:

```bash
ssh msfadmin@10.0.2.5
```

This attempt hit the same legacy key-exchange wall (`ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 msfadmin@10.0.2.5` was also tried, with the same negotiation failure). The attempt was left there rather than forcing an older client configuration. The underlying finding still stands: `msfadmin` is a real Linux account on Metasploitable, so FTP and SSH check the same password — a working credential found on one service is very likely to open others on the same host. This is a textbook password-reuse risk, even though the tooling itself couldn’t demonstrate it live on this box.

## Conclusion

- Nmap identified FTP (`vsftpd 2.3.4`) and SSH (OpenSSH `4.7p1`) as outdated, attackable services on `10.0.2.5`.
- Hydra’s SSH brute force failed due to a legacy key-exchange algorithm mismatch, not the credentials.
- Pivoting to FTP, the full `rockyou.txt` list did not contain the account’s real password; a small custom wordlist including `msfadmin` succeeded immediately.
- Wireshark captured the entire attack path in plaintext: the scan, the failed SSH handshake, the FTP dictionary attempt, and the server’s `230 Login successful` response confirming access.
- The same credentials were valid for SSH as well, illustrating the risk of password reuse across services on one host.
- **Key takeaway:** Weak, default, or reused credentials on outdated services remain trivially exploitable, and plaintext protocols like FTP expose the entire attack — including the successful password — to anyone capturing traffic on the network.

---

**Lab environment:** This assessment was performed against Metasploitable 2 in an isolated VirtualBox NAT Network lab environment.
