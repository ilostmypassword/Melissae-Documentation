Integration API
===============

The manager serves a small **read-only API** under ``/api/v1/``, so that another tool (SIEM, threat intelligence platform, firewall, script) can read the attackers, their scores and the campaigns. Each tool gets its own token, which you can revoke at any time.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Endpoint
     - Returns
   * - ``GET /api/v1/threats``
     - The attackers with their score and verdict (see :ref:`api-threats`)
   * - ``GET /api/v1/attackers/<ip>``
     - Everything known about one attacker (see :ref:`api-attackers`)
   * - ``GET /api/v1/campaigns``
     - The campaigns (see :ref:`api-campaigns`)
   * - ``GET /api/v1/campaigns/<id>``
     - One campaign with its members and evidence (see :ref:`api-campaigns`)

The API never returns passwords, raw logs, analyst notes, the triage status of the alerts, or your :ref:`trusted addresses <trusted-ips>`.

.. note::

   The other ``/api/`` routes belong to the dashboard. They require the dashboard login, a token does not open them, and they can change in any version. Integrations should only use ``/api/v1/``.

.. _api-quick-start:

Quick Start
-----------

1. On the manager, create a token and copy it. It is shown only once:

   .. code-block:: text

      manager [3 active] > tokens create my-tool 90d

2. Copy the CA certificate of the manager to the machine that runs the tool:

   .. code-block:: bash

      scp <user>@<manager>:Melissae/manager/pki/ca/ca.crt .

3. Ask for the malicious attackers of the last 24 hours. Replace the first two values with yours:

   .. code-block:: bash

      MANAGER="manager.example.com"
      TOKEN="mls_..."

      curl --cacert ca.crt -H "Authorization: Bearer $TOKEN" \
        "https://$MANAGER/api/v1/threats?verdict=malicious&range=24h"

Authentication
--------------

Every request carries a token in the ``Authorization`` header:

.. code-block:: text

   Authorization: Bearer mls_...

Tokens are managed on the manager, in the console or directly from a shell (``./melissae-manager.sh tokens``):

.. list-table::
   :header-rows: 1
   :widths: 38 62

   * - Command
     - Description
   * - ``tokens create <name> [expiry]``
     - Create a token and show it once. The expiry is a number of days (``90d``) or a date (``2030-12-31``, valid until the end of that day, UTC), up to 3650 days. Without it, the token never expires
   * - ``tokens``
     - List the tokens with their creation date, last use and expiry
   * - ``tokens revoke <name>``
     - Revoke a token, after a confirmation. The tool loses access immediately

- A name has 1 to 64 letters, digits, ``-`` or ``_``. Create **one token per tool**, so that you can revoke one without breaking the others.
- The manager only stores a hash of the token. A lost token cannot be recovered: revoke it and create another one.
- To replace a token without interruption, create the new one under another name, update the tool, then revoke the old one.
- A token can only read. Any method other than ``GET`` and ``HEAD`` is refused with ``405``.

.. warning::

   A token gives access to all the attackers and campaigns. Keep it in the secret store of your tool, never in a URL or a repository, and prefer an expiry date.

.. _api-tls:

TLS
---

The manager's certificate is signed by the internal CA created by ``install``, which no system trusts by default. Give this CA to your tool instead of disabling the certificate check: without the check, anyone on the network path can impersonate the manager and read the token.

The file to use is ``manager/pki/ca/ca.crt``. It is public. **Never copy** ``ca.key``, which sits next to it.

To make sure that the copy is the right one, compare the output of this command on both machines:

.. code-block:: bash

   openssl x509 -in ca.crt -noout -fingerprint -sha256

