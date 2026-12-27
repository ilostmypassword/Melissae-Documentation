Scoring & Alerting
==================

Melissae scores attackers with a **rule-based alerting engine**. Detection logic lives in declarative YAML rules under ``rules/``, and each observed IP's verdict is computed by summing, for every matching rule, the **score of the rule plus a bonus on the number of alerts emitted by that rule** over a rolling 90-day window, capped at 100. The bonus grows slowly, and it stops at 15 points for ``low`` and ``medium`` rules: a scan that obtained nothing does not look like a break-in because it was repeated a thousand times.

Scale & Verdicts
-----------------

Scores use a **0–100 scale**:

.. list-table::
   :header-rows: 1
   :widths: 15 20 65

   * - Range
     - Verdict
     - Description
   * - 0–29
     - Benign
     - Observed in the logs but never matched a rule, or matched only low-value signals (passive scans, single connections). Includes a dedicated ``passive: true`` flag on IPs that were seen but never triggered any detection.
   * - 30–69
     - Suspicious
     - Active scanning, failed auth, reconnaissance
   * - 70–100
     - Malicious
     - Compromise, post-exploitation, ICS tampering, confirmed CVE exploitation

Rule Format
-----------

Each rule is a YAML file under ``rules/`` (one file per rule, named ``MLSxxx.yml``):

.. code-block:: yaml

   id: MLS008
   name: SSH brute-force attempt
   description: >
     Several SSH login failures from the same IP within 5 minutes. Indicates
     credential stuffing or brute force, even when it is slowed down.
   category: [ssh]
   severity: high
   enabled: true
   schedule: "*/1 * * * *"
   lookback: 5m
   mql: 'protocol:ssh AND action:"Login failed" AND NOT kind:command'
   group_by: ip
   threshold: 3
   score: 35
   tags: [brute-force, credential-access]
   mitre: [T1110]

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Field
     - Meaning
   * - ``id``
     - Stable rule identifier (e.g. ``MLS008``).
   * - ``name`` / ``description``
     - Human-readable label and longer explanation surfaced in the dashboard.
   * - ``category``
     - Decoys that the rule watches, by module name: ``[ssh]``, ``[mysql, redis]``. The dashboard shows them and filters on them (see :ref:`rules-by-decoy`). This field only describes the rule: what it matches depends on ``mql`` alone.
   * - ``severity``
     - One of ``low``, ``medium``, ``high``, ``critical``. Drives UI styling and filtering, and limits the bonus described in :ref:`how-scoring-works`.
   * - ``enabled``
     - Boolean; disabled rules are loaded but never evaluated. ``no``, ``off`` and quoted values (``"false"``) work too.
   * - ``schedule``
     - Cron expression controlling how often the rule is re-evaluated by ``rule_engine.py``. Sunday is ``0`` or ``7``.
   * - ``lookback``
     - Time window scanned at each run (``s`` / ``m`` / ``h`` / ``d`` suffixes).
   * - ``mql``
     - Detection query in :ref:`Melissae Query Language <mql>` (the same DSL as the dashboard search bar).
   * - ``group_by``
     - Aggregation key (typically ``ip``).
   * - ``threshold``
     - Minimum number of matching events required to emit an alert. They must all fall within one ``lookback`` window.
   * - ``score``
     - Points contributed to the per-IP verdict when the rule fires. It follows the severity (see :ref:`authoring-rules`).
   * - ``tags`` / ``mitre``
     - Free-form tags and MITRE ATT&CK technique IDs for classification.

Only ``id`` and ``mql`` are required. A missing or invalid ``severity``, ``lookback``, ``threshold`` or ``score`` is replaced by its default (``medium``, ``5m``, ``1`` and ``10``). ``lookback`` is limited to 3650 days and ``score`` to 100. A rule without ``category`` works too: the dashboard shows a dash.

Built-in Rules
--------------

Fifty-two rules ship with v2.17. For the ones that watch a given decoy, see :ref:`rules-by-decoy`.

