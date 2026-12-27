Overview
========

Melissae is a distributed, modular honeypot framework built to emulate real-world network services. It uses a **manager/sensor architecture** secured by **mTLS (mutual TLS)**: sensors run the honeypots on as many machines as you need, while analysis, rule-based alerting and visualization stay on a single manager.

Each honeypot module runs in its own container. Sensors parse logs locally and push normalized JSON to the manager over encrypted channels. The manager stores data in MongoDB, runs a **rule-based alerting engine** that evaluates declarative YAML detection rules against the ingested events, and serves a React dashboard built for investigation.

.. image:: overview.png
   :alt: Overview page of the dashboard
   :align: center

----

Key Features
------------

.. rubric:: Distributed Architecture

Deploy sensors on as many machines as you need. Each sensor runs honeypot modules, parses logs locally, buffers them in SQLite and pushes them to the manager over mTLS.

.. rubric:: Zero-Trust Enrollment

All sensor-to-manager communications are authenticated with mutual TLS using an internal PKI (ECDSA P-384, self-signed CA). A sensor enrolls with a one-time token (10-minute TTL) and the **fingerprint of the manager's public key**, so it refuses to enroll with any other server. Certificates can be renewed and revoked (CRL).

.. rubric:: Honeypot Modules

Twelve modules ship with v2.17: Web, SSH, FTP, Telnet, **MySQL**, **Redis**, Modbus/ICS, MQTT and **MCP**, a fake tool server for AI agents, plus three **CVE decoys** that reproduce real vulnerabilities to catch targeted exploitation. You choose the ones each sensor runs:

- ``cve-2026-24061``: GNU inetutils telnetd authentication bypass (root shell).
- ``cve-2021-41773``: Apache 2.4.49 path traversal and CGI command execution (CVE-2021-41773 / CVE-2021-42013), based on `vulhub <https://github.com/vulhub/vulhub/tree/master/httpd/CVE-2021-41773>`_.
- ``cve-2025-55182``: React2Shell, command execution on a site that imitates Next.js.

Each sensor draws its own decoy identity (accounts, hostname, web page, databases, FTP passive ports, logs location), so two sensors never share a fingerprint. Modules that hand out a shell and the databases run on an isolated Docker network whose outbound traffic is dropped by an egress firewall, and their logs are kept out of the attacker's reach. Every command sent to these shells is recorded, with or without a terminal. See :doc:`modules`.

.. rubric:: Databases

The MySQL and Redis decoys are **real servers**, filled with the invented data of the sensor's company. A relay in front of them records every login and every command, then passes them on: attackers get the answers, the versions and the errors of a stock Ubuntu server. Their data is made again once they have left. See :ref:`mysql-decoy` and :ref:`redis-decoy`.

.. rubric:: AI Agents and Bait Account

The MCP decoy imitates a server that gives tools to AI agents: a database, files and a list of servers, all invented. See :ref:`mcp-decoy`.

It gives away a **bait account**, and so does the web decoy, which leaves one believable secrets file within reach of scanners (``.env``, ``.git`` or an MCP configuration). The SSH, Telnet, MySQL and Redis decoys of the same sensor accept this account. Whoever logs in with it has read one of these decoys, or got it from someone who did: the dashboard shows who read it and who used it. See :ref:`bait-account`.

.. rubric:: Password Capture

The SSH, Telnet, FTP, MySQL and Redis decoys, and the sign-in page of the web decoy, record the username and password of every login attempt. The dashboard ranks them, searches them, and links the attackers that try the same rare pair. The recording of passwords can be turned off on each sensor. See :ref:`password-capture`.

.. rubric:: Dropped Files

Each file left on the SSH, Telnet, FTP and MySQL decoys is identified by its SHA-256, size and type, and attributed to an address only when there is proof. The attackers that drop the same file are linked. The files themselves never leave the sensor. See :ref:`file-capture`.

.. rubric:: Investigation Dashboard

.. list-table::
   :widths: 30 70
   :header-rows: 0

   * - **Overview**
     - Key figures with trends vs the previous 24h (including the number of campaigns), new alerts, live sensor topology and activity charts.
   * - **Alerts**
     - Keyboard-driven triage queue grouped by rule and source, "new since last visit" filter, bulk acknowledge / resolve with undo, and the read-only catalog of the 52 detection rules, which can be filtered by decoy.
   * - **Attackers**
     - Verdict list with STIX 2.1 export, GeoIP attack map and insights (usernames, passwords and pairs tried, HTTP paths, user agents, countries).
   * - **Attacker profile**
     - Why this verdict, activity timeline, **session replay** with tagged commands, database queries and MCP tool calls, use of the bait account, clues that the client is an AI agent, extracted IOCs, dropped files, usernames and passwords tried, network operator (AS), campaign membership and a shared analyst note.
   * - **Campaigns**
     - Attackers linked automatically into campaigns, with the evidence that links them, how solid it is, the rules and MITRE ATT&CK techniques they triggered, how the campaign grows and merges, and a STIX 2.1 export.
   * - **Search**
     - Server-side search in the Melissae Query Language (MQL) with logical operators and JSON export.
   * - **Sensors**
     - Fleet health, modules, unsent logs and egress firewall status per sensor.
   * - **Inspektor**
     - Optional AI threat analyst (Amazon Bedrock + LangChain) with chat and PDF threat briefings.
   * - **Skills**
     - The procedures Inspektor follows, with the tools each one uses. Readable even when Inspektor is disabled.

A sensor and period selector scopes every page, and ``Ctrl+K`` (``⌘+K`` on macOS) opens a command palette. See :doc:`dashboard` for the full per-page breakdown.

.. rubric:: Rule-Based Scoring

52 YAML detection rules, each tied to the decoys it watches, rate each attacker from 0 to 100 (benign · suspicious · malicious). Every point of a verdict can be traced back to a rule. The addresses you declare as **trusted** (your own scanners, your monitoring) raise no alert and get no score. See :doc:`scoring`.

.. rubric:: Campaign Clustering

Every ten minutes the manager links attackers that behave the same way: same payload host or URL, same dropped file, identical shell script, bait account read by one and used by the other, or several rarer shared traits (commands, user agent, credential dictionary, username and password pairs, HTTP paths). Each campaign explains why its members are linked and how solid the links are, keeps the history of its merges and splits, flags the ARTEX framework when a member left its traces, and raises the score of an IP whose campaign counts a malicious member. See :ref:`campaigns`.

.. rubric:: Inspektor AI Threat Analyst

An optional AI analyst, **Inspektor**, runs on the manager on demand. Built on Amazon Bedrock and LangChain, it investigates the live honeypot data through read-only tools, answers questions in a built-in chat, and produces SOC-ready threat briefings exportable to PDF. See :doc:`inspektor`.

.. rubric:: Notifications

New alerts and sensor outages are sent to Discord, Slack or any JSON endpoint, with one message per rule and attacker instead of one per event. See :doc:`notifications`.

.. rubric:: Integrations

A read-only API gives the attackers, scores and campaigns to your other tools, with one revocable token per tool and a way to fetch only what changed. The dashboard also exports attackers and campaigns as STIX 2.1 bundles with stable identifiers. See :doc:`api`.

.. rubric:: Automated Hygiene

A scheduled purge deletes the logs older than the retention window (30 days by default).