Then configure the client:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Client
     - Setting
   * - curl
     - ``--cacert ca.crt``
   * - Python ``requests``
     - ``requests.get(url, verify="ca.crt")``, or ``REQUESTS_CA_BUNDLE=/path/to/ca.crt`` in the environment
   * - Node.js
     - ``NODE_EXTRA_CA_CERTS=/path/to/ca.crt`` in the environment
   * - Whole system (Debian, Ubuntu)
     - Copy the file to ``/usr/local/share/ca-certificates/melissae.crt``, then run ``sudo update-ca-certificates``

Prefer a setting limited to the tool: a CA trusted by the whole system can vouch for any website on that machine.

**Use a name that is in the certificate**: the FQDN or IP entered during ``install``, the IP detected at that time, ``localhost`` or ``127.0.0.1``. With any other name, the check fails even with the right CA.

The CA is valid for 10 years. ``certs renew manager`` does not change it, so the tools keep working after a renewal. Installing the manager again from scratch creates a new CA: copy ``ca.crt`` again.

Requests and Responses
----------------------

- Responses are in JSON. Dates are in UTC, in the ISO 8601 format (``2026-12-22T19:51:37.582384Z``).
- An unknown parameter or an invalid value is refused with ``400`` and a message that says what is accepted. A typo never returns unfiltered data.
- New fields can be added to the responses in a later version: ignore those you do not know.

The two lists, ``/threats`` and ``/campaigns``, share these parameters. All are optional:

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Parameter
     - Meaning
   * - ``range``
     - Last activity within ``today`` (since midnight UTC), ``24h``, ``7d`` or ``30d``
   * - ``sensor_id``
     - Seen by this sensor (its exact name)
   * - ``updated_since``
     - Only what changed after this date (see :ref:`api-sync`). Cannot be combined with ``range``
   * - ``limit``
     - Number of items per page. The default is also the maximum: 2,000 attackers or 500 campaigns
   * - ``cursor``
     - The next page (see below)

They also share the same envelope:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Field
     - Meaning
   * - ``threats`` or ``campaigns``
     - The items of this page, sorted by IP or by id
   * - ``total``
     - Number of items that match the request, over all the pages
   * - ``next_cursor``
     - Value to send as ``cursor`` to get the next page, ``null`` on the last one
   * - ``next_updated_since``
     - Value to send as ``updated_since`` at the next synchronization, ``null`` until the last page
   * - ``removed``
     - Items that disappeared, only filled with ``updated_since``

**Pages.** While ``next_cursor`` is not ``null``, send the same request again with ``cursor`` set to that value. Keep the other parameters unchanged: a cursor sent with different filters is refused.

.. _api-threats:

Attackers and Scores
--------------------

.. code-block:: text

   GET /api/v1/threats

It accepts two parameters more than the common ones:

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Parameter
     - Meaning
   * - ``verdict``
     - ``malicious``, ``suspicious`` or ``benign``
   * - ``min_score``
     - Lowest score, from 0 to 100

Example with ``?min_score=90&limit=1`` (some lists are shortened):

