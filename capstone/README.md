# Mini-SOC Capstone

My own small SOC, built from scratch, that generates its own attacks and catches them.

## Architecture

```
  Windows 11 (Sysmon)  ──┐
                          ├──►  Wazuh / Elastic  ──►  5 detection rules  ──►  Dashboard
  Ubuntu Server      ──┘                                    │
                                                               └──►  Detection timeline
```

## Contents

- `architecture.md` — the design, in detail
- `screenshots/` — dashboard, rule firing, and the simulated attack timeline
- the **detection timeline**: what I ran, what fired, and how long it took to fire

## The simulated attacks

| Attack | Technique | Rule that caught it | Time to alert |
|---|---|---|---|
| SSH brute force | T1110 | | |
| Webshell drop | T1505.003 | | |
| Scheduled-task persistence | T1053.005 | | |
| Suspicious PowerShell | T1059.001 | | |

> **This is the single most employable artefact in the repository.** A SOC job description
> almost always says "experience with a SIEM and detection engineering" — this is the
> concrete answer to that line, with screenshots.
