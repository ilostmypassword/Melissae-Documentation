Contributing
============

This project is open to contributions, and there are several areas of work to be developed. Join the Discord server to get involved:

**Discord**: https://discord.gg/RXWn85cnYm

Roadmap
-------

**Completed:**

- Modbus Industrial Honeypot Module — Complete TCP honeypot with PLC emulation
- React Dashboard Redesign — Modern SPA with React 19, Vite, Tailwind CSS
- Rule-Based Alerting Engine — Declarative YAML rules (MLS001 … MLS052) with MQL queries, severities, schedules and accumulated 0–100 verdicts
- Alerts Page — Grouped/flat views, severity & status filters, bulk acknowledge/resolve
- Sensor Topology — Interactive manager ↔ sensors ↔ modules canvas with persisted layout
- Activity & Attacker Statistics Pages
- Custom FTP Honeypot Image — Debian slim + vsftpd, dropping the third-party ``fauria/vsftpd`` dependency
- GeoIP Attack Map — Interactive world map with ip-api.com enrichment
- Hybrid Deployment — Support for internal, external, and mixed networks
- CVE Module Framework — Dedicated category for vulnerability-specific honeypots
- Telnet Honeypot Module — Standard telnet honeypot with weak credentials
- Interactive Shell
- Critical Events Dashboard — Highlighted alerts for security-critical events
- Distributed Architecture — Manager/sensor model with mTLS-secured communications
- Sensor Health Monitoring — Real-time sensor status polling and dashboard page
- Auto-Enrollment — One-time token based sensor enrollment with embedded PKI
- HTTPS Dashboard — Direct access over TLS (no SSH tunnel needed)
- Remote Sensor Management — Start/stop/restart sensor modules from manager CLI via mTLS
- Dashboard Enhancements — Auto-refresh, date range filter, trend arrows, heatmap, multi-day timeline, top credentials, sortable/paginated tables
- GeoIP Enrichment API — Cached batch IP geolocation with country flags in dashboard
- Security Hardening — Path traversal protection, rate limiting, input validation, SHA-256 hashing, SSRF mitigation, error message sanitization
- v2.7 Release — Rules MLS013 (Telnet brute-force) and MLS014 (MQTT publish / wildcard subscription), four new Inspektor skills, Inspektor setup guide and Briefing card hidden until configured, aggregated Recent alerts on the dashboard home, command palette (Ctrl/⌘+K), view transitions and animated stat counters, upgrade to LangChain 0.3, additional security hardening pass
- v2.8 Release — Agents renamed to sensors; enrollment pinned to the manager's public key; egress firewall and log integrity for the shell honeypots; new ``cve-2021-41773`` decoy (Apache path traversal + CGI command execution, from vulhub) with rules MLS016–MLS018; rule MLS015 (post-compromise Telnet command); MQL fields ``status`` and ``kind``; redesigned dashboard (keyboard-driven alert triage, attacker profiles with shell session replay, extracted IOCs and analyst notes, sensor and period scope); API rate limiting
- v2.17 Release — New ``mysql`` and ``redis`` decoys: real servers behind a relay that records every login and command, filled with the invented data of each sensor's company and made again after each visit, with rules MLS033 to MLS037; the database account of the web decoy's secrets file accepted by MySQL and followed like the bait account; files written by MySQL queries identified; database sessions in the replay, the campaigns and the insights; twice as many persona values, and more details that differ from one sensor to the next (eight web pages, six kinds of secrets file, tools of the MCP decoy on a real database, Modbus device, Next.js version, network addresses); commands recorded inside ``bash``, and recording programs compiled on each sensor so that no file is the same everywhere; no certificate shown on port 8444 except to the manager; review of every detection rule, with fifteen new ones (MLS038 to MLS052: cryptominers, reverse shells, persistence, erased traces, IoT botnets, search for secrets, web attacks, database and MCP abuse), a category that ties each rule to its decoys, exact match in the queries (``field:=value``), and scores that the length of a scan can no longer inflate
- v2.16 Release — Web decoy served by nginx itself, with request bodies recorded, a working sign-in page and one believable secrets file (``.env``, ``.git`` or an MCP configuration) that holds the bait account; files dropped over SSH, SFTP, Telnet and FTP identified by their SHA-256 and attributed only with proof, with campaign links, STIX indicators and search fields ``body``, ``sha256`` and ``file_type``; rules MLS030 to MLS032; invented details of the decoys derived from a secret of each sensor
- v2.15 Release — New ``mcp`` decoy (a fake MCP server that offers tools to AI agents, with invented data) with rules MLS026 and MLS027; a bait account given away by this decoy and accepted by SSH and Telnet, with rule MLS028 and campaigns that link who read it and who used it; rule MLS029 (search for AI tool configuration files); clues that an attacker is an AI agent in its profile, the API and Inspektor; MCP tool calls in the session replay; search fields ``client`` and ``bait``, and a message when a query does not mean what it seems to; safer remote commands and enrollment checks
- v2.14 Release — New ``cve-2025-55182`` decoy (React2Shell: a site that imitates Next.js and runs the attacker's commands in an isolated container) with rules MLS024 and MLS025; no module enabled on a new sensor, so that you choose the decoys yourself; ``enable`` and ``disable`` for several modules at once; binary probes of port scans recorded in a readable form; long commands readable in the search and the attacker profiles
- v2.13 Release — Every command of the shell decoys recorded (sent without a terminal, piped scripts, after ``sh``, repeated or still running at the end of the session); every password of a Telnet brute force; decoys that one client cannot saturate; sensors that keep reading their logs while the manager is unreachable and replace a damaged buffer; sensor commands usable in scripts; broken rules reported in the dashboard without stopping the others; rules that still see the other events during a flood; dashboard pages that refresh by themselves and say what could not be loaded; hardened health checks and enrollment
- v2.12 Release — Username and password capture on SSH, Telnet and FTP, with insights, search and campaign links; notifications to Discord, Slack or JSON; trusted addresses; read-only API with tokens and incremental synchronization; STIX exports with stable identifiers and dates; network operator (AS) of each attacker; current Claude model for Inspektor, with clear messages when Bedrock refuses a request; sensors that keep their logs when their certificate is refused; automated tests and continuous integration; new logo
- v2.11 Release — Five rules for offensive frameworks driven by AI agents (MLS019–MLS023: ARTEX artifacts, out-of-band endpoints, framework tooling, LLM APIs, SQL injection towards command execution); campaigns with a link confidence, a status, the detections and MITRE techniques of their members, an attribution, a shell pace and a history of merges and splits; rule engine that catches up missed runs and late events; undo for alert triage, filters kept in the URL, search refinement, keyboard access and mobile layouts; ``certs renew manager``; memory and process limits on every decoy; self-hosted dashboard fonts; more reliable log parsing
- v2.10 Release — Per-sensor persona against fingerprinting (decoy accounts, hostname, web page, FTP passive ports and logs location drawn on each sensor, ``persona`` command, stock nginx and vsftpd behaviour, no shipped accounts, neutral log paths); MLS001 limited to actual CVE-2026-24061 exploitation, with a one-time cleanup of past alerts; MLS017 raised to critical; readable campaign names; Inspektor page that opens at once when Inspektor is off, with a guided setup; sensor images rebuilt by ``start`` when the code changed
- v2.9 Release — Campaign clustering (attackers linked by shared payloads, scripts and tooling, with a score boost, a Campaigns page, STIX export, a ``campaigns`` CLI command and Inspektor tools); Inspektor on an Amazon Bedrock API key, with a professional tone and a Skills page; FTP module fixes (stable sessions, working uploads, one event per transfer); attacker profile in tabs with one shell session per protocol; UTC timestamps everywhere; MQL exact IP matching; code scanning fixes

**Planned:**

- Improve MQTT log parsing
- New CVE modules
- New modules (SNMP, etc.)
- Adaptive deception (dynamic honeypot responses)
- Rules UI to tune thresholds without redeploying (the catalog is read-only in the dashboard)

How to contribute
-----------------

Read `CONTRIBUTING.md <https://github.com/ilostmypassword/Melissae/blob/main/CONTRIBUTING.md>`_ in the repository before opening a pull request. It covers the project layout, the tests, how to add a honeypot module (container, parser, log integrity) or a detection rule, and the pull request process. Report security vulnerabilities privately, as described in ``SECURITY.md``.

Tests
-----

One command runs all the tests. It only needs Docker, and starts its own temporary database:

.. code-block:: bash

   ./tests/run.sh
   ./tests/run.sh -k MLS008    # a single rule

A new rule needs, in ``tests/rule_events.yml``, an event that triggers it for each decoy of its category, and a close event that does not. The tests also check that its score follows its severity (see :ref:`authoring-rules`). A new module needs a sample log in ``tests/samples/`` and the events it must give in ``tests/expected_events.yml``. Never commit real attacker data: use the documentation addresses (``192.0.2.0/24``, ``198.51.100.0/24``, ``203.0.113.0/24``).

GitHub Actions runs the same tests on every pull request, checks the shell scripts and builds the manager images.

Credits
-------

Thank you to all contributors for helping the project move forward.

- `summoningshells <https://github.com/summoningshells>`_
- `Mlh4040 <https://github.com/Mlh4040>`_