.. code-block:: json

   {
     "threats": [
       {
         "ip": "203.0.113.45",
         "score": 100,
         "base_score": 100,
         "verdict": "malicious",
         "alert_count": 268,
         "first_seen": "2026-12-11T02:15:13.526813Z",
         "last_seen": "2026-12-22T19:51:37.582384Z",
         "created_at": "2026-12-11T02:15:13.526813Z",
         "updated_at": "2026-12-22T19:59:39.647983Z",
         "geo": {
           "country": "South Korea",
           "country_code": "KR",
           "city": "Seoul",
           "lat": 37.57,
           "lon": 126.98,
           "isp": "Example Networks",
           "org": "Example Networks",
           "asn": 64502,
           "as_name": "EXAMPLE-NETWORKS"
         },
         "reasons": [
           "Post-compromise SSH command [MLS009]",
           "Successful SSH login [MLS010]",
           "SSH brute-force attempt [MLS008]"
         ],
         "rules": [
           {
             "id": "MLS009",
             "name": "Post-compromise SSH command",
             "severity": "critical",
             "score": 70,
             "count": 22,
             "last_seen": "2026-12-22T19:51:37.582384Z"
           }
         ],
         "tags": ["brute-force", "credential-access", "execution", "post-compromise"],
         "mitre": ["T1059", "T1078", "T1083", "T1110"],
         "protocols": ["ssh"],
         "sensors": ["dmz-oslo", "edge-paris", "lab-tokyo", "plant-lyon"],
         "campaign": {
           "id": 8,
           "name": "Shell dropper · pool-cdn.example.net",
           "boost": 0
         }
       }
     ],
     "removed": [],
     "total": 39,
     "next_cursor": "WyIyMDMuMC4xMTMuNDUiLCAi...",
     "next_updated_since": null
   }

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Field
     - Meaning
   * - ``score``
     - From 0 to 100. The sum of what each matched rule contributes, plus the campaign boost, capped at 100 (see :doc:`scoring`)
   * - ``base_score``
     - The score before the campaign boost
   * - ``verdict``
     - ``malicious`` from 70: compromise, exploitation or tampering. ``suspicious`` from 30 to 69: scans, brute force. ``benign`` under 30: seen, but with little or nothing against it
   * - ``alert_count``
     - Number of alerts raised in the last 90 days. ``0`` for an IP that was seen without matching any rule
   * - ``first_seen``, ``last_seen``
     - Dates of the first and last events **that raised an alert**. For an IP without alerts, of its first and last events
   * - ``created_at``
     - When the IP was first observed. It never changes while the attacker is known
   * - ``updated_at``
     - When this item last changed. This is the date that ``updated_since`` compares
   * - ``geo``
     - Location and network operator. ``asn`` is the AS number, ``as_name`` its name. ``null`` for a private address or an IP that is not located yet. ``asn`` is ``null`` when the operator is unknown
   * - ``reasons``, ``rules``
     - The rules that matched, as text and in detail. ``score`` is the weight of the rule and ``count`` the number of alerts it raised
   * - ``tags``, ``mitre``
     - Tags and MITRE ATT&CK techniques of these rules
   * - ``campaign``
     - The campaign of the attacker, or ``null``. ``boost`` is the number of points it adds to the score

.. tip::

   To feed a blocklist, start with ``verdict=malicious&range=7d``. Addresses change hands: remove those that are no longer returned instead of keeping them forever.

.. _api-attackers:

One Attacker
------------

.. code-block:: text

   GET /api/v1/attackers/<ip>

It takes no parameter. It returns the fields of ``/threats``, plus what the attacker did (some lists are shortened):

