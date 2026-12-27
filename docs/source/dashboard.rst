Dashboard
=========

The dashboard is organized in three groups: **Monitor** (Overview, Alerts, Sensors), **Investigate** (Attackers, Campaigns, Search) and **AI** (Inspektor, Skills).

Common Controls
---------------

- **Scope**: a sensor selector and a period selector (24h, 7 days, 30 days, all time) sit at the top of each page. The scope is kept in the URL, so a link opens the same view.
- **Command palette**: press ``Ctrl+K`` (``⌘+K`` on macOS) anywhere. It offers *Go to* entries for every page, *Quick search* shortcuts (SSH activity, HTTP activity, successful logins, CVE exploits) and a free-text *Search logs for…* entry. ``↑`` / ``↓`` to move, ``↵`` to open, ``Esc`` to close.
- **Health banner**: a banner appears when a sensor is unreachable or degraded. It can be dismissed until the situation changes.
- **Attacker links**: every IP in the dashboard opens the attacker's profile, and every ``#id`` badge opens the campaign. A *Trusted* tag marks the addresses of your :ref:`trusted list <trusted-ips>`.
- **Times**: every date and time is shown in UTC.
- **Polling**: pages refresh on their own and pause while the browser tab is hidden. When a refresh fails, the page keeps the last data received, says so and offers to retry. When the data of a new period, sensor or filter cannot be loaded, the page shows the error, never the data of the previous one.
- **Links that keep the view**: the filters and sorting of the alerts, attackers, campaigns and search lists are kept in the URL, so a link or a page reload opens the same list.
- **Keyboard and small screens**: rows, map markers and topology nodes can be reached with ``Tab`` and opened with ``Enter``, and scrolling panels can be scrolled with the arrow keys. Charts have names for screen readers. The layout adapts to phones and tablets.

Overview
--------

.. image:: overview.png
   :alt: Overview page
   :align: center

|

The home page answers "what is happening right now". It is refreshed every 30 seconds, and a message names the panels that could not be. It shows:

- **Key figures**: events, attackers, campaigns, intrusions (successful logins), CVE exploits and healthy sensors, with the trend vs the previous 24h. The campaign count turns red when a campaign reached the execution or payload stage; click it to open the Campaigns page.
- **New alerts**: the latest alerts not yet triaged, one row per rule and source with a hit count. *Triage* opens the Alerts queue.
- **Live sensor activity**: an interactive **manager → sensors → modules** topology with live health. Drag nodes to move them, use ``Ctrl`` (``⌘`` on macOS) + scroll to zoom, and click a protocol to search its events on that sensor. The layout is saved in the browser.

.. image:: overview-activity.png
   :alt: Activity charts of the Overview page
   :align: center

|

Below, the activity charts: daily activity, protocol mix, day × hour heatmap, hourly distribution (UTC), events per sensor and a timeline per protocol.

Alerts
------

.. image:: alerts.png
   :alt: Alert triage queue
   :align: center

|

The **Queue** tab is the triage surface of the rule-based alerting engine (refreshed every 20 seconds):

- **Grouped by rule and source**: one row per rule and IP with its hit count and last occurrence; expand a group to see each alert, or switch to the flat view.
- **New since last visit**: alerts raised since your previous visit are highlighted and can be isolated in one key.
- **Filters**: status (active, the default, which is new and acknowledged; or ``new`` / ``acknowledged`` / ``resolved`` / all), severity (``critical`` / ``high`` / ``medium`` / ``low``) and rule.
- **Bulk actions**: acknowledge, resolve or re-open a selection or a whole group.
- **Undo**: for 10 seconds after a change, *Undo* (or ``z``) gives each alert its previous status back. If the change could not be saved, a message says so.
- **Drill-down**: from an alert, open the attacker profile or the events that triggered it.

Keyboard shortcuts (press ``?`` to display them):

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Key
     - Action
   * - ``j`` / ``k``
     - Next / previous row
   * - ``x``
     - Select row
   * - ``a`` / ``r`` / ``u``
     - Acknowledge / resolve / re-open (selection or row)
   * - ``z``
     - Undo the last status change
   * - ``e``
     - Expand / collapse group
   * - ``o`` / ``Enter``
     - Open attacker profile
   * - ``l``
     - Show matching logs
   * - ``n``
     - Toggle "new since last visit"
   * - ``?``
     - Show the shortcuts

