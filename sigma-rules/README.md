# Sigma Detection Rules

Five rules, ATT&CK-mapped. Sigma is the portable detection format that SOCs actually use,
so these are written to be portable — not to one SIEM's dialect.

| Rule | Detects | ATT&CK | Tested against |
|---|---|---|---|
| `rule-01-*.yml` | | | |
| `rule-02-*.yml` | | | |
| `rule-03-*.yml` | | | |
| `rule-04-*.yml` | | | |
| `rule-05-*.yml` | | | |

Each rule file is accompanied by notes on:
- the **logsource** it needs and where those logs come from
- the **false positives** it will produce in a real environment, and how to tune it
- the **attack it maps to**, with the technique ID
- **how it was tested** — what I ran, and the output that made it fire