.. code-block:: json

   {
     "ip": "203.0.113.45",
     "score": 100,
     "verdict": "malicious",
     "campaign": {
       "id": 8,
       "name": "Shell dropper · pool-cdn.example.net",
       "size": 7,
       "boost": 0
     },
     "total_events": 291,
     "alerts": [
       {
         "rule_id": "MLS009",
         "rule_name": "Post-compromise SSH command",
         "severity": "critical",
         "score": 70,
         "count": 22,
         "first_seen": "2026-12-12T14:58:49.317447Z",
         "last_seen": "2026-12-22T19:51:37.582384Z"
       }
     ],
     "sessions": [
       {
         "protocol": "ssh",
         "start": "2026-12-11T02:15:13.526813Z",
         "end": "2026-12-22T19:51:37.582384Z",
         "visits": 10,
         "users": ["admin", "deploy", "root", "ubuntu"],
         "sensors": ["dmz-oslo", "edge-paris", "lab-tokyo", "plant-lyon"],
         "failed_logins": 238,
         "successful_logins": 8,
         "commands": 45,
         "cves": []
       }
     ],
     "credentials": [
       {"protocol": "ssh", "user": "deploy", "attempts": 108, "success": true}
     ],
     "iocs": {
       "urls": [{"value": "http://pool-cdn.example.net/x/setup.sh", "count": 15}],
       "domains": [{"value": "pool-cdn.example.net", "count": 15}],
       "ips": []
     },
     "http": {"paths": [], "user_agents": []},
     "ftp_files": [],
     "modbus_writes": 0,
     "mqtt": [],
     "agent_clues": [],
     "bait": [],
     "files": [
       {
         "sha256": "5f9162ab3ab2c8c338e1ed653aedc3044f597a071e6550683db1f398db82840d",
         "size": 461192,
         "type": "elf-aarch64",
         "paths": ["/tmp/kworkerd"],
         "protocols": ["ssh"],
         "drops": 2,
         "first_seen": "2026-12-22T19:49:02.114210Z",
         "last_seen": "2026-12-22T19:51:30.402114Z",
         "other_ips": 3
       }
     ]
   }

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Field
     - Meaning
   * - ``first_seen``, ``last_seen``
     - Dates of the first and last events of the IP, **with or without an alert**. ``first_seen`` can therefore be earlier than in ``/threats``
   * - ``total_events``
     - Number of events still kept in the logs
   * - ``sessions``
     - One entry per protocol with a shell, plus ``mysql``, ``redis`` and ``mcp``. ``visits`` is the number of separate visits and ``commands`` the number of commands typed, of database queries, or of tools called over MCP
   * - ``credentials``
     - Usernames tried, and whether one of the attempts succeeded. Passwords are only visible in the dashboard
   * - ``iocs``
     - URLs, domains and IPs found in the commands of the attacker
   * - ``http``, ``ftp_files``, ``mqtt``
     - Most frequent HTTP paths and user agents, FTP file operations and MQTT topics, each with a ``count``
   * - ``modbus_writes``
     - Number of write attempts on the Modbus decoy
   * - ``agent_clues``
     - Clues that the client is an AI agent, each with a ``label``, the ``evidence`` and ``first_seen``. They prove nothing on their own and do not change the score (see :ref:`agent-clues`)
   * - ``bait``
     - Use of the :ref:`bait account <bait-account>`: ``user``, ``read_at`` and ``used_at`` (``null`` when it did not happen), the decoy it was ``read_on`` (``http`` or ``mcp``), and the ``protocols`` it was used on. The password is only visible in the dashboard
   * - ``files``
     - :ref:`Files dropped <file-capture>` by the attacker, most recent first: SHA-256, size, type, paths, number of ``drops``, and number of ``other_ips`` that dropped the same file

``credentials``, ``http``, ``ftp_files``, ``modbus_writes`` and ``mqtt`` cover the 5,000 most recent events of the attacker.

.. _api-campaigns:

Campaigns
---------

.. code-block:: text

   GET /api/v1/campaigns
   GET /api/v1/campaigns/<id>

The list accepts the common parameters. An item looks like this (some lists are shortened):

