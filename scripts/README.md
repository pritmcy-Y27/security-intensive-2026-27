# Python for Security

Tools I wrote, not tools I copied. Each script has a docstring saying what it does,
what problem it solves **for a SOC analyst**, and how to run it.

| Script | What it does |
|---|---|
| `scanner.py` | TCP/UDP port scanner built on `socket` + `threading`. |
| `http_parser.py` | Raw HTTP request/response parser. |
| `scraper.py` | Web scraper with `requests` + `BeautifulSoup`. |
| `nmap_parser.py` | Runs `nmap` via `subprocess` and parses its XML output. |
| `log_parser.py` | Reads `/var/log/auth.log` and flags brute-force bursts. |

**Note:** this Python is *tooling*. It is deliberately separate from my DSA Python — two
different mental modes, and mixing them makes both shallower.
