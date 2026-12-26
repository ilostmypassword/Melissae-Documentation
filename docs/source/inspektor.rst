AI Threat Analyst (Inspektor)
=============================

**Inspektor** is the optional AI threat analyst embedded in the manager. It is a
`LangChain <https://www.langchain.com/>`_ agent backed by `Amazon Bedrock
<https://aws.amazon.com/bedrock/>`_ that investigates the live honeypot data
through read-only tools and either answers questions in a built-in chat or
produces a full **threat briefing** exportable to PDF.

Inspektor runs **on demand** only, there is no background polling. It acts on a
single request from the dashboard, calls its tools against MongoDB, reasons over
the evidence, and returns Markdown. Every answer is grounded strictly in data it
actually retrieves; it never writes to the database and never invents indicators.
It writes like an incident report: neutral and factual, the answer first and the
evidence after, without humour or imagery.

.. note::

   Inspektor is **disabled by default**. It requires an Amazon Bedrock **API key**
   with access to the model and is enabled through the manager CLI ``inspektor``
   command. See
   :ref:`enabling-inspektor` below. Until it is configured, the dashboard shows a
   short setup guide on the Inspektor page instead of the chat.

----

How It Works
------------

Inspektor is served as a small Flask service listening on port ``8088`` on the
**internal Docker network only**. It is never exposed externally — the dashboard
reaches it exclusively through the manager API proxy under ``/api/inspektor/*``.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Manager API endpoint
     - Purpose
   * - ``GET /api/inspektor/status``
     - Return ``{enabled, ready, configured, model, model_issue}``. ``configured`` is
       true when the container has a Bedrock API key (``AWS_BEARER_TOKEN_BEDROCK``).
       ``model_issue`` says why Bedrock refused the last request (``retired``,
       ``access``, ``region``, ``key``, ``setting``), or is ``null``. The answer
       is cached (10 seconds when Inspektor is up, 30 seconds otherwise); an
       expired value is returned at once with ``stale: true`` while a new check
       runs in the background. ``?refresh=1`` forces a fresh check.
   * - ``GET /api/inspektor/report``
     - Return the latest stored threat briefing (from the ``inspektor_report`` collection).
   * - ``POST /api/inspektor/generate``
     - Trigger a fresh on-demand briefing, store it, and return the Markdown.
   * - ``POST /api/inspektor/chat``
     - Send a conversational turn ``{message, history}`` and receive ``{reply}``. The last
       20 messages of ``history`` are used, cut to 8,000 characters each.

When Inspektor is disabled or unreachable, these proxy routes return a clean
``503`` so the dashboard degrades gracefully. The check never blocks the API:
looking up the container and calling its ``/health`` endpoint are bounded to a
few seconds, so the Inspektor page opens at once even when the container does
not exist. The skills are served separately by
``GET /api/skills``, which reads the skill files directly and works without
Inspektor.

Prompts & Skills
----------------

Inspektor's behaviour is defined in **Markdown**, not in Python, which keeps it
easy to audit and tune:

.. code-block:: text

   prompts/system.md  ──indexes──▶  skills/*.md  ──point to──▶  tool calls

- **System prompt** (``prompts/system.md``) — carries the full Melissae framework
  context (architecture, data model, scoring and verdicts, the catalog of the 32
  detection rules, campaigns), the security rules, the tone and output rules, and a
  compact **skill index**. Answers only use the Markdown the PDF export renders:
  ``##`` and ``###`` headings, flat lists, tables, bold and inline code.
- **Skills** (``skills/*.md``) — one short procedure per task. Skills are **loaded
  on demand**: only a one-line index sits in the base prompt, and Inspektor pulls
  the full procedure with its ``get_skill`` tool when a request matches. This keeps
  each analysis focused and the context small. The **Skills** page of the
  dashboard shows every skill as Inspektor receives it.

.. _inspektor-skills:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Skill
     - Used when
   * - ``threat-briefing``
     - The operator asks for a report, briefing or overall summary of the network.
   * - ``ip-investigation``
     - A single attacker or IP address needs a deep dive.
   * - ``attacker-ranking``
     - Attackers must be compared or ranked (top / worst offenders).
   * - ``alert-triage``
     - The operator asks what is firing right now, about recent alerts, or wants a
       rule hit explained (e.g. MLS009).
   * - ``log-hunting``
     - Pivoting on a specific indicator across the raw logs, including activity
       beyond the tracked threats.
   * - ``sensor-health``
     - Questions about the sensor fleet: sensors, coverage and gaps.
   * - ``campaign-correlation``
     - Several IPs seem to work together (botnet, same actor, shared tooling), or
       the operator asks about a campaign.
   * - ``mitre-mapping``
     - ATT&CK techniques observed and coverage gaps.
   * - ``ioc-blocklist``
     - Build a blocklist: IPs to ban, with an export-ready output.
   * - ``ics-iot-watch``
     - Modbus, MQTT and Telnet botnet activity, ICS tampering.

Tools
-----

Inspektor only has **read-only** access to MongoDB. Its tools mirror the same data
the dashboard consumes: global statistics, a raw-log overview (the ground-truth
superset of all observed sources, including those not yet scored), threat lists
and per-IP details (including the analyst note written on the attacker's
profile, its network operator, its campaign and the clues that it is an AI
agent), killchain timelines, recent alerts, log search, sensor
health and campaigns — plus the ``get_skill`` loader that fetches a skill
procedure on demand. The eleven tools are ``get_global_stats``, ``list_threats``,
``get_threat``, ``get_killchain``, ``get_recent_alerts``, ``search_logs``,
``get_sensors``, ``get_log_overview``, ``list_campaigns``, ``get_campaign`` and
``get_skill``.

Inspektor can search the :ref:`bait account <bait-account>`, the SHA-256 and type
of the :ref:`dropped files <file-capture>`, and the name declared by an MCP client. It reports the clues that an attacker is an AI agent as clues,
never as proof.

Two things are kept from it, or marked:

- **Passwords**: Inspektor sees the usernames tried, never the passwords nor the
  bodies of the web requests. They are removed before the data is sent to the model.
- **Trusted addresses**: the logs of your :ref:`trusted addresses <trusted-ips>` are
  marked as yours, so Inspektor does not report your own scanner as an attacker.

For a campaign, Inspektor sees what the campaign page shows: status, link
confidence, attribution, detections and MITRE ATT&CK techniques, members per
stage, shell pace, merges, splits and recent members. It presents a grouping with
loose links as tentative, and reports ``Agentic tradecraft`` and the shell pace as
hints, never as proof. When it looks up a campaign that was merged, it follows the
move to the campaign that absorbed it.

.. _enabling-inspektor:

Enabling Inspektor
------------------

Inspektor ships as an optional container guarded by the Docker Compose profile
``inspektor``. Enable, reconfigure or disable it at any time from the manager CLI:

.. code-block:: text

   manager [3 active] > inspektor

The command walks you through the configuration:

.. code-block:: text

   [?] Enable Inspektor AI analyst? [y/N] y
   Bedrock API key:
   AWS Region [us-east-1]:
   Bedrock Model ID [default: Claude Sonnet 5.5]:

The key stays hidden while you paste it. When Inspektor is already configured, press
Enter to keep the current key, region or model, and type ``default`` at the model
prompt to go back to the default model.

Create the API key in the AWS console under **Amazon Bedrock › API keys**. The key
is written to the manager ``.env`` file (``chmod 600``) as
``AWS_BEARER_TOKEN_BEDROCK``, together with ``COMPOSE_PROFILES=inspektor``, and the
``melissae_inspektor`` container is built and started. Answering ``N`` removes the
profile and the key, and stops the container.

.. warning::

   The API key is stored on the manager host in the ``.env`` file. Give it access
   to Bedrock only, prefer a key with an expiry date, and keep the file readable
   only by the deploying user. Short-term keys expire within hours: use a
   long-term key, and re-run ``inspektor`` when you rotate it.

.. note::

   Inspektor no longer accepts an AWS access key pair. On an upgraded manager,
   ``start`` removes ``AWS_ACCESS_KEY_ID``, ``AWS_SECRET_ACCESS_KEY`` and
   ``AWS_SESSION_TOKEN`` from ``.env`` and asks you to run ``inspektor`` if no API
   key is set.

Configuration
-------------

Runtime settings live in ``manager/inspektor/config.yml``:

.. code-block:: yaml

   mongo:
     uri: "mongodb://melissae_mongo:27017"
     db: "melissae"

   bedrock:
     region: "us-east-1"
     model_id: ""
     max_tokens: 16000

   inspektor:
     killchain_limit: 200

The API key, region and model id provided through the CLI are injected as
environment variables (``AWS_BEARER_TOKEN_BEDROCK``, ``AWS_REGION``,
``BEDROCK_MODEL_ID``); the region and the model id take precedence over the file.

.. note::

   Re-run the ``inspektor`` command to change the model; values in ``.env`` override
   ``config.yml``.

.. _inspektor-model:

Choosing a Model
----------------

When no model is set, Inspektor uses **Claude Sonnet 5.5**, through the **inference
profile** of your region:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Region
     - Model ID
   * - ``us-*``
     - ``us.anthropic.claude-sonnet-5-5``
   * - ``us-gov-*``
     - ``us-gov.anthropic.claude-sonnet-5-5``
   * - ``ca-*``
     - ``ca.anthropic.claude-sonnet-5-5``
   * - ``eu-*``
     - ``eu.anthropic.claude-sonnet-5-5``
   * - Japan (``ap-northeast-1``, ``ap-northeast-3``)
     - ``jp.anthropic.claude-sonnet-5-5``
   * - Australia (``ap-southeast-2``, ``ap-southeast-4``)
     - ``au.anthropic.claude-sonnet-5-5``
   * - Any other region
     - ``global.anthropic.claude-sonnet-5-5``

A regional profile keeps the requests in that part of the world. The ``global`` one can
send them to any AWS region.

You can enter the ID of another model that supports tool use. The model must be
available to your AWS account. Most recent models need an inference profile ID, with its
region prefix, and refuse the bare model ID.

- **Temperature**: recent Claude models refuse this setting, so it is not sent unless you
  add ``temperature`` under ``bedrock`` in ``config.yml``. Only do so for a model that
  accepts it.
- **Retired models**: AWS stops serving old models. ``start``, ``update`` and the
  ``inspektor`` command warn you when the configured one is in the list of retired
  models, and the Inspektor page says so too.

Troubleshooting
---------------

When Amazon Bedrock refuses the requests, the Inspektor page says why:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Message on the page
     - Fix
   * - *AWS has retired this model*
     - Run ``inspektor`` again and press Enter at the model prompt to use the default model
   * - *This AWS account has no access to the model*
     - Open the model in the Amazon Bedrock console and request access, or choose another
       one
   * - *This model cannot be called from the configured region*
     - The model needs an inference profile that matches the region. Run ``inspektor``
       again and type ``default``, or enter another ID (see :ref:`inspektor-model`)
   * - *Amazon Bedrock rejected the API key*
     - The key is wrong, expired or revoked. Create a new one and run ``inspektor`` again
   * - *The model rejects the temperature setting*
     - Remove ``temperature`` from ``manager/inspektor/config.yml``, then restart the
       manager

When the model itself declines a request, the chat asks you to rephrase it or narrow it
down. For any other failure, the chat shows *"Inspektor could not process this request"*
and the cause is in the container logs (look for the ``Chat turn failed:`` line):

.. code-block:: bash

   docker logs melissae_inspektor --tail 30

Neither sensors nor logs are required for Inspektor to answer: these errors come
from the Bedrock side (model access or model ID), not from the data.

.. _using-inspektor:

Using Inspektor
---------------

Once enabled, Inspektor is available from the **Inspektor** page of the dashboard.
The sidebar entry is always visible; while Inspektor is not usable, the page
shows a setup guide instead of the chat. The guide adapts to what is missing:

- **Not set up**: the container is not running. Three steps: run
  ``./melissae-manager.sh inspektor`` from ``manager/`` (with a copy button),
  answer ``y`` and paste a Bedrock API key, then come back to the page.
- **API key missing**: the container runs without a key; run ``inspektor`` again
  and enter one.
- **Starting**: the container and the key are there and Inspektor is loading its
  tools.

Three status checks (container, API key, agent) show where the setup stands. The
page checks again on its own (every 5 seconds while Inspektor starts, every 30
seconds otherwise, only while the tab is visible) and opens the chat by itself
as soon as Inspektor is ready. **Check again** forces an immediate check.

- **Chat** — ask about attackers, alerts, kill-chains or the overall network state
  and get grounded, technical answers. Inspektor runs only when you ask; you can
  leave the page while it thinks and you will be notified when it answers. Every
  reply ships with a collapsible **Thinking** panel that lists each reasoning
  step, the tool that was called, its input arguments and the (truncated) output
  Inspektor observed, so its conclusions remain fully auditable. Inspektor remembers the
  last 20 messages of the conversation: in a long one, repeat what matters.
- **Generate report** — produce a full threat briefing over the whole honeypot
  network, **exportable to PDF**. The briefing always has the same sections
  (posture, key findings, top attackers, campaigns, untracked activity,
  recommended actions); its posture is **Critical** when an attacker progressed
  (login, post-compromise command, CVE exploitation or ICS write), **Elevated**
  for malicious or suspicious activity without progression, and **Calm**
  otherwise. The latest briefing is stored and shown again when you come back to
  the page.
- **Skills** — the **Skills** page of the dashboard, in the same **AI** section,
  shows every procedure and the tools it uses.
