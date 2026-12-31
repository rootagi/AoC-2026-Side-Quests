# Advent of Cyber 2026 Side Quest Write-ups

A consolidated index of my **TryHackMe Advent of Cyber 2026** side quest write-ups.

Explore the interactive alpine summit at **[rootagi.vercel.app/writings/summit](https://rootagi.vercel.app/writings/summit)**, or browse all writings at **[rootagi.vercel.app/writings](https://rootagi.vercel.app/writings)**.

> **Note:** Full write-ups and visuals are hosted directly on my portfolio website. This repository serves as the index only.

---

## Index

| Quest | Challenge | Topic | Read time | Online Write-up |
| --- | --- | --- | --- | --- |
| SQ1 | **The Unwinnable Game** | Boot 2 Root | 3 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq1-the-unwinnable-game) |
| SQ2 | **Box Office** | File Forensics | 2 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq2-box-office) |
| SQ3 | **Doctor's Orders** | Boot 2 Root / DICOM | 10 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq3-doctors-orders) |
| SQ4 | **Next On The List** | Windows Privilege Escalation | 4 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq4-next-on-the-list) |
| SQ5 | **Silent Night** | Forensics & Reverse Engineering | 4 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq5-silent-night) |
| SQ6 | **The Matryoshka** | Boot 2 Root & Nesting | 11 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq6-the-matryoshka) |
| SQ7 | **Peak 404 Summit Not Found** | Boot 2 Root | 26 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq7-peak-404-summit-not-found) |
| SQ8 | **The Stream** | AI & Cloud | 6 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq8-the-stream) |
| SQ9 | **Trouble at Cypher Creek** | Web, WAF & CAN Bus | 12 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq9-trouble-at-cypher-creek) |
| SQ10 | **The Scaling of Mt. Ransummit** | Network Pivoting | 21 min | [Read on Web](https://rootagi.vercel.app/writings/summit/sq10-the-scaling-of-mt-ransummit) |

---

## Descriptions

### [The Unwinnable Game (SQ1)](https://rootagi.vercel.app/writings/summit/sq1-the-unwinnable-game)
- **Topic:** Boot 2 Root · **Read time:** 3 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Boot 2 Root`, `Command Injection`, `Privilege Escalation`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq1-the-unwinnable-game) · [TryHackMe Room](https://tryhackme.com/room/sq1-the-unwinnable-game-se4d)

Forging a signed game score, exploiting command injection in `/api/recover`, pivoting from relay to operator via notes and deterministic credentials, and escalating to root through the maintenance runner.

---

### [Box Office (SQ2)](https://rootagi.vercel.app/writings/summit/sq2-box-office)
- **Topic:** File Forensics · **Read time:** 2 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Forensics`, `MP4`, `ELF Polyglot`, `BFS`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq2-box-office) · [TryHackMe Room](https://tryhackme.com/room/sq2-box-office-4npjbgdt)

Inspecting MP4 free boxes in `yeti_message.mp4` to uncover a hidden executable, patching it into a runnable ELF polyglot, and solving the embedded Sokoban game with BFS to recover the flag.

---

### [Doctor's Orders (SQ3)](https://rootagi.vercel.app/writings/summit/sq3-doctors-orders)
- **Topic:** Boot 2 Root / DICOM · **Read time:** 10 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `OSINT`, `Web Exploitation`, `DICOM`, `Privilege Escalation`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq3-doctors-orders) · [TryHackMe Room](https://tryhackme.com/room/sq3-doctors-orders-4dtbmvsp)

Investigating Cypher Creek's community portal via OSINT to discover the County PACS Called AE title, querying DICOM for a foothold, and escalating to root through tar wildcard injection.

---

### [Next On The List (SQ4)](https://rootagi.vercel.app/writings/summit/sq4-next-on-the-list)
- **Topic:** Windows Privilege Escalation · **Read time:** 4 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Windows`, `Boot 2 Root`, `Reverse Engineering`, `Handle Inheritance`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq4-next-on-the-list) · [TryHackMe Room](https://tryhackme.com/room/sq4-hand-me-down-t18)

Recovering a monitoring agent licence key from a readable crash dump, reversing `TimberlineHealthExt.dll`, triggering the debug gate, and duplicating a leaked SYSTEM handle to escalate to `NT AUTHORITY\SYSTEM`.

---

### [Silent Night (SQ5)](https://rootagi.vercel.app/writings/summit/sq5-silent-night)
- **Topic:** Forensics & Reverse Engineering · **Read time:** 4 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Forensics`, `Volatility`, `Ghidra`, `TLS`, `RSA`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq5-silent-night) · [TryHackMe Room](https://tryhackme.com/room/sq5-silent-night-h2rt6drm)

Analyzing a Windows memory dump and packet capture to find a sideloaded `version.dll`, reversing its token XOR routine in Ghidra, factoring a 1024-bit RSA certificate to decrypt TLS traffic, and recovering the RC4-encrypted flag.

---

### [The Matryoshka (SQ6)](https://rootagi.vercel.app/writings/summit/sq6-the-matryoshka)
- **Topic:** Boot 2 Root & Nesting · **Read time:** 11 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Boot 2 Root`, `Containers`, `Escape`, `SSTI`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq6-the-matryoshka) · [TryHackMe Room](https://tryhackme.com/room/sq6-the-matryoshka-h34s)

Working inward through a nested container host past decoys, template injection, confined shells, mounts, and CI pipeline configurations to defeat every layer of confinement.

---

### [Peak 404 Summit Not Found (SQ7)](https://rootagi.vercel.app/writings/summit/sq7-peak-404-summit-not-found)
- **Topic:** Boot 2 Root · **Read time:** 26 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Boot 2 Root`, `SQLi`, `Race Condition`, `Privilege Escalation`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq7-peak-404-summit-not-found) · [TryHackMe Room](https://tryhackme.com/room/sq7-peak404-hb8ahdfo)

Climbing both the RED and BLUE paths of Summit Station, obtaining permits, clearing both camps via blind SQLi and service exploitation, racing `maintctl` for engineer access, and unlocking the Key Lock.

---

### [The Stream (SQ8)](https://rootagi.vercel.app/writings/summit/sq8-the-stream)
- **Topic:** AI & Cloud · **Read time:** 6 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `AI`, `Cloud`, `OIDC`, `Privilege Escalation`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq8-the-stream) · [TryHackMe Room](https://tryhackme.com/room/sq8-the-stream-z3rx)

Climbing the data flow from Cypher Creek to the summit by extracting secrets from an AI maintainer, abusing decommissioned cloud resources and preview deploy tokens, and crossing legacy trust boundaries.

---

### [Trouble at Cypher Creek (SQ9)](https://rootagi.vercel.app/writings/summit/sq9-trouble-at-cypher-creek)
- **Topic:** Web, WAF & CAN Bus · **Read time:** 12 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Web Exploitation`, `SQLi`, `LD_PRELOAD`, `WAF Bypass`, `CAN Bus`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq9-trouble-at-cypher-creek) · [TryHackMe Room](https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw)

Bypassing PeakBoard authentication and filters to achieve root via `LD_PRELOAD`, slipping JSON payloads past the Nginx WAF gate into the Creek Fleet Registry, and dumping ECU memory over CAN-over-TCP/UDS.

---

### [The Scaling of Mt. Ransummit (SQ10)](https://rootagi.vercel.app/writings/summit/sq10-the-scaling-of-mt-ransummit)
- **Topic:** Network Pivoting · **Read time:** 21 min
- **Tags:** `Advent of Cyber`, `Side Quest`, `Network`, `Active Directory`, `Pivoting`, `LFI`
- **Links:** [Online Write-up](https://rootagi.vercel.app/writings/summit/sq10-the-scaling-of-mt-ransummit) · [TryHackMe Room](https://tryhackme.com/room/sq10-the-scaling-of-mt-ransummit-3d4r)

Traversing a multi-segment enterprise network from `stream-web` and `stream-broker` through `creek-gw`, `CREEK-FS`, `DC-CREEK`, `DC-CYPHER`, and `SUMMIT-DC` to reclaim the five wallet key fragments and open the Creek Wallet vault.

---
