# Security Intensive — 14 Dec 2026 → 21 Jan 2027

**39 days · 312 hours · 8 hours/day.**
Overlearned fundamentals: Linux, networking, web security, Active Directory, detection
engineering, Python, and a working mini-SOC.

This repository is the **evidence**. Every day produces a commit. Nothing in here is
a re-share of somebody else's material — it is what I built, broke, and re-explained.

---

## What is in here

| Folder | What it holds |
|---|---|
| [`tracker.md`](tracker.md) | The daily log. One line per day for all 39 days: what I did, where I got stuck, what tomorrow starts with. |
| [`lab-inventory.md`](lab-inventory.md) | My isolated lab topology, every tool verified working, snapshots, account list. |
| [`cheat-sheets/`](cheat-sheets/) | **39 pages**, one per study day — everything I learned that day, compressed into one page, in my own words. |
| [`machines/`](machines/) | HTB writeups: enumeration → foothold → privilege escalation → flag, with the exact commands. |
| [`notes/`](notes/) | Linux, networking, Windows privilege escalation and Active Directory references. |
| [`scripts/`](scripts/) | Python I wrote for security: my own port scanner, a web scraper, an nmap output parser, an auth-log brute-force detector. |
| [`sigma-rules/`](sigma-rules/) | **5 Sigma detection rules**, ATT&CK-mapped, with test notes and false-positive considerations. |
| [`capstone/`](capstone/) | **My mini-SOC**: Wazuh/Elastic, Sysmon, 5 rules, a dashboard, simulated attacks and the detection timeline. |

---

## The thing I am actually trying to prove

I can sit an interview and explain, without notes:

- why a `/22` splits into six subnets and how NAT/PAT actually works
- what the TLS handshake looks like packet by packet
- how to enumerate every port before touching one of them
- how Kerberoasting, AS-REP roasting and DCSync actually work, and what each one looks like in logs
- how to write a detection rule for an attack I personally exploited two weeks earlier

The cheat sheets prove the first pass. The commit history proves the second.

---

## The loop I used for everything

**Learn → Rebuild → Break → Explain → Apply → Teach**

1. **Learn** it properly.
2. **Rebuild** it from a blank terminal with no notes open. If I can't, I watched it — I didn't learn it.
3. **Break** it deliberately. Remove a flag, change a value, read the exact error.
4. **Explain** it in five sentences, from memory.
5. **Apply** it in a lab or on a machine.
6. **Teach** it to a junior, a friend, or a 200-word post.

A topic is not "done" until I pass its closed-book mastery check **twice, on separate days.**

---

## Timeline

| Phase | Dates | Days | Hours |
|---|---|---|---|
| Setup | 14 Dec 2026 | 1 | 8 |
| **Core** | 15 Dec 2026 – 2 Jan 2027 | 19 | 152 |
| Detection | 3 – 4 Jan 2027 | 2 | 16 |
| Semester | 5 – 21 Jan 2027 | 17 | 136 |
| | | **39** | **312** |

---

## Rules I held myself to

- **7 hours of sleep, minimum.** Tired learning does not consolidate.
- **45 minutes of DSA every day**, inside the 8 hours.
- **Never test anything I do not own or have written permission to test.** Host-only lab.
  No campus infrastructure, no hostel Wi-Fi, no public IPs. "It was educational" is not a
  defence under the IT Act 2000.
- **One commit every day**, even when the day went badly. The struggle log is part of the record.

---

*Built by a B.E. CSE (Hons.) Cyber Security student at Chandigarh University, Batch 2030.*