.. image:: rules.png
   :alt: Detection rules catalog
   :align: center

|

The **Detection rules** tab lists the 52 rules with the decoys they watch (*Category*), their severity, score, trigger (threshold per group) and the last time they fired. Filter them by decoy, by severity, or by text (id, name, query, tag or MITRE ATT&CK technique). Expand a rule to read its description, MQL query, schedule, lookback, tags and MITRE ATT&CK techniques. The catalog is read-only: rules are defined in ``rules/*.yml`` (see :doc:`scoring`). A rule that cannot run is marked *Not evaluated*: expand it to read why and which file to fix.

Sensors
-------

.. image:: sensors.png
   :alt: Sensor fleet
   :align: center

|

The ``/sensors`` page shows the fleet (refreshed every 15 seconds). For each sensor:

- status (healthy / degraded / unreachable / enrolled / pending);
- host, version, uptime, last push and last health check;
- **unsent logs** waiting in the local buffer;
- **egress firewall** state of the shell honeypots (active / inactive / unknown);
- modules with their running or stopped state;
- a link to its events of the last 24 hours.

A sensor that was just enrolled shows what it is waiting for (its installation, or its first health check) instead of an error.

Attackers
---------

.. image:: attackers.png
   :alt: Attackers list
   :align: center

|

The **Attackers** page has three tabs, refreshed every minute.

**List**: every attacker in scope with its verdict and score, campaign, origin, protocols, top detections, alert count and last activity. Filter by verdict (with the count of each), by campaign or by attackers with an analyst note, or type an IP, a country, an ISP, a rule, a tag, or the number or name of a network (``AS64502``). Sort, and export the listed attackers as a **STIX 2.1** bundle (see :ref:`stix-export`). The page loads the 2,000 highest scores of the scope and says so when there are more.

.. image:: attack-map.png
   :alt: GeoIP attack map
   :align: center

|

**Map**: a world map of attack origins with the top countries. Drag to pan, ``Ctrl`` (``⌘`` on macOS) + scroll or the buttons to zoom, and click a marker to open its attackers. Private sources (internal networks) are listed in a separate table, as they cannot be geolocated.

Public IPs are geolocated with the `ip-api.com <https://ip-api.com/>`_ batch API (free tier, no API key). Results are cached in MongoDB, and coordinates and fields are validated before storage. The answer also gives the **network operator** (AS number and name) of each attacker.

.. image:: insights.png
   :alt: Attacker insights
   :align: center

|

**Insights**: what attackers try: successful logins and Modbus writes, most active addresses, countries, usernames, passwords and username and password pairs tried (SSH, FTP, Telnet, web, databases), HTTP paths, methods and user agents. Every entry opens the matching search.

Attacker Profile
----------------

.. image:: attacker-profile.png
   :alt: Attacker profile
   :align: center

|

``/attackers/<ip>`` gathers everything known about one source, in four tabs: **Overview**, **Sessions**, **Events** and **Indicators**. The header shows the verdict, origin, network operator, first and last activity and, when the IP belongs to one, its campaign. Click the network to list its other attackers. The page is refreshed every minute.

The page of a :ref:`trusted address <trusted-ips>` shows the entry of the list that covers it and how to remove it, instead of the verdict and the alerts.

- **Why this verdict**: the rules that matched, with their contribution to the score (see :ref:`how-scoring-works`), and the campaign boost when it applies.
- **Activity timeline** and **latest events**.
- **Alerts** raised by the attacker, with their triage state.
- **Bait account**: when the attacker read the :ref:`bait account <bait-account>` on the web or MCP decoy, and when and where it was used. Click it to find every address that read or used it. When the attacker used it without reading it, the panel says that another address probably passed it on.
- **AI agent clues**: what suggests that the client is an AI agent. See :ref:`agent-clues`.
- **Analyst note**: free text shared with the team. A refresh shows the note saved by a teammate, but never replaces the text you are writing. Inspektor reads the note when it investigates the IP.
- External lookups (each one sends the IP to a third-party site and says so).

.. image:: session-replay.png
   :alt: Session replay
   :align: center

|

- **Sessions**: the commands sent to the SSH, Telnet and CVE honeypots (see :ref:`command-recording`), the queries sent to the MySQL and Redis decoys and the tools called on the MCP decoy, one session per protocol with each visit dated, tagged (recon, download, persistence, evasion, destruction…) and replayable in accelerated time, keeping the rhythm of the session.
- **Indicators extracted**: URLs, domains and IPs found in the commands, defanged when copied.
- **Dropped files**: name, type, size and SHA-256 of each file left on the decoys, with the number of other addresses that dropped the same one. Click it to find them. The VirusTotal link opens a third-party site and sends it the hash. See :ref:`file-capture`.
- **Credentials tried**: usernames, passwords and pairs, with the pairs that a decoy accepted, then the **other activity** (HTTP, FTP, Modbus, MQTT). Click a value to search for it. See :ref:`password-capture`.

Every panel has a fixed height and scrolls, so long histories stay readable.

.. _agent-clues:

AI Agent Clues
^^^^^^^^^^^^^^

This panel of the profile lists what suggests that the attacker is an AI agent:

.. list-table::
   :header-rows: 1
   :widths: 32 68

   * - Clue
     - What was seen
   * - AI tool declared
     - The user agent or the MCP client names an AI tool
   * - MCP tools used
     - The client called tools of the :ref:`MCP decoy <mcp-decoy>`
   * - LLM API contacted from a shell
     - A command calls the API of a language model
   * - AI tool configuration searched
     - Requests for files such as ``mcp.json`` or ``/.claude/settings.json``
   * - Command rhythm
     - Median time between the commands, from eight commands. Shown only next to another clue

**These clues prove nothing on their own.** The client declares its own name and can lie, and a script can be as regular as an agent. They do not change the score, and the panel is hidden when there is none.

.. _dashboard-campaigns:

Campaigns
---------

.. image:: campaigns.png
   :alt: Campaigns list
   :align: center

|

The **Campaigns** page lists the groups of attackers that the manager linked automatically (see :ref:`campaigns`): name, members and their top score, kill-chain stage (reconnaissance, access, execution, payload delivery), origin, protocols and last activity. Filter by name, ``#id``, evidence, rule, country, protocol or sensor, and sort by last activity, size, score or new members. A second filter keeps the campaigns that are new or active, have new members, have an attribution, or are dormant. The header shows when the clustering last ran. The list and the page of a campaign are refreshed every minute.

Tags mark what stands out: the attribution (``ARTEX`` or ``Agentic tradecraft``), a new or dormant campaign, the number of members that joined in the last 24 hours, and loose links.

.. image:: campaign.png
   :alt: Campaign detail
   :align: center

|

``/campaigns/<id>`` explains one campaign:

- **Why these IPs are linked**: the confidence (tight, mixed or loose links), then each shared trait, its strength (strong link, supporting, weak) and how many members share it.
- **What the members triggered**: the detection rules matched by the members, most severe first, and their MITRE ATT&CK techniques. Click a rule to open its alerts.
- **Composition**: verdicts of the members, how many reached each kill-chain stage, their shell pace (scripted, machine-paced or irregular) and their countries.
- **Evolution**: size over time, members that joined in the last 24 hours, and merges and splits with links to the other campaigns.
- **Activity** per day and protocol, **typical commands** with a real example of each, **usernames tried** and the **HTTP fingerprint** (user agents and paths).
- **Member IPs**, each one linked to its profile, with the date it joined, and the **network indicators** found in the members' commands, defanged when copied, and the **files dropped** by the members.
- Actions: ask Inspektor about the campaign, open all its logs in the search, copy the member IPs, or export the campaign as a **STIX 2.1** bundle (see :ref:`stix-export`).

The link of a campaign that was merged opens the campaign that absorbed it.

.. _stix-export:

STIX Export
-----------

The attackers list, the attacker profile and the campaign page export **STIX 2.1** bundles, for a threat intelligence platform such as OpenCTI or MISP:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Export
     - Content
   * - Attackers
     - One indicator per IP with its verdict and score, and the MITRE ATT&CK techniques it indicates. The export of an attacker profile adds one indicator per dropped file (SHA-256)
   * - Campaign
     - The campaign, one indicator per member IP and per payload URL, domain, referenced IP or dropped file (SHA-256), the MITRE ATT&CK techniques, the framework when one is identified, and the relationships between them

- **Stable identifiers**: the same attacker or campaign always has the same ID, in every export. Importing a new bundle updates the existing objects instead of creating duplicates.
- **Dates**: ``created`` never changes and ``modified`` moves only when the object changes. An indicator is valid from the first activity of the attacker (``valid_from``) until 30 days after the last one (``valid_until``), because addresses change hands.
- Plain text files and files of unknown type are not exported.
- Passwords, request bodies and :ref:`trusted addresses <trusted-ips>` are never exported.

To keep another tool up to date automatically, use the :doc:`integration API <api>`.

Search
------

.. image:: search.png
   :alt: Search
   :align: center

|

The search runs on the server, in the **Melissae Query Language** (the same language as the detection rules, see :ref:`mql`):

- field filters: ``protocol``, ``ip``, ``action``, ``user``, ``password``, ``path``, ``user-agent``, ``status``, ``kind``, ``cve``, ``client``, ``bait``, ``body``, ``sha256``, ``file_type``, ``port``, ``date``, ``hour``, ``sensor``;
- ``field:=value`` when the whole field must be the value: ``action:=id`` finds the command ``id``, not ``cd hidden``;
- ``AND`` / ``OR`` / ``NOT`` (also ``and`` / ``or`` / ``!``) with parentheses, and quoted phrases;
- a **message** under the search bar when the query does not mean what it seems to (unclosed quote, missing term, unknown field, field without a value);
- **refinement**: expand an event and use *Only* or *Exclude* next to a value to add it to the query;
- sortable columns, pages of 50 to 500 events;
- **JSON export** of every matching event (up to 200,000).

Examples:

.. code-block:: text

   protocol:ssh AND kind:command AND (action:wget OR action:curl)
   cve:CVE-2021-41773 AND status:200
   cve:CVE-2025-55182 AND kind:command
   protocol:mcp AND kind:command
   protocol:mysql AND action:dumpfile
   protocol:redis AND action:"config set"
   kind:bait
   kind:file AND file_type:script
   protocol:telnet AND action:successful AND NOT kind:command
   protocol:modbus AND action:write
   user:root AND password:raspberry
   sensor:dmz-paris-01 AND NOT ip:192.0.2.10

Inspektor
---------

.. image:: inspektor.png
   :alt: Inspektor AI
   :align: center

|

The ``/inspektor`` page is the chat with the AI threat analyst. When Inspektor is not usable, it shows a setup guide instead: it says what is missing (container, Bedrock API key, or Inspektor still starting), gives the command to copy, checks again on its own and opens the chat as soon as Inspektor is ready (see :ref:`using-inspektor`). When Amazon Bedrock refuses the requests, a message above the chat says why (retired model, no access, wrong region, rejected key) and how to fix it.

- **Chat**: ask about attackers, alerts, kill chains or the state of the hive and get answers grounded in the data. The conversation is kept in the browser.
- **Thinking trace**: each reply has a collapsible panel listing every reasoning step, the tool called, its input and the output Inspektor saw.
- **Generate report**: a full threat briefing over the whole network, **exportable to PDF**.
- **Background runs**: you can leave the page while Inspektor works; a browser notification and an unread badge tell you when the answer is ready.

Skills
------

.. image:: skills.png
   :alt: Skills page
   :align: center

|

The ``/skills`` page lists the procedures Inspektor follows (see :ref:`the skill list <inspektor-skills>`). Select a skill to read its full procedure, the tools it uses with their description, and the output format it asks for. Filter the list by name, description or tool. The page reads the files in ``manager/inspektor/skills/`` through the API, so it works even when Inspektor is disabled.
