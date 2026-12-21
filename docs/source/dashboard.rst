Dashboard
=========

The dashboard is organized in three groups: **Monitor** (Overview, Alerts, Sensors), **Investigate** (Attackers, Campaigns, Search) and **AI** (Inspektor, Skills).

Common Controls
---------------

- **Scope**: a sensor selector and a period selector (24h, 7 days, 30 days, all time) sit at the top of each page. The scope is kept in the URL, so a link opens the same view.
- **Command palette**: press ``Ctrl+K`` (``⌘+K`` on macOS) anywhere. It offers *Go to* entries for every page, *Quick search* shortcuts (SSH activity, HTTP activity, successful logins, CVE exploits) and a free-text *Search logs for…* entry. ``↑`` / ``↓`` to move, ``↵`` to open, ``Esc`` to close.
- **Health banner**: a banner appears when a sensor is unreachable or degraded. It can be dismissed until the situation changes.
- **Attacker links**: every IP in the dashboard opens the attacker's profile, and every ``#id`` badge opens the campaign.
- **Times**: every date and time is shown in UTC.
- **Polling**: pages refresh on their own and pause while the browser tab is hidden.

Overview
--------

.. image:: overview.png
   :alt: Overview page
   :align: center

|

The home page answers "what is happening right now" (refreshed every 30 seconds):

- **Key figures**: events, attackers, campaigns, intrusions (successful logins), CVE exploits and healthy sensors, with the trend vs the previous 24h. The campaign count turns red when a campaign reached the execution or payload stage; click it to open the Campaigns page.
- **New alerts**: the latest alerts not yet triaged, one row per rule and source with a hit count. *Triage* opens the Alerts queue.
- **Live sensor activity**: an interactive **manager → sensors → modules** topology with live health. Nodes can be dragged, zoomed and fitted to the view; the layout is saved in the browser.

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
- **Filters**: status (``new`` / ``acknowledged`` / ``resolved`` / all) and severity (``critical`` / ``high`` / ``medium`` / ``low``).
- **Bulk actions**: acknowledge, resolve or re-open a selection or a whole group.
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

The **Detection rules** tab lists the 18 rules with their severity, score, trigger (threshold per group) and last run. Expand a rule to read its description, MQL query, schedule, lookback, tags and MITRE ATT&CK techniques. The catalog is read-only: rules are defined in ``rules/*.yml`` (see :doc:`scoring`).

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
- modules with their running or stopped state.

Attackers
---------

.. image:: attackers.png
   :alt: Attackers list
   :align: center

|

The **Attackers** page has three tabs.

**List**: every attacker in scope with its verdict and score, campaign, origin, protocols, top detections, alert count and last activity. Filter by verdict (with the count of each), by campaign or by attackers with an analyst note, sort, and export the listed attackers as a **STIX 2.1** bundle.

.. image:: attack-map.png
   :alt: GeoIP attack map
   :align: center

|

**Map**: a world map of attack origins with the top countries. Private sources (internal networks) are listed in a separate table, as they cannot be geolocated.

Public IPs are geolocated with the `ip-api.com <https://ip-api.com/>`_ batch API (free tier, no API key). Results are cached in MongoDB, and coordinates and fields are validated before storage.

.. image:: insights.png
   :alt: Attacker insights
   :align: center

|

**Insights**: what attackers try: successful logins and Modbus writes, most active attackers, countries, usernames tried (SSH, FTP, Telnet), HTTP paths, methods and user agents. Every entry opens the matching search.

Attacker Profile
----------------

.. image:: attacker-profile.png
   :alt: Attacker profile
   :align: center

|

``/attackers/<ip>`` gathers everything known about one source, in four tabs: **Overview**, **Shell sessions**, **Events** and **Indicators**. The header shows the verdict, origin, first and last activity and, when the IP belongs to one, its campaign.

- **Why this verdict**: the rules that matched, with their contribution to the score, and the campaign boost when it applies.
- **Activity timeline** and **latest events**.
- **Alerts** raised by the attacker, with their triage state.
- **Analyst note**: free text shared with the team. Inspektor reads it when it investigates the IP.
- External lookups (each one sends the IP to a third-party site and says so).

.. image:: session-replay.png
   :alt: Shell session replay
   :align: center

|

- **Shell sessions**: the commands typed in the SSH, Telnet and CVE honeypots, one session per protocol with each visit dated, tagged (recon, download, persistence, evasion…) and replayable in accelerated time, keeping the rhythm of the session.
- **Indicators extracted**: URLs, domains and IPs found in the commands, defanged when copied.
- **Credentials tried** and **other activity** (HTTP, FTP, Modbus, MQTT).

Every panel has a fixed height and scrolls, so long histories stay readable.

.. _dashboard-campaigns:

Campaigns
---------

.. image:: campaigns.png
   :alt: Campaigns list
   :align: center

|

The **Campaigns** page lists the groups of attackers that the manager linked automatically (see :ref:`campaigns`): name, members and their top score, kill-chain stage (reconnaissance, access, execution, payload delivery), origin, protocols and last activity. Filter by name, ``#id``, evidence, country, protocol or sensor, and sort by last activity, size or score. The header shows when the clustering last ran.

.. image:: campaign.png
   :alt: Campaign detail
   :align: center

|

``/campaigns/<id>`` explains one campaign:

- **Why these IPs are linked**: each shared trait, its strength (strong link, supporting, weak) and how many members share it.
- **Composition**: verdicts of the members, how many ran commands, downloaded a payload or logged in, and their countries.
- **Activity** per day and protocol, **typical commands** with a real example of each, **usernames tried** and the **HTTP fingerprint** (user agents and paths).
- **Member IPs**, each one linked to its profile, and the **network indicators** found in the members' commands, defanged when copied.
- Actions: ask Inspektor about the campaign, open all its logs in the search, copy the member IPs, or export the campaign as a **STIX 2.1** bundle (campaign, indicators and relationships).

Search
------

.. image:: search.png
   :alt: Search
   :align: center

|

The search runs on the server, in the **Melissae Query Language** (the same language as the detection rules, see :ref:`mql`):

- field filters: ``protocol``, ``ip``, ``action``, ``user``, ``path``, ``user-agent``, ``status``, ``kind``, ``cve``, ``port``, ``date``, ``hour``, ``sensor``;
- ``AND`` / ``OR`` / ``NOT`` (also ``and`` / ``or`` / ``!``) with parentheses, and quoted phrases;
- sortable columns, pages of 50 to 500 events;
- **JSON export** of every matching event (up to 200,000).

Examples:

.. code-block:: text

   protocol:ssh AND kind:command AND (action:wget OR action:curl)
   cve:CVE-2021-41773 AND status:200
   protocol:telnet AND action:successful AND NOT kind:command
   protocol:modbus AND action:write
   sensor:dmz-paris-01 AND NOT ip:192.0.2.10

Inspektor
---------

.. image:: inspektor.png
   :alt: Inspektor AI
   :align: center

|

The ``/inspektor`` page is the chat with the AI threat analyst. When Inspektor is not usable, it shows a setup guide instead: it says what is missing (container, Bedrock API key, or Inspektor still starting), gives the command to copy, checks again on its own and opens the chat as soon as Inspektor is ready (see :ref:`using-inspektor`).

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