.. list-table::
   :header-rows: 1
   :widths: 10 40 12 8 30

   * - ID
     - Detection
     - Severity
     - Score
     - Notes
   * - MLS001
     - Telnet CVE-2026-24061 authentication bypass (``cve:CVE-2026-24061 AND (kind:command OR action:"Root login successful")``)
     - critical
     - 85
     - Passwordless root login or command in the root shell. Failed guesses on the decoy are a brute force (MLS013)
   * - MLS002
     - FTP brute-force (``protocol:ftp AND action:"Login failed"``)
     - high
     - 35
     - ≥5 failures / 5 min
   * - MLS003
     - Malicious FTP file activity (``PUT``, ``GET``, ``DELETE``, ``RENAME``, ``MKDIR``, ``RMDIR``, ``SITE``)
     - critical
     - 70
     - Hands-on activity after login, refused attempts included. Listing a folder is left out
   * - MLS004
     - Successful FTP login
     - critical
     - 70
     - Any success on the honeypot
   * - MLS005
     - HTTP request burst / web scanning
     - low
     - 5
     - ≥15 requests / 3 min. The static files that the site really has, the commands and the sign-in attempts are not counted
   * - MLS006
     - HTTP probing of sensitive paths (``/wp-admin``, ``/.git``, ``/.env``, ``/actuator``…) or of products known for their flaws (routers, VPN gateways, PHPUnit, Solr, Docker, Exchange…)
     - medium
     - 15
     - ≥3 hits / 3 min
   * - MLS007
     - Modbus write operation (ICS tampering)
     - high
     - 45
     - Any write request, including the functions 21, 22 and 23, which the decoy does not answer
   * - MLS008
     - SSH brute-force (``protocol:ssh AND action:"Login failed" AND NOT kind:command``)
     - high
     - 35
     - ≥3 failures / 5 min
   * - MLS009
     - Post-compromise SSH command (``wget``, ``curl``, ``chmod``, ``uname``, ``/etc/passwd``…)
     - critical
     - 70
     - Reconnaissance or download, by hand or by a bot. What often comes next has its own rules (MLS038 to MLS044)
   * - MLS010
     - Successful SSH login
     - critical
     - 70
     - Any success on the honeypot
   * - MLS011
     - Successful Telnet login
     - critical
     - 70
     - Deprecated protocol, IoT-botnet signal. The root login of the ``cve-2026-24061`` decoy is left to MLS001
   * - MLS012
     - Nmap scan
     - low
     - 5
     - Nmap named in a username, an HTTP path or a user agent, on any protocol. It says which tool is used, not that an attack succeeded
   * - MLS013
     - Telnet brute-force
     - high
     - 35
     - ≥5 failures / 5 min, IoT-botnet signal
   * - MLS014
     - MQTT publish or wildcard subscription
     - high
     - 40
     - Message tampering or topic enumeration. The status of the broker (``$SYS``) is left out
   * - MLS015
     - Post-compromise Telnet command (same list as MLS009)
     - critical
     - 70
     - Reconnaissance or download, typical of IoT botnets
   * - MLS016
     - Apache path traversal attempt (CVE-2021-41773 / CVE-2021-42013)
     - high
     - 50
     - Any traversal request to the decoy
   * - MLS017
     - Apache path traversal file disclosure (status 200 outside ``/cgi-bin/``)
     - critical
     - 70
     - The traversal returned a file: the attacker read data off the host, so the IP is malicious on its own
   * - MLS018
     - Command execution through Apache CGI traversal (a command tagged CVE-2021-41773 or CVE-2021-42013)
     - critical
     - 85
     - Remote code execution on the decoy
   * - MLS019
     - ARTEX artifact (``artex-probe`` files, ``ArtexProbe`` accounts, ``artx5v`` folder, or ``artex`` in a command, an HTTP path, a user agent or a username)
     - critical
     - 85
     - Names left by the ARTEX offensive framework on its targets
   * - MLS020
     - Out-of-band callback or exfiltration endpoint (``webhook.site``, interactsh and ``oast`` hosts, Burp Collaborator, DNS loggers, request bins)
     - high
     - 50
     - Blind injection tests and data sent out, in a command or a web request
   * - MLS021
     - Offensive framework tooling dropped (AdaptixC2, vshell, Sliver, Linux beacons, fscan, GodPotato, Chisel, Ligolo, frp, Stowaway)
     - critical
     - 85
     - In a command, or in the name of a dropped file. A foothold or a pivot is being set up
   * - MLS022
     - LLM API reached from a honeypot shell (DeepSeek, Zhipu, xAI, Anthropic, OpenAI, Gemini, OpenRouter, ``xcai.pro``)
     - high
     - 50
     - Stolen key being checked, or AI agent running from the compromised host
   * - MLS023
     - SQL injection towards command execution (``general_log``, ``OUTFILE``, ``DUMPFILE``, ``xp_cmdshell``, ``sys_exec``, ``sys_eval``, ``WAITFOR``)
     - high
     - 45
     - Web request only, in its address or its body
   * - MLS024
     - React2Shell exploitation attempt (CVE-2025-55182)
     - high
     - 50
     - Any request that carries the exploit, including scanners that only check for the flaw
   * - MLS025
     - Command execution through React2Shell (``cve:CVE-2025-55182 AND kind:command``)
     - critical
     - 85
     - The request carries a system command or server-side JavaScript
   * - MLS026
     - MCP server discovery (handshake, or list of the tools, resources or prompts)
     - low
     - 10
     - Internet census services do it all day: it says little about the intent
   * - MLS027
     - MCP tool called (``protocol:mcp AND kind:command``)
     - high
     - 50
     - The client queried the database or read a file of the :ref:`MCP decoy <mcp-decoy>`
   * - MLS028
     - Bait account used (``kind:bait``)
     - critical
     - 90
     - Login attempt, accepted or not, with an account that only the web and MCP decoys give away, or MySQL login with the database account of the :ref:`secrets file <web-lure>` (see :ref:`bait-account`)
   * - MLS029
     - Search for AI tool configuration files (``mcp.json``, ``/.cursor/``, ``/.claude/``, ``claude_desktop_config.json``…)
     - medium
     - 20
     - These files often hold access keys and the address of internal tools
   * - MLS030
     - Executable file dropped (``kind:file`` with a program or a script)
     - critical
     - 80
     - Over FTP, SSH, Telnet or MySQL. A text file named like a script (``.sh``, ``.py``…) counts too. The alert holds the SHA-256 of the file (see :ref:`file-capture`)
   * - MLS031
     - Web login brute-force (≥ 5 refused sign-in attempts in 5 minutes)
     - medium
     - 30
     - Only on the sensors whose site is ``portal``, ``webmail`` or ``client-area``
   * - MLS032
     - Lure file downloaded (``kind:lure``)
     - medium
     - 30
     - The client got the :ref:`secrets file <web-lure>` of the web decoy. Scanners do it all day: a login with the account inside raises MLS028
   * - MLS033
     - Database brute-force (MySQL or Redis)
     - high
     - 35
     - ≥5 failures / 5 min
   * - MLS034
     - Successful MySQL login
     - critical
     - 70
     - Any success on the honeypot
   * - MLS035
     - Redis data or settings changed (``SET``, ``CONFIG SET``, ``EVAL``…)
     - high
     - 45
     - Redis is open without a password: scanners that only send ``PING`` or ``INFO`` raise nothing
   * - MLS036
     - Database used to take over the server (``INTO OUTFILE``, ``INTO DUMPFILE``, ``SONAME``, ``CREATE USER``, ``ALTER USER``, ``CONFIG SET dir``, ``SLAVEOF``, ``MODULE LOAD``, ``ACL SETUSER``…)
     - critical
     - 85
     - Steps known to turn a database into command execution
   * - MLS037
     - Database destroyed or held for ransom (``DROP DATABASE``, ``FLUSHALL``, ransom note…)
     - critical
     - 85
     - Data erased, or a table that asks for a payment
   * - MLS038
     - Cryptominer activity (XMRig, cpuminer, Kinsing…, or a mining pool)
     - critical
     - 85
     - In a command, or in the name of a dropped file. Bots that stop the miners of their rivals raise it too
   * - MLS039
     - Reverse shell (``/dev/tcp``, ``nc -e``, ``mkfifo``, ``socat``, or a few lines of Python, Perl, PHP or Ruby)
     - critical
     - 85
     - Also when it is hidden in a MySQL query or a Redis key. The decoys have no way out, so the connection fails, but the command holds the address of the attacker
   * - MLS040
     - Persistence installed from a shell (SSH key, scheduled task, service, start-up script, account)
     - critical
     - 80
     - In a command, or in the path of a dropped file. For the databases, see MLS036
   * - MLS041
     - Traces erased or protection disabled (``history -c``, logs removed, ``iptables -F``, ``setenforce 0``…)
     - high
     - 60
     - What was done before is still in the logs, out of reach of the attacker
   * - MLS042
     - Search for a sandbox or a honeypot (``systemd-detect-virt``, ``dmidecode``, ``/.dockerenv``…)
     - medium
     - 35
     - The visitor checks where it has landed before going further
   * - MLS043
     - IoT botnet loader (Mirai and its many copies)
     - critical
     - 80
     - A program fetched for each processor (``.mips``, ``.arm7``…) or written byte by byte, or the name of the family
   * - MLS044
     - Search for secrets from a shell (SSH private keys, cloud, Kubernetes, Docker and Git accounts, ``.env`` files, wallets…)
     - high
     - 60
     - The attacker wants to go further than this server
   * - MLS045
     - Log4Shell attempt (``jndi:``, plain or hidden with nested lookups)
     - high
     - 50
     - In any field, on any protocol. It is sent blindly, so it says nothing about the version of the target
   * - MLS046
     - Web path traversal or local file read (``../`` in every spelling, ``/etc/passwd``, ``php://``, ``file://``)
     - medium
     - 35
     - In the address or the body. The two Apache flaws of 2021 have their own rules (MLS016, MLS017)
   * - MLS047
     - SQL injection probe (``UNION SELECT``, condition that is always true, time delay, sqlmap…)
     - medium
     - 35
     - In the address, the body or the sign-in form. The steps towards command execution are in MLS023
   * - MLS048
     - Command injection in a web request (``wget``, ``busybox``, ``/bin/sh``, ``shell_exec``…)
     - high
     - 50
     - In the address or the body: the way botnets attack routers, cameras and web applications. The commands that the CVE decoys run are in MLS018 and MLS025
   * - MLS049
     - Modbus read or identification
     - low
     - 5
     - How a target is studied before any write (MLS007). Census services do it too
   * - MLS050
     - MCP tool used against its server (path outside the folder it serves, system file, key, query that writes)
     - critical
     - 70
     - The answers are fictitious and nothing is run on the sensor
   * - MLS051
     - MySQL accounts or server files read (``mysql.user``, ``authentication_string``, ``LOAD_FILE``, ``LOAD DATA``)
     - high
     - 55
     - The password hashes are then cracked and tried elsewhere
   * - MLS052
     - Redis keys listed or read (``KEYS``, ``SCAN``, ``GET``, ``MONITOR``…)
     - medium
     - 30
     - Census services stop at ``PING`` and ``INFO``

MLS019 to MLS023 carry the ``agentic-framework`` tag: they cover the techniques documented for offensive frameworks driven by AI agents. Only MLS019 points to a named framework, ARTEX. The campaigns use these tags for their :ref:`attribution <campaign-attribution>`.

Rules that match on the ``action`` text of authentication events exclude ``kind:command``: otherwise a command such as ``echo Login successful`` typed in a honeypot shell would look like a login.

The complete set of rules, with exact MQL queries, thresholds, tags and MITRE ATT&CK techniques, is the source of truth in the ``rules/`` directory. It is also exposed by ``GET /api/rules`` and shown in the dashboard (*Alerts › Detection rules*).

.. _rules-by-decoy:

Rules by Decoy
^^^^^^^^^^^^^^

Each rule names the decoys it watches in its ``category`` field. MLS012, MLS019, MLS020 and MLS045 watch all of them except ``modbus``. The others:

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Decoy
     - Rules
   * - ``http``
     - MLS005, MLS006, MLS023, MLS028, MLS029, MLS031, MLS032, MLS046 to MLS048
   * - ``ssh``
     - MLS008 to MLS010, MLS021, MLS022, MLS028, MLS030, MLS038 to MLS044
   * - ``ftp``
     - MLS002 to MLS004, MLS021, MLS028, MLS030, MLS038, MLS040, MLS043
   * - ``telnet``
     - MLS011, MLS013, MLS015, MLS021, MLS022, MLS028, MLS030, MLS038 to MLS044
   * - ``modbus``
     - MLS007, MLS049
   * - ``mqtt``
     - MLS014
   * - ``mcp``
     - MLS005, MLS006, MLS023, MLS026, MLS027, MLS029, MLS046 to MLS048, MLS050
   * - ``mysql``
     - MLS021, MLS028, MLS030, MLS033, MLS034, MLS036 to MLS039, MLS051
   * - ``redis``
     - MLS021, MLS028, MLS033, MLS035 to MLS039, MLS052
   * - ``cve-2026-24061``
     - MLS001, MLS011, MLS013, MLS015, MLS021, MLS022, MLS028, MLS038 to MLS044
   * - ``cve-2021-41773``
     - MLS005, MLS006, MLS016 to MLS018, MLS021 to MLS023, MLS029, MLS038 to MLS044, MLS046 to MLS048
   * - ``cve-2025-55182``
     - MLS005, MLS006, MLS021 to MLS025, MLS029, MLS038 to MLS044, MLS046 to MLS048

Three decoys answer web requests besides ``http``: ``mcp``, ``cve-2021-41773`` and ``cve-2025-55182``. An event does not say which of them received the request, so the general rules on web requests cover the four. In the same way, the general rules on Telnet cover ``cve-2026-24061``.

The *Detection rules* tab of the dashboard filters the rules by decoy.

.. _how-scoring-works:

How Scoring Works
-----------------

1. ``rule_engine.py`` loads every YAML file in ``rules/`` (configurable via ``MELISSAE_RULES_DIR``).
2. For each enabled rule whose ``schedule`` is due, it pulls the logs of the last ``lookback`` window, runs the ``mql`` query against them and groups the matches by ``group_by``.

   - **Missed runs are caught up**: after an interruption, the engine evaluates everything received since the last run of the rule, up to 24 hours back.
   - **Late events count**: events pushed late by a sensor (after a network outage, for example) are evaluated when they arrive.
   - **A flood does not hide the rest**: a run reads the 50,000 newest events. When there are more, each rule reads only the events that match its own query, up to 50,000 per rule, so a flood on one protocol does not hide a login on another.
3. Every group with at least ``threshold`` matches within one ``lookback`` window produces an **alert** in MongoDB (``alerts`` collection) carrying ``rule_id``, ``severity``, ``score``, ``ip``, time range and matching log references. Evaluating the same events again never creates a duplicate and keeps the triage status of the alert.
4. ``threatIntel.py`` aggregates alerts (rolling 90-day window) per IP into the ``threats`` collection. Each matching rule contributes

   .. math::

      \mathrm{contrib}(r) = r.\mathrm{score} + \min\!\left(\mathrm{limit}(r),\; 5 \cdot \log_2(\max(1,\, r.\mathrm{count}))\right)

   and the final verdict score is

   .. math::

      \mathrm{score}(\mathrm{ip}) = \min\!\left(100,\; \sum_{r \in \text{matched rules}} \mathrm{contrib}(r)\right)

   where ``r.count`` is the number of alerts emitted by rule ``r`` for that IP in the window. The limit is 15 for ``low`` and ``medium`` rules; there is none for the others. So 2 alerts add 5 points, 4 add 10, 8 add 15, and a ``low`` or ``medium`` rule never adds more: on its own, none of the built-in ones can make an address malicious.

   This is the IP's **base score**; the campaign boost described below can add to it. The verdict label follows the table above. The name, severity and score of a rule are the ones of its latest alert for this IP: when a rule changes, the verdicts follow with the next alerts.
5. The same job also performs a **passive aggregation** over the ``logs`` collection: any IP observed in the logs that has not raised a single alert receives a ``threats`` document with score ``0``, verdict ``benign`` and ``passive: true``. This ensures the dashboard reflects every IP the hive has actually seen, not only the ones that fired a rule.
6. The dashboard reads ``threats`` (Attackers, map, attacker profiles, with the rules behind each verdict) and ``alerts`` (Alerts queue).

This design makes detection logic **transparent and auditable**: every score increment is traceable to a specific rule, and operators can enable/disable, retune or extend rules without touching engine code.

.. _trusted-ips:

Trusted IPs
-----------

Your vulnerability scanner, your monitoring and your own tests reach the honeypots too. Declare their addresses as trusted, so that they do not raise alerts:

.. code-block:: text

   manager [3 active] > trusted add 192.0.2.10 Weekly vulnerability scan
   manager [3 active] > trusted add 198.51.100.0/28 Office
   manager [3 active] > trusted
   manager [3 active] > trusted remove 192.0.2.10

A trusted address:

- raises no alert and no notification, has no score, and belongs to no campaign;
- is left out of the attackers list, the STIX exports and the :doc:`integration API <api>`;
- keeps its **logs**, which stay in the search with a *Trusted* tag. Its page shows which entry of the list covers it.

Know how the list behaves:

- **Adding** an address deletes the alerts, score and campaign links it already has. The command says what will be deleted and asks for a confirmation. It takes effect at once.
- **Removing** it makes its new activity count again. What it did while it was trusted is not evaluated.
- Adding an address that is already on the list updates its comment.
- An entry is an address or a range (CIDR), in IPv4 or IPv6. The widest public range is ``/16`` in IPv4 and ``/32`` in IPv6, so that a typo cannot silence a large part of the Internet. Private ranges can be added whole. The list holds up to 1,000 entries.

.. _campaigns:

Campaigns
---------

Attackers rarely work alone: a botnet spreads the same dropper from hundreds of IPs, a scanner farm sends the same requests. ``scripts/campaigns.py`` links such IPs into **campaigns**. ``threatIntel.py`` starts it in the background every 10 minutes; it reads the last 30 days of logs and stores the result in the ``campaigns`` collection.

**Traits.** For every attacker IP, the clustering collects the traits of its activity. Each trait has a strength:

.. list-table::
   :header-rows: 1
   :widths: 18 82

   * - Strength
     - Traits
   * - Strong
     - Same payload host, same payload URL, same exfiltration URL, same :ref:`dropped file <file-capture>` (SHA-256, from 64 bytes), same uploaded FTP file (name and size, when its SHA-256 is unknown), identical shell command sequence (at least four distinct commands in a session), :ref:`bait account <bait-account>` used by one address after a single other one had read it on the same sensor.
   * - Supporting
     - Same normalized command (shell, database), user agent, credential dictionary (the set of usernames tried), username and password pair, set of HTTP paths, FTP upload (name only), MQTT topic, exfiltration endpoint, LLM API contacted, MCP client name, IP referenced in commands, or bait account used after two to five other addresses had read it.
   * - Weak
     - Same single username, single HTTP path, network block (``/24`` in IPv4, ``/48`` in IPv6), or request rhythm.

**Links.** Two IPs that share a strong trait are linked. Otherwise, the supporting and weak traits they share add up, weighted by how rare they are: they are linked when the total reaches a threshold and at least one of the traits is not weak. Linked IPs form a campaign of at least two members.

**Fragile links.** When two groups are held together only by one pair of IPs that share a few supporting traits, the link is cut, so that unrelated groups are not chained into one campaign.

**Link confidence.** Each campaign says how solid its links are. A member is solidly linked when it shares strong evidence, several links or one high-weight link:

- **Tight links** (high): at least 80% of the members are solidly linked.
- **Mixed links** (medium): at least half of them.
- **Loose links** (low): most members hang on a single supporting link. Treat the grouping as tentative; it gives no score boost.

**Noise control.** A trait shared by a large part of the observed IPs (a common user agent, ``root`` as a username, ``/`` as a path) does not link anyone. Public services that anyone can use (GitHub, Pastebin, ``webhook.site``, tunnels, LLM APIs) are not strong links on their own. Among the username and password pairs, only the unusual ones count: common passwords, passwords equal to the username, and pairs that opened a session on a decoy are left out. :ref:`Trusted addresses <trusted-ips>` are ignored. The commands that every database client or tool sends (``SHOW DATABASES``, ``SET NAMES``, ``PING``, ``INFO``, ``CONFIG SET dir``…) are ignored too, so two visitors who use the same client are not linked. Private and reserved addresses, the sensors' own hosts and an attacker's own IP are ignored as indicators.

**Stable ids.** A campaign keeps its ``#id`` from one run to the next as long as it keeps members of the previous run; when a campaign splits, the part with the most former members keeps the id. An id is never reused. When a campaign is merged into another one, its old ``#id`` leads to the campaign that absorbed it.

**Evolution.** Each campaign keeps the history of its size, the members that joined in the last 24 hours, and its lineage: the campaigns it absorbed, took members from or lost members to.

**Names.** Each campaign is named after what its members have in common, as a *kind* and a *focus*: ``Shell dropper · 198.51.100.23`` (a payload host, with shell commands), ``Bait account · svc-deploy417``, ``Downloader · cdn.example.net``, ``Shell script · wget, chmod, busybox``, ``Exfiltration · webhook.site``, ``FTP upload · bot.sh``, ``MQTT · #``, ``Shell commands · curl``, ``Database script · drop database, create database, use +3``, ``Database commands · create database readme_to_recover``, ``HTTP tool · go-http-client/1.1``, ``MCP client · claude-code 2.1.0``, ``Credential spraying · admin, oracle, pi +4``, ``HTTP probing · /.env, /wp-login.php`` or, when nothing else stands out, ``Linked activity · SSH, TELNET``. The strongest shared trait wins. Long values are shortened and ``+N`` counts the items left out. A user agent is reduced to the scanner it names (``masscan``, ``zgrab``, or ``odin-survey`` for ``Mozilla/5.0 (compatible; Odin-Survey/3.1)``), and a browser user agent to ``Browser UA (Windows)``. The API returns the parts as ``title: {kind, focus}`` next to the full ``name``.

**Stage.** Each campaign gets the furthest kill-chain stage its members reached: reconnaissance, access (successful login, or MCP tool called), execution (shell commands, database queries that do more than look at the server) or payload delivery (a download, or a file uploaded over FTP). The number of members that reached each stage is kept too.

**Status.** A campaign is *new* during the 24 hours after it was first linked, then *active* when a member was seen in the last 24 hours, *quiet* when none was, and *dormant* after more than 7 days without activity.

**Detections.** Each campaign lists the detection rules its members triggered and the matching MITRE ATT&CK techniques, with the number of members for each.

.. _campaign-attribution:

**Attribution.** The rules triggered by the members can label the campaign:

- ``ARTEX``: at least one member triggered MLS019, which matches names left by the ARTEX framework. The campaign is then named ``ARTEX operation · …``.
- ``Agentic tradecraft``: members only triggered MLS020 to MLS023. These techniques are documented for frameworks driven by AI agents, but other attackers use them too: this is not proof of a framework.

**Shell pace.** The time between shell commands is summed up as *scripted* (less than a second apart), *machine-paced* (steady gaps of a few seconds, as a program that waits for each output) or *irregular*. MCP tool calls are not counted. It is computed from at least five gaps, and it is a hint, not proof.

**Score boost.** When another member of an IP's campaign has a base score of 70 or more (malicious), the IP gets a boost of 20 points, capped at 100. Campaigns with loose links give no boost. The profile shows it as a separate line under *Why this verdict*, and ``threats`` keeps the ``base-score`` next to the final score.

Settings, read from the environment or from ``manager/.env`` (a value out of range is ignored and the default is used):

.. list-table::
   :header-rows: 1
   :widths: 40 15 45

   * - Variable
     - Default
     - Meaning
   * - ``MELISSAE_CAMPAIGN_INTERVAL_MINUTES``
     - ``10``
     - Minutes between two clustering runs (1–1440).
   * - ``MELISSAE_CAMPAIGN_LOOKBACK_DAYS``
     - ``30``
     - Days of logs used to link attackers (1–365).
   * - ``MELISSAE_CAMPAIGN_BOOST``
     - ``20``
     - Score added to members of a campaign with a malicious peer (0–50, ``0`` disables it).

The campaigns are shown on the **Campaigns** page (see :ref:`dashboard-campaigns`), listed by the ``campaigns`` manager command, served by ``GET /api/campaigns`` and ``GET /api/campaigns/<id>``, and available to Inspektor.

.. _mql:

Melissae Query Language (MQL)
-----------------------------

MQL is the small DSL used both by the dashboard search bar and by the ``mql`` field of each rule. Supported features:

- Field-scoped terms: ``protocol:ssh``, ``action:"Login failed"``, ``ip:203.0.113.7``, ``port:22``, ``user:root``, ``password:raspberry``, ``user-agent:nmap``, ``path:/admin``, ``status:200``, ``kind:command``, ``cve:CVE-2026-24061``, ``client:claude-code``, ``bait:svc-deploy417``, ``body:passwd``, ``sha256:5f9162ab``, ``file_type:elf``, ``hour:14``, ``date:2026-12-18``, ``sensor:my-sensor``.
- Values match as **case-insensitive substrings**: ``action:fail`` matches ``Login failed``, ``cve:CVE`` matches every CVE event, ``status:20`` matches 200 and 204. ``hour`` matches the hour only (``hour:14`` is 14:00–14:59). A complete IP address matches exactly: ``ip:10.0.0.1`` does not match ``10.0.0.12``.
- **Exact match**: ``field:=value`` matches when the whole field is the value, in upper or lower case. ``action:=id`` finds the command ``id`` and not ``cd hidden``, ``status:=200`` only matches 200. Quotes go after the sign: ``action:="ip a"``.
- ``hour`` accepts one or two digits: ``hour:9`` and ``hour:09`` are the same.
- An unknown field name is searched as free text, and a field without a value (``user:``) matches nothing.
- Free-text terms: bare words match any of the fields above, and the full timestamp.
- Boolean operators: ``AND`` / ``OR`` / ``NOT`` (also ``and`` / ``or`` / ``!``), with parentheses, nested up to 40 levels.
- Quoted values: ``"Login failed"`` to match phrases that contain spaces.
- The dashboard search accepts any query, and shows a message when one does not mean what it seems to: unclosed quote, missing term or parenthesis, unknown field, or field without a value.

Examples
^^^^^^^^

.. code-block:: text

   protocol:ssh AND action:"Login failed" AND NOT kind:command
   protocol:telnet AND kind:command AND (action:wget OR action:busybox)
   protocol:ssh AND kind:command AND action:=id
   cve:CVE-2021-41773 AND status:200 AND NOT path:/cgi-bin/
   protocol:mcp AND kind:command
   protocol:mysql AND action:dumpfile
   kind:bait
   kind:file AND file_type:elf
   protocol:http AND body:wget
   protocol:modbus AND action:write
   user:root AND password:"admin 123"
   user:nmap OR path:nmap OR user-agent:nmap
   sensor:dmz-paris-01 AND NOT ip:192.0.2.10

.. _authoring-rules:

Authoring New Rules
-------------------

To add a new detection:

1. Drop a new ``.yml`` file under ``rules/`` with a unique ``id``. For a rule of your own, choose another prefix than ``MLS`` for both, such as ``ACME001``: the next versions add rules with ``MLS`` numbers, and ``update`` stops when it has to write over a file that you created.
2. Express the matching condition as an ``mql`` query, and check it in the dashboard search first. Use an :ref:`exact match <mql>` for short values: ``action:id`` also matches ``cd hidden``.
3. List in ``category`` the decoys that the query can match.
4. Pick the ``severity`` and the ``score`` in the table below, then the ``threshold`` and the ``lookback``.
5. Save the file. The rule engine loads ``rules/`` at every run, so the new rule is evaluated within a minute, without restarting anything.
6. Open *Alerts › Detection rules* and make sure that the rule is not marked *Not evaluated*.

The score follows the severity. The built-in rules keep to this scale:

.. list-table::
   :header-rows: 1
   :widths: 15 15 70

   * - Severity
     - Score
     - What it means
   * - ``low``
     - 1–10
     - Seen in ordinary scans. The first alert leaves the address benign
   * - ``medium``
     - 15–35
     - Targeted search, or attempt that cannot succeed here
   * - ``high``
     - 35–60
     - Real attack, or misuse of an open service. The first alert makes the address suspicious, not malicious
   * - ``critical``
     - 70–100
     - The attacker got in or did damage: malicious at once

Give the same score to the same act on two services, and do not count the same requests twice in two rules.

A rule that cannot run is skipped and the other rules keep running. The catalog marks it *Not evaluated* and says why, and so does the output of ``threatIntel.py``:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Reason
     - Fix
   * - ``unreadable file``
     - The YAML is invalid, or the file is not UTF-8 text or cannot be opened. The message gives the line when it is known
   * - ``missing or invalid id``
     - Use 2 to 64 letters, digits, ``-`` or ``_``, starting with a letter or a digit
   * - ``another rule already has this id``
     - Give the rule its own ``id``. The first file, in alphabetical order, keeps it
   * - ``missing mql``, ``incomplete mql``
     - Write the query, or complete it: a term is missing after ``AND``, ``OR`` or ``NOT``, or a parenthesis is not closed. The dashboard search accepts such a query, ignores what is missing and says so, but a rule written that way would match more events than intended
   * - ``invalid mql``
     - The query is nested too deeply (more than 40 levels)
   * - ``invalid schedule``
     - Write a cron expression with five fields, such as ``*/5 * * * *``

Contributions are welcome: see :doc:`contributing`.
