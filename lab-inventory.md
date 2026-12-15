# Lab Inventory

> Fill this in on D0 and update it whenever a VM changes. It is the first thing you (or a
> recruiter) look at to understand how seriously you take isolation.

## Topology

```
        ┌──────────────────────────────────────────┐
        │  Host-only adapter  (e.g. 192.168.56.0/24) │
        │                                          │
        │   ┌────────────┐   ┌───────────────┐     │
        │   │  Kali      │   │ Ubuntu Server │     │
        │   │  .56.10    │   │ .56.20        │     │
        │   └────────────┘   └───────────────┘     │
        │                                          │
        │   ┌────────────┐   ┌───────────────┐     │
        │   │  Win 11    │   │  SIEM         │     │
        │   │  .56.30    │   │ .56.40 (from  │     │
        │   │  (+Sysmon) │   │  P12)         │     │
        │   └────────────┘   └───────────────┘     │
        └──────────────────────────────────────────┘
                    ✗ NO bridge to home Wi-Fi
```

| VM | OS | vCPU | RAM | IP (host-only) | Snapshot name | Purpose |
|---|---|---|---|---|---|---|
| Kali | Kali Linux | 2 | 4 GB | | `kali-base` | attacker box |
| Ubuntu | Ubuntu 24.04 Server | 2 | 2 GB | | `ubuntu-base` | Bandit, target Linux |
| Windows | Windows 11 Eval | 2 | 4 GB | | | HTB Windows targets, Sysmon source |
| SIEM | Ubuntu + Wazuh/Elastic | 2 | 4 GB | | | from P12 |

## Tool verification (tick only what actually runs)

| Tool | Works | Version | Notes |
|---|---|---|---|
| nmap | [ ] | | |
| wireshark | [ ] | | |
| burpsuite | [ ] | | |
| gobuster | [ ] | | |
| ffuf | [ ] | | |
| nikto | [ ] | | |
| nc / ncat | [ ] | | |
| socat | [ ] | | |
| john | [ ] | | |
| hashcat | [ ] | | |
| searchsploit | [ ] | | |
| python3 + pipx | [ ] | | |
| sqlmap | [ ] | | |
| curl / wget | [ ] | | |
| jq | [ ] | | |
| tmux | [ ] | | |

## Isolation check (do this once, then re-verify if anything breaks)

- [ ] Kali shows only the host-only adapter + loopback — **no** NAT/bridge adapter
- [ ] `ip addr` on every VM lists only `192.168.56.x` and `lo`
- [ ] The host's Wi-Fi subnet is **not** routable from any VM
- [ ] Windows Firewall does not expose the SIEM to the host's real network

## Snapshots

| When | Snapshot | Why |
|---|---|---|
| D0 end | `*-base` | reset in 30 seconds, not an evening |
| after each machine | `*-post-machine-N` | re-run a technique without rebuilding |
| before a risky change | `*-pre-fix` | |

## Accounts created (D0)

| Platform | Username | 2FA | Notes |
|---|---|---|---|
| GitHub | | | the repo lives here |
| TryHackMe | | | |
| Hack The Box | | | + HTB Academy |
| OverTheWire | | | Bandit + Natas |
| PortSwigger Academy | | | web security labs |
| CyberDefenders | | | blue-team exercises |
| picoCTF | | | |
| LinkedIn | | | |

> **Never** put credentials in this file. Store them in a password manager, not in git.