.. code-block:: json

   {
     "id": 8,
     "name": "Shell dropper · pool-cdn.example.net",
     "title": {"kind": "Shell dropper", "focus": "pool-cdn.example.net"},
     "status": "active",
     "confidence": "high",
     "stage": "payload",
     "attribution": null,
     "size": 7,
     "joined_24h": 1,
     "events": 911,
     "max_score": 100,
     "verdicts": {"malicious": 7, "suspicious": 0, "benign": 0},
     "activity": {"downloads": 4, "logins": 4, "shell": 4},
     "pace": "paced",
     "first_seen": "2026-12-10T17:56:36.792290Z",
     "last_seen": "2026-12-22T19:51:37.582384Z",
     "created_at": "2026-12-12T00:00:00.000000Z",
     "updated_at": "2026-12-22T19:59:39.810345Z",
     "protocols": ["ssh"],
     "sensors": ["dmz-oslo", "edge-paris", "lab-tokyo", "plant-lyon"],
     "countries": [{"code": "US", "name": "United States", "count": 2}],
     "country_count": 6,
     "rules": ["MLS009", "MLS010", "MLS008"],
     "top_detections": [
       {
         "id": "MLS009",
         "name": "Post-compromise SSH command",
         "severity": "critical",
         "members": 4
       }
     ],
     "evidence": [
       {
         "kind": "dl_host",
         "label": "Payload host",
         "value": "pool-cdn.example.net",
         "display": "pool-cdn.example.net",
         "strength": "strong",
         "weight": 1.0,
         "members": 4,
         "seen_outside": 0
       }
     ]
   }

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Field
     - Meaning
   * - ``confidence``
     - How solid the links between the members are. ``high``: at least 80% of the members are solidly linked. ``medium``: at least half. ``low``: most members hang on a single supporting link, so treat the grouping as tentative
   * - ``status``
     - ``new`` (first linked less than 24 hours ago), ``active`` (a member was seen in the last 24 hours), ``quiet``, or ``dormant`` (nothing for more than 7 days)
   * - ``stage``
     - The furthest step reached by a member: ``recon``, ``access``, ``execution`` or ``payload``
   * - ``attribution``
     - ``null``, or an object with the ``name`` of the framework or techniques recognized, the ``rules`` that show it and the number of ``members`` concerned (see :ref:`Attribution <campaign-attribution>`)
   * - ``size``, ``joined_24h``
     - Number of members, and of those that joined in the last 24 hours
   * - ``max_score``, ``verdicts``
     - Highest score and verdicts of the members
   * - ``activity``
     - Number of members that downloaded a payload, logged in, or typed commands
   * - ``first_seen``, ``last_seen``
     - First and last activity of the members
   * - ``created_at``, ``updated_at``
     - When the campaign was first linked, and when it last changed
   * - ``evidence``
     - The main traits the members share. ``strength`` is ``strong``, ``medium`` or ``weak``, ``members`` is how many share the trait, and ``seen_outside`` how many other IPs have it too

``/campaigns/<id>`` adds the ``members`` with their score, verdict and country, all the ``evidence``, the ``iocs``, the ``commands``, the ``detections``, the MITRE ATT&CK ``techniques``, the ``timeline`` per day, the size ``history`` and the ``lineage`` (merges and splits). It lists up to 2,000 members, and ``members_truncated`` is ``true`` when there are more.

There, ``confidence`` is given as ``cohesion.level``, and ``pace`` is an object whose ``label`` is the value of the list.

.. _api-sync:

Synchronization
---------------

A tool that keeps a copy of the data does not need to read everything each time.

1. **First run**: read all the pages without ``updated_since``. On the last page, store ``next_updated_since``.
2. **Next runs**: send the stored value as ``updated_since``. The response only holds what changed. Add or replace each item, by ``ip`` or by ``id``.
3. **Apply** ``removed``: these items no longer exist, or no longer match your filters.
4. On the last page, store the new ``next_updated_since``. Do it only once everything is applied: if a run fails halfway, start it again from the previous value.

.. code-block:: bash

   curl -G --cacert ca.crt -H "Authorization: Bearer $TOKEN" \
     --data-urlencode "updated_since=2026-12-22T19:59:39.810345Z" \
     "https://$MANAGER/api/v1/campaigns"

.. code-block:: json

   {
     "campaigns": [],
     "removed": [
       {
         "id": 12,
         "removed_at": "2026-12-22T20:10:02.114503Z",
         "merged_into": 8
       },
       {
         "id": 15,
         "removed_at": "2026-12-22T20:10:02.114503Z",
         "merged_into": null
       }
     ],
     "total": 0,
     "next_cursor": null,
     "next_updated_since": "2026-12-22T20:10:02.114503Z"
   }

- **Use the value given by the manager**, not the clock of your tool. Nothing is missed, even when the data changes while you read it.
- Keep separate values for ``/threats`` and ``/campaigns``, and for each set of filters.
- Once a minute is enough for the attackers, and every ten minutes for the campaigns: this is how often the manager updates them.
- If ``next_updated_since`` is ``null`` on the last page (a manager that has just been installed or updated), read everything again at the next run.

