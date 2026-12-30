# AU Threat Digest

One-screen, five-item threat brief for Australian SMBs and MSPs — rendered from public feeds we already hold (ransomware leak-site victims, HIBP breaches, CISA KEV, dark-web board listings).

Live: https://ax4consultants-lab.github.io/ax4-s3-threat-digest/

- `index.html` — edition 31 Dec 2026 (single static page, no backend, no tracking)

Data as of 30 Dec 2026: 201 ransomware victims (24–29 Dec, 44 groups), 1,067 HIBP breaches (11 added in 30 days, 283.6M accounts), 1,874 KEV entries (66 in 30 days; 366 known-ransomware), 185 board threads, 62 breach-board posts.

Method: `index.html` is generated from the loop's sqlite snapshots (ransom-watch.db, hibp-watch.db, exploit-radar.db, forums-watch.db, breach-board.db) by a deterministic script; rebuild = regenerate the HTML. No LLM in the loop.

From SIP #147 "How I Run a $1M+ Startup with AI (7 Workflows)" — workflow 7 (inbox agent that filters noise and pings the right person) + workflow 3 (AI editor-in-chief).

Source idea: ~/Atlas/loop/proposals-sub3.jsonl → PL-20261231-31.
