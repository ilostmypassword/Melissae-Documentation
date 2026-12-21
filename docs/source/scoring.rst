Scoring & Alerting
==================

Melissae scores attackers with a **rule-based alerting engine**. Detection logic lives in declarative YAML rules under ``rules/``, and each observed IP's verdict is computed by summing, for every matching rule, a **base severity plus a logarithmic boost on the number of alerts emitted by that rule** over a rolling 90-day window, capped at 100. The logarithmic growth keeps the *Suspicious* band reachable and prevents a single repeating low-severity rule from collapsing instantly into *Malicious*.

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
     Multiple SSH authentication failures from the same IP within a short
     window. Indicates credential-stuffing or brute-force activity.
   severity: high
   enabled: true
   schedule: "*/1 * * * *"
   lookback: 1m
   mql: 'protocol:ssh AND action:Failed AND NOT kind:command'
   group_by: ip
   threshold: 3
   score: 40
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
   * - ``severity``
     - One of ``low``, ``medium``, ``high``, ``critical``. Drives UI styling and filtering.
   * - ``enabled``
     - Boolean; disabled rules are loaded but never evaluated.
   * - ``schedule``
     - Cron expression controlling how often the rule is re-evaluated by ``rule_engine.py``.
   * - ``lookback``
     - Time window scanned at each run (``s`` / ``m`` / ``h`` / ``d`` suffixes).
   * - ``mql``
     - Detection query in :ref:`Melissae Query Language <mql>` (the same DSL as the dashboard search bar).
   * - ``group_by``
     - Aggregation key (typically ``ip``).
   * - ``threshold``
     - Minimum number of matching events in the window required to emit an alert.
   * - ``score``
     - Points contributed to the per-IP verdict when the rule fires.
   * - ``tags`` / ``mitre``
     - Free-form tags and MITRE ATT&CK technique IDs for classification.

Built-in Rules
--------------

Eighteen rules ship with v2.10:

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
     - 30
     - ≥5 failures / 5 min
   * - MLS003
     - Malicious FTP file activity (LIST / PUT / GET / DELETE / RMDIR)
     - critical
     - 70
     - Hands-on activity after login
   * - MLS004
     - Successful FTP login
     - critical
     - 70
     - Any success on the honeypot
   * - MLS005
     - HTTP request burst / web scanning (static assets and commands filtered out)
     - low
     - 10
     - ≥15 requests / 3 min
   * - MLS006
     - HTTP probing of sensitive paths (``/wp-admin``, ``/.git``, ``/.env``, ``/cgi-bin``…)
     - medium
     - 15
     - ≥3 hits / 3 min
   * - MLS007
     - Modbus write operation (ICS tampering)
     - high
     - 45
     - Any write attempt
   * - MLS008
     - SSH brute-force (``protocol:ssh AND action:Failed AND NOT kind:command``)
     - high
     - 40
     - ≥3 failures / 1 min
   * - MLS009
     - Post-compromise SSH command (``wget``, ``curl``, ``chmod``, ``crontab``…)
     - critical
     - 70
     - Hands-on-keyboard activity
   * - MLS010
     - Successful SSH login
     - critical
     - 70
     - Any success on the honeypot
   * - MLS011
     - Successful Telnet login
     - critical
     - 60
     - Deprecated protocol, IoT-botnet signal
   * - MLS012
     - Nmap scan (``protocol:http AND nmap``)
     - low
     - 5
     - User-agent based recon detection
   * - MLS013
     - Telnet brute-force
     - high
     - 35
     - ≥5 failures / 5 min, IoT-botnet signal
   * - MLS014
     - MQTT publish or wildcard subscription
     - high
     - 40
     - Message tampering or topic enumeration
   * - MLS015
     - Post-compromise Telnet command (``wget``, ``tftp``, ``busybox``, ``/proc/cpuinfo``…)
     - critical
     - 70
     - Hands-on-keyboard activity, typical of IoT botnets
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
     - Command execution through Apache CGI traversal (``protocol:http AND kind:command``)
     - critical
     - 85
     - Remote code execution on the decoy

Rules that match on the ``action`` text of authentication events exclude ``kind:command``: otherwise a command such as ``echo Login successful`` typed in a honeypot shell would look like a login.

The complete set of rules, with exact MQL queries, thresholds, tags and MITRE ATT&CK techniques, is the source of truth in the ``rules/`` directory. It is also exposed by ``GET /api/rules`` and shown in the dashboard (*Alerts › Detection rules*).

How Scoring Works
-----------------

1. ``rule_engine.py`` loads every YAML file in ``rules/`` (configurable via ``MELISSAE_RULES_DIR``).
2. For each enabled rule whose ``schedule`` is due, it pulls the logs of the last ``lookback`` window, runs the ``mql`` query against them and groups the matches by ``group_by``.
3. Every group with at least ``threshold`` matches produces an **alert** in MongoDB (``alerts`` collection) carrying ``rule_id``, ``severity``, ``score``, ``ip``, time range and matching log references.
4. ``threatIntel.py`` aggregates alerts (rolling 90-day window) per IP into the ``threats`` collection. Each matching rule contributes

   .. math::

      \mathrm{contrib}(r) = r.\mathrm{score} + 5 \cdot \log_2(\max(1,\, r.\mathrm{count}))

   and the final verdict score is

   .. math::

      \mathrm{score}(\mathrm{ip}) = \min\!\left(100,\; \sum_{r \in \text{matched rules}} \mathrm{contrib}(r)\right)

   where ``r.count`` is the number of alerts emitted by rule ``r`` for that IP in the window. This is the IP's **base score**; the campaign boost described below can add to it. The verdict label follows the table above.