**Merged campaigns.** When a campaign joins another one, it appears in ``removed`` with ``merged_into``, the id of the campaign that now holds its members. Move your references (cases, tags, notes) to that id, then delete the old one. When ``merged_into`` is ``null``, the campaign simply ended. ``/campaigns/<old id>`` answers ``404`` with the same information:

.. code-block:: json

   {"error": "Unknown campaign", "merged_into": 8}

**After a long interruption.** The manager remembers the removals for 30 days. If your ``updated_since`` is older, it answers ``410``: read everything again without ``updated_since``, and delete from your copy what is no longer returned.

Complete example, with Python and no dependency. It keeps a copy of the malicious attackers in ``melissae.json``:

.. code-block:: python

   import json
   import os
   import ssl
   import urllib.error
   import urllib.parse
   import urllib.request

   URL = f"https://{os.environ['MANAGER']}/api/v1/threats"
   HEADERS = {"Authorization": f"Bearer {os.environ['TOKEN']}"}
   TLS = ssl.create_default_context(cafile="ca.crt")
   COPY = "melissae.json"


   def pages(params):
       while True:
           request = urllib.request.Request(f"{URL}?{urllib.parse.urlencode(params)}", headers=HEADERS)
           with urllib.request.urlopen(request, context=TLS, timeout=30) as response:
               page = json.load(response)
           yield page
           if not page["next_cursor"]:
               return
           params = {**params, "cursor": page["next_cursor"]}


   def read(copy):
       params = {"verdict": "malicious"}
       if copy["since"]:
           params["updated_since"] = copy["since"]
       for page in pages(params):
           copy["attackers"].update((item["ip"], item) for item in page["threats"])
           for item in page["removed"]:
               copy["attackers"].pop(item["ip"], None)
       copy["since"] = page["next_updated_since"]
       return copy


   def synchronize():
       copy = {"since": None, "attackers": {}}
       if os.path.exists(COPY):
           with open(COPY) as f:
               copy = json.load(f)
       if not copy["since"]:
           copy["attackers"] = {}
       try:
           copy = read(copy)
       except urllib.error.HTTPError as e:
           if e.code != 410:
               raise
           copy = read({"since": None, "attackers": {}})
       with open(COPY + ".tmp", "w") as f:
           json.dump(copy, f)
       os.replace(COPY + ".tmp", COPY)
       print(f"{len(copy['attackers'])} malicious attackers")


   synchronize()

Save it as ``sync.py`` next to ``ca.crt``, and run it as often as you need:

.. code-block:: bash

   MANAGER="manager.example.com" TOKEN="mls_..." python3 sync.py

Errors
------

Errors are returned as ``{"error": "<message>"}``, except ``429`` and the ``5xx`` answers of Nginx, which are HTML pages.

.. list-table::
   :header-rows: 1
   :widths: 12 88

   * - Status
     - Meaning and what to do
   * - ``400``
     - Unknown parameter, invalid value, invalid IP address, or a cursor used with other parameters. The message says what is accepted
   * - ``401``
     - The token is missing, wrong, expired or revoked. Check it with ``tokens`` on the manager
   * - ``404``
     - Unknown IP or campaign. A :ref:`trusted address <trusted-ips>` is also reported as unknown
   * - ``405``
     - The API is read-only
   * - ``410``
     - ``updated_since`` is too old: read everything again (see :ref:`api-sync`)
   * - ``429``
     - More than 300 requests per minute from the same address (with a tolerance of 60). Wait, then try again
   * - ``5xx``
     - The manager is starting, or its database is not available. Try again later

.. seealso::

   - :doc:`notifications` to be told about the alerts instead of asking for them.
   - :ref:`stix-export` to load the attackers and campaigns into a threat intelligence platform by hand.
