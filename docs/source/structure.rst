Project Structure
=================

.. code-block:: text

   Melissae/
   ├── manager/                          # Manager server
   │   ├── melissae-manager.sh           # Manager interactive CLI
   │   ├── docker-compose.yml            # Manager stack (Mongo + API + Dashboard [+ Inspektor])
   │   ├── api/                          # Flask REST API
   │   │   ├── api.py
   │   │   └── Dockerfile
   │   ├── dashboard/                    # React dashboard + Nginx
   │   │   ├── conf/                     # Nginx configs (dashboard, mTLS ingestion, rate limits)
   │   │   ├── src/                      # React source (pages, components)
   │   │   ├── public/                   # Static assets
   │   │   ├── Dockerfile
   │   │   └── package.json
   │   ├── scripts/                      # Manager-side cron scripts and shared helpers
   │   │   ├── threatIntel.py            # Runs the rule engine and builds per-IP verdicts
   │   │   ├── campaigns.py              # Links attackers into campaigns
   │   │   ├── rule_engine.py            # YAML rule evaluator
   │   │   ├── mql.py                    # Melissae Query Language parser
   │   │   ├── ip_stats.py               # Per-IP statistics
   │   │   ├── health_poller.py          # Sensor health polling
   │   │   ├── purgeLogs.py              # Non-destructive log/threat cleanup (retention-based)
   │   │   ├── migrations.py             # One-time data migrations, run by threatIntel.py
   │   │   └── melissae_config.py        # Shared configuration
   │   ├── inspektor/                    # Optional AI threat analyst (Amazon Bedrock + LangChain)
   │   │   ├── inspektor.py              # On-demand HTTP service (report + chat)
   │   │   ├── tools.py                  # Read-only MongoDB tools + skill loader
   │   │   ├── skill_catalog.py          # Skill parsing shared with the API (Skills page)
   │   │   ├── prompts/                  # System prompt (framework context + skill index)
   │   │   ├── skills/                   # On-demand skill procedures
   │   │   ├── config.yml
   │   │   └── Dockerfile
   │   └── pki/                          # PKI directory (certificates are gitignored)
   ├── sensor/                           # Sensor
   │   ├── melissae-sensor.sh            # Sensor interactive CLI
   │   ├── melissae-firewall.sh          # Egress firewall of the shell honeypots
   │   ├── docker-compose.yml            # Honeypot containers
   │   ├── persona.py                    # Draws the sensor's decoy identity
   │   └── daemon/                       # Sensor daemon
   │       ├── sensor_daemon.py          # Push daemon (buffer, mTLS, health and command endpoint)
   │       ├── log_parser.py             # Log parsing engine
   │       ├── rekey_state.py            # Keeps the parser offsets when log folders move
   │       ├── config.yml                # Configuration template
   │       └── requirements.txt
   ├── modules/                          # Honeypot module definitions
   │   ├── web/                          # HTTP (Nginx proxy + Apache)
   │   ├── ssh/                          # SSH honeypot
   │   ├── ftp/                          # FTP honeypot (Debian + vsftpd)
   │   ├── modbus/                       # Modbus/ICS honeypot
   │   ├── mqtt/                         # MQTT honeypot (configuration only)
   │   ├── telnet/                       # Telnet honeypot
   │   └── cve/                          # CVE decoys
   │       ├── CVE-2026-24061/           # Telnet authentication bypass
   │       └── CVE-2021-41773/           # Apache path traversal + CGI command execution
   ├── rules/                            # YAML detection rules (MLS001 … MLS018)
   └── README.md

Created at runtime on a sensor (not in the repository): ``sensor/config/config.yml``, ``sensor/certs/`` (sensor certificate and key), ``sensor/.env`` (the persona, mode 600), ``sensor/persona/web/`` (the page served by the web module), ``sensor/logs`` (a link to the persona's ``LOGS_ROOT``, which holds the raw honeypot logs: one folder per module, ``telnetd/`` and ``httpd/`` for the CVE decoys) and ``sensor/data/`` (SQLite buffer and parser state).