5. The same job also performs a **passive aggregation** over the ``logs`` collection: any IP observed in the logs that has not raised a single alert receives a ``threats`` document with score ``0``, verdict ``benign`` and ``passive: true``. This ensures the dashboard reflects every IP the hive has actually seen, not only the ones that fired a rule.
6. The dashboard reads ``threats`` (Attackers, map, attacker profiles, with the rules behind each verdict) and ``alerts`` (Alerts queue).

This design makes detection logic **transparent and auditable**: every score increment is traceable to a specific rule, and operators can enable/disable, retune or extend rules without touching engine code.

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
     - Same payload host, same payload URL, identical shell command sequence (at least four distinct commands in a session).
   * - Supporting
     - Same normalized shell command, user agent, credential dictionary (the set of usernames tried), set of HTTP paths, FTP upload, MQTT topic, or IP referenced in commands.
   * - Weak
     - Same single username, single HTTP path, or request rhythm.

**Links.** Two IPs that share a strong trait are linked. Otherwise, the supporting and weak traits they share add up, weighted by how rare they are: they are linked when the total reaches a threshold and at least one of the traits is not weak. Linked IPs form a campaign of at least two members.

**Noise control.** A trait shared by a large part of the observed IPs (a common user agent, ``root`` as a username, ``/`` as a path) does not link anyone. Private and reserved addresses, the sensors' own hosts and an attacker's own IP are ignored as indicators.

**Stable ids.** A campaign keeps its ``#id`` from one run to the next as long as it keeps members of the previous run; when a campaign splits, the part with the most former members keeps the id. An id is never reused.

**Names.** Each campaign is named after what its members have in common, as a *kind* and a *focus*: ``Shell dropper · 198.51.100.23`` (a payload host, with shell commands), ``Downloader · cdn.example.net``, ``Shell script · wget, chmod, busybox``, ``FTP upload · bot.sh``, ``MQTT · #``, ``Shell commands · curl``, ``HTTP tool · go-http-client/1.1``, ``Credential spraying · admin, oracle, pi +4``, ``HTTP probing · /.env, /wp-login.php`` or, when nothing else stands out, ``Linked activity · SSH, TELNET``. The strongest shared trait wins. Long values are shortened and ``+N`` counts the items left out. A user agent is reduced to the scanner it names (``masscan``, ``zgrab``, or ``odin-survey`` for ``Mozilla/5.0 (compatible; Odin-Survey/3.1)``), and a browser user agent to ``Browser UA (Windows)``. The API returns the parts as ``title: {kind, focus}`` next to the full ``name``.

**Stage.** Each campaign gets the furthest kill-chain stage its members reached: reconnaissance, access (successful login), execution (shell commands) or payload delivery (download).

**Score boost.** When another member of an IP's campaign has a base score of 70 or more (malicious), the IP gets a boost of 20 points, capped at 100. The profile shows it as a separate line under *Why this verdict*, and ``threats`` keeps the ``base-score`` next to the final score.

Settings, read from the environment or from ``manager/.env``:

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

- Field-scoped terms: ``protocol:ssh``, ``action:"Login failed"``, ``ip:203.0.113.7``, ``port:22``, ``user:root``, ``user-agent:nmap``, ``path:/admin``, ``status:200``, ``kind:command``, ``cve:CVE-2026-24061``, ``hour:14``, ``date:2026-12-18``, ``sensor:my-sensor``.
- Values match as **case-insensitive substrings**: ``action:fail`` matches ``Login failed``, ``cve:CVE`` matches every CVE event, ``status:20`` matches 200 and 204. ``hour`` matches the hour only (``hour:14`` is 14:00–14:59). A complete IP address matches exactly: ``ip:10.0.0.1`` does not match ``10.0.0.12``.
- An unknown field name is searched as free text.
- Free-text terms: bare words match any field.
- Boolean operators: ``AND`` / ``OR`` / ``NOT`` (also ``and`` / ``or`` / ``!``), with parentheses.
- Quoted values: ``"Login failed"`` to match phrases that contain spaces.

Examples
^^^^^^^^

.. code-block:: text

   protocol:ssh AND action:Failed AND NOT kind:command
   protocol:telnet AND kind:command AND (action:wget OR action:busybox)
   cve:CVE-2021-41773 AND status:200 AND NOT path:/cgi-bin/
   protocol:modbus AND action:write
   protocol:http AND nmap
   sensor:dmz-paris-01 AND NOT ip:192.0.2.10

Authoring New Rules
-------------------

To add a new detection:

1. Drop a new ``MLSxxx.yml`` under ``rules/`` with a unique ``id``.
2. Pick an appropriate ``severity``, ``score``, ``threshold`` and ``lookback``.
3. Express the matching condition as an ``mql`` query.
4. Check the query in the dashboard search first. The rule engine loads ``rules/`` at every run, so the new rule is evaluated within a minute, without restarting anything. Contributions are welcome: see :doc:`contributing`.

.. tip::

   Keep ``score`` values proportional to confidence: high-confidence single-event detections (CVE exploitation, ICS writes) typically warrant 50–70 points, whereas noisy signals (scans, low-volume failures) should stay in the 5–20 range so they only escalate to *Suspicious* / *Malicious* when combined with other rules.
