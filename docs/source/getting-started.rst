Getting Started
===============

Prerequisites
-------------

Both the manager and the sensors must run a **Debian-based** Linux distribution (Debian, Ubuntu).

The manager installation automatically installs:

- ``ca-certificates``, ``curl``, ``cron``
- ``openssl`` (PKI generation)
- ``apache2-utils`` (``htpasswd`` for the dashboard login)
- ``python3-pymongo``, ``python3-yaml`` (used by the cron scripts)
- Docker CE + Docker Compose plugin (if not already present)

The sensor installation automatically installs:

- ``ca-certificates``, ``curl``, ``jq``, ``openssl``, ``python3``, ``iptables``
- `uv <https://docs.astral.sh/uv/>`_ (Python package manager)
- Docker CE + Docker Compose plugin (if not already present)

.. note::

   Both machines need **root access** (``sudo``): the install scripts configure system services (Docker, SSH, cron, systemd, iptables).

Manager Installation
--------------------

Clone the repository on the **manager server**:

.. code-block:: bash

   git clone https://github.com/ilostmypassword/Melissae.git
   cd Melissae/manager/
   chmod +x melissae-manager.sh

Launch the interactive console and run ``install``:

.. code-block:: bash

   ./melissae-manager.sh
   manager [0 active] > install

The installer performs the following steps:

1. **System packages**: installs the prerequisites listed above.

2. **PKI initialization**: prompts for the Certificate Authority identity. This CN appears in every TLS certificate, so prefer a neutral name that does not reveal the deployment as a honeypot:

   .. code-block:: text

      CA Common Name [manager.local CA]:
      CA Organization (optional, leave blank to omit):

   The installer then generates:

   - the CA key: ECDSA P-384, stored in ``pki/ca/ca.key`` (mode 600);
   - the CA certificate: 10-year validity, subject built from your inputs (``CN``, optional ``O``);
   - an OpenSSL configuration, serial file, index and an empty CRL for future issuance and revocation.

3. **Manager certificate**: the installer detects the machine's IP and hostname, then asks:

   .. code-block:: text

      Manager certificate configuration
        Detected IP:       192.168.1.10
        Detected hostname: manager.local

      Public FQDN or IP (e.g. manager.example.com) [192.168.1.10]:

   Enter an IPv4 address or a hostname, without ``https://`` and without a port: the installer asks again otherwise. A client + server certificate is generated with SANs covering the FQDN or IP entered, the detected IP (when different), ``localhost`` and ``127.0.0.1``.

4. **Dashboard credentials**: prompts for a username (default: ``melissae``) and a password, saved to ``dashboard/conf/htpasswd`` with bcrypt. The password is read from stdin and never appears on the command line.

5. **Inspektor (optional)**: asks whether to enable the AI analyst. Answer ``N`` (default) to skip it; you can enable it later with the ``inspektor`` command. See `Enabling Inspektor (optional)`_ below.

6. **Cron jobs**: adds three scheduled tasks to the user's crontab (rule engine, health poller, log purge). See :ref:`Scheduled Jobs <scheduled-jobs>`.

After installation, add your user to the Docker group and apply the change:

.. code-block:: bash

   sudo usermod -aG docker $USER
   newgrp docker

Then start the manager stack:

.. code-block:: text

   manager [0 active] > start

This brings up 3 containers:

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - Container
     - Port
     - Role
   * - ``melissae_mongo``
     - 127.0.0.1:27017
     - MongoDB data store (local only)
   * - ``melissae_api``
     - 127.0.0.1:5000
     - Flask REST API (local only)
   * - ``melissae_dashboard``
     - 0.0.0.0:443, 0.0.0.0:8443
     - Nginx: serves the dashboard (:443) and terminates mTLS for the sensors (:8443)

.. note::

   A fourth, optional container, ``melissae_inspektor`` (internal port ``8088``), is added when the AI analyst is enabled. See `Enabling Inspektor (optional)`_ below.


Sensor Enrollment
-----------------

Enrollment takes two steps: generate a token on the manager, then use it on the sensor.

Step 1: Generate the token (manager)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: text

   manager [3 active] > enroll my-sensor 192.168.1.50

This command:

- validates the sensor name (letters, digits, hyphens and underscores only) and its host (IPv4 address or hostname);
- generates a client + server certificate for the sensor (SANs: sensor host, ``localhost``, ``127.0.0.1``);
- creates a one-time enrollment token (64 hex characters, **10-minute TTL**);
- registers the sensor in MongoDB with the ``pending`` status.

When the name already has a certificate, ``enroll`` asks for a confirmation (``yes``): the old certificate is revoked, and that sensor stops sending events until it is installed again with the new token.

It prints the exact command to run on the sensor:

.. code-block:: text

   [✓] Enrollment token generated (expires in 10 minutes)

      Run this on the sensor:

      ./melissae-sensor.sh install https://192.168.1.10:8443 a1b2c3d4... sha256//AbCd...=

The last argument is the **pin** of the manager's public key. The sensor refuses to enroll with a server whose key does not match it, which protects the enrollment against interception.

Step 2: Install the sensor
^^^^^^^^^^^^^^^^^^^^^^^^^^

On the **sensor server**, clone the repository:

.. code-block:: bash

   git clone https://github.com/ilostmypassword/Melissae.git
   cd Melissae/sensor/
   chmod +x melissae-sensor.sh

Launch the console and paste the ``install`` line printed by ``enroll``:

.. code-block:: bash

   ./melissae-sensor.sh
   sensor:? [0 active] > install https://192.168.1.10:8443 a1b2c3d4... sha256//AbCd...=

.. danger::

   Unless the admin SSH port was already moved off 22, the installer moves it to a random port between 20000 and 30000, so that port 22 is free for the SSH honeypot. **Write this port down**: it is displayed at the end of the installation and you need it to reconnect to the server.

The sensor installer performs the following steps:

1. **System packages**: installs the prerequisites listed above.

2. **Python environment**: installs uv, creates a virtual environment in ``daemon/.venv`` and installs the daemon's dependencies.

3. **Docker**: installs Docker CE + the Compose plugin if not already present.

4. **Enrollment**: sends ``POST /api/enroll`` with the one-time token, after checking the manager's public key against the pin. The response contains the sensor certificate, its key and the CA certificate, saved in ``sensor/certs/`` (key mode 600). The installer checks that the certificate is signed by the CA and matches the key. On the manager, the sensor switches from ``pending`` to ``enrolled``.

5. **Configuration**: writes ``sensor/config/config.yml`` (mode 600):

   .. code-block:: yaml

      sensor_id: "my-sensor"

      manager:
        url: "https://192.168.1.10:8443"
        ca_cert: "/path/to/sensor/certs/ca.crt"
        expected_cn: "192.168.1.10"

      sensor:
        cert: "/path/to/sensor/certs/sensor.crt"
        key: "/path/to/sensor/certs/sensor.key"
        health_port: 8444

      push:
        interval_seconds: 10
        batch_size: 500
        retry_max_seconds: 300

      buffer:
        db_path: "/path/to/sensor/data/buffer.db"
        max_size_mb: 512

      logs_dir: "/path/to/sensor/logs"
      state_path: "/path/to/sensor/data/parser_state.json"

      modules:
        ssh:
          enabled: true
          log_path: "ssh/sshd.log"
        ftp:
          enabled: true
          log_path: "ftp/vsftpd.log"
        http:
          enabled: true
          log_path: "web/access.log"
        modbus:
          enabled: true
          log_path: "modbus/modbus.log"
        mqtt:
          enabled: true
          log_path: "mqtt/mosquitto.log"
        telnet:
          enabled: true
          log_path: "telnet/auth.log"
        cve-2026-24061:
          enabled: false
          log_path: "telnetd/auth.log"
        cve-2021-41773:
          enabled: false
          log_path: "httpd/access.log"
        cve-2025-55182:
          enabled: false
          log_path: "nextjs/access.log"
        mcp:
          enabled: false
          log_path: "mcp/access.log"
        mysql:
          enabled: false
          log_path: "mysql/access.log"
        redis:
          enabled: false
          log_path: "redis/access.log"

   No module is enabled on a new sensor: you choose them in the next step. When you run ``install`` again on a sensor, its enabled modules stay enabled. ``expected_cn`` is the CN of the manager certificate: the sensor only accepts remote commands from it.

6. **mTLS test**: sends a test request to ``/api/ingest`` with the new certificate. An HTTP 405 confirms that the mTLS channel works. An HTTP 400 or 403 means that the manager refuses the certificate (see :ref:`certificate-refused`).

7. **Egress firewall**: installs an iptables chain that drops every connection opened from the shell honeypots' network (``melissae-sh0``), so an attacker cannot use them to attack other hosts. On systemd hosts, two units are installed: ``melissae-egress.service`` re-applies the firewall at boot, before Docker, and ``melissae-sensor.service`` runs the daemon.

8. **Persona**: draws the decoy identity of this sensor (accounts, hostname, web page, database, FTP passive ports, logs location) and saves it to ``sensor/.env`` (mode 600). Run ``persona`` to see it. See :ref:`sensor-persona`.

9. **Admin SSH port**: see the warning above. You are asked whether to restart SSH immediately.


.. _configuring-modules:

Choosing the Modules
--------------------

No module is enabled on a new sensor. Enable the ones you want before starting it:

.. code-block:: text

   sensor:my-sensor [0 active] > list                         # Available modules and their state
   sensor:my-sensor [0 active] > enable ssh ftp telnet http   # Enable several modules at once
   sensor:my-sensor [0 active] > enable mcp                   # Fake MCP server for AI agents
   sensor:my-sensor [0 active] > enable mysql redis           # Databases
   sensor:my-sensor [0 active] > enable cve-2021-41773        # Enable a CVE decoy
   sensor:my-sensor [0 active] > disable ftp                  # Disable a module

.. warning::

   Modules that bind the same host port cannot run together: ``telnet`` and ``cve-2026-24061`` both use port 23, ``http`` and ``cve-2025-55182`` both use port 80. ``enable`` warns about the conflict and ``start`` refuses to run until one of them is disabled. A module that you disable keeps running, and keeps its port, until you run ``stop <module>``.

.. tip::

   Enable ``ssh``, ``telnet``, ``mysql`` or ``redis`` next to ``http`` or ``mcp``: these two give away an account that only the other four accept (see :ref:`bait-account`).

.. warning::

   The CVE decoys reproduce real vulnerabilities and give the attacker code execution inside their container. Deploy them only on machines **fully isolated** from your production infrastructure. They run with dropped capabilities, a read-only root filesystem, resource limits and on the isolated ``melissae_shells`` network (``172.30.1.0/24``), without outbound access.

Starting Services
-----------------

**Manager**: starts MongoDB, the Flask API and the Nginx/dashboard container.

.. code-block:: text

   manager [0 active] > start

**Sensor**: applies the egress firewall, then starts the enabled honeypots and the sensor daemon.

.. code-block:: text

   sensor:my-sensor [0 active] > start

When no module is enabled, ``start`` says so and stops there. The first ``start`` builds the images. Allow several minutes: the SSH, Telnet and FTP servers are built from the sources of the distribution, so that they can record the login attempts (see :ref:`password-capture`).

The shell honeypots are never started if the egress firewall cannot be applied. ``start`` ends with an error when a service or the daemon could not start: ``status`` shows which one. On the first ``start``, the raw logs move to the persona's ``LOGS_ROOT`` and ``sensor/logs`` becomes a link to it. When the code changed since the images were built (after a ``git pull``, for example), ``start`` rebuilds them before starting the modules. The sensor daemon runs on the host (through ``melissae-sensor.service`` when systemd is available, otherwise in the background with ``nohup``). It:

- parses the raw logs of the honeypots (incremental, hash-based deduplication);
- buffers the events in a local SQLite database (up to 512 MB);
- pushes batches (up to 500 events or 3 MB) to ``POST /api/ingest`` every 10 seconds over mTLS;
- exposes the health and command endpoint on port 8444 for the manager;
- keeps reading the logs when the manager is unreachable, and retries less and less often (up to every 5 minutes).

Accessing the Dashboard
-----------------------

The dashboard is served over HTTPS on port 443 with the manager's certificate:

.. code-block:: text

   https://<manager-ip>/

Sign in with the credentials set during ``install``. Your browser shows a security warning because the certificate is signed by Melissae's internal CA; import ``pki/ca/ca.crt`` into your browser's trust store to remove it.

.. note::

   Port **8443** is reserved for the sensors (enrollment and ingestion). Do not use it in a browser.

.. tip::

   After starting the sensor, check that it registered on the manager:

   .. code-block:: text

      manager [3 active] > sensors

   A sensor goes through the following statuses:

   - ``pending``: the token was generated, the sensor has not enrolled yet.
   - ``enrolled``: the sensor completed ``/api/enroll``, the manager has not polled it yet.
   - ``healthy`` / ``degraded`` / ``unreachable``: written by the health poller (``scripts/health_poller.py``, every minute), which queries ``GET https://<sensor>:8444/health`` over mTLS. Log pushes do **not** update the status. A sensor is not reported unreachable during the 15 minutes that follow its enrollment, the time to finish the installation.

   The sensor should turn ``healthy`` within about a minute after the daemon starts. If it stays ``unreachable``, see :ref:`sensor-unreachable`.

.. image:: overview.png
   :alt: Dashboard overview
   :align: center

.. _sensor-unreachable:

Troubleshooting an unreachable sensor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Two network flows must be open:

- **Sensor → manager**: TCP ``8443`` (enrollment and ingestion).
- **Manager → sensor**: TCP ``8444`` (health and commands), towards the sensor's **public IP**.

On cloud providers (AWS security group, Lightsail firewall…), allow the manager's **public** IP on port ``8444`` of the sensor, not its private IP.

Run the poller by hand on the manager to see the exact error:

.. code-block:: bash

   python3 scripts/health_poller.py

- ``timed out``: a firewall drops the traffic.
- ``Connection refused``: the path is open but the sensor daemon is stopped; run ``start`` on the sensor.
- ``health report too slow``: the sensor accepted the connection but did not finish its answer within 10 seconds; check its load and the network.
- ``this address belongs to another sensor: <name>``: the machine was enrolled again under another name. Remove the name that is no longer used with ``revoke``. If both sensors exist, one of them was enrolled with the wrong address: enroll it again with its own.

On the sensor, ``test-connection`` checks the mTLS channel to the manager and ``daemon-log`` shows the daemon's own log.

.. _certificate-refused:

Troubleshooting a refused certificate
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A sensor certificate is valid for one year. Once it has expired or been revoked, ``test-connection`` says *Certificate refused by the manager* and the events wait in the sensor's buffer. Nothing is lost as long as the buffer is not full (512 MB).

1. On the manager, run ``certs list`` to see the expiry dates, then ``certs renew <sensor-name>``. If the certificate was revoked, run ``enroll <sensor-name> <host>`` instead.
2. On the sensor, paste the ``install`` line that was printed. The daemon restarts with the new certificate, and the waiting events are then sent.

Next Steps
----------

Once the first sensor is healthy, these options are worth a minute. Each one is a command on the manager:

- ``trusted add <ip|range>``: your own scanners and monitoring stop raising alerts (see :ref:`trusted-ips`).
- ``webhook set``: receive the alerts in Discord, Slack or any JSON endpoint (see :doc:`notifications`).
- ``tokens create <name>``: give another tool read-only access to the attackers and campaigns (see :doc:`api`).

.. _upgrading-to-2-17:

Upgrading to 2.17
-----------------

v2.17 updates in place from v2.10 and later:

1. On the manager, run ``update`` and accept the restart.
2. On every sensor, run ``update`` and accept the restart. The images of the decoys are rebuilt, some of them from the sources of the distribution: allow several minutes per sensor, and make sure it has Internet access. The decoys are stopped during the build. The persona, the logs and the buffer are kept.
3. Leave each console (``exit``) and open it again: the one that ran ``update`` still has the old commands.

Update the manager **before** the sensors: a sensor in 2.17 only answers on port 8444 to a manager in 2.17, or to one that calls from the address written in its settings. Until then, its status and the remote commands may not work, but its events still arrive. There is nothing to migrate and the sensors do not need to be enrolled again. If you come from an older version than v2.16, read the sections below too: the passwords tried by attackers, for example, are recorded since v2.12. Know what changes:

- **Your enabled modules do not change**, and neither do the page of your web decoy and its secrets file. The new decoys stay off until you enable them.
- **New decoys**: to use the databases, open ports 3306 and 6379 in the sensor's firewall, then run ``enable mysql redis`` and ``start`` once the console is open again (see :ref:`mysql-decoy` and :ref:`redis-decoy`). A sensor that already runs its own MySQL or Redis on these ports cannot use them.
- **Memory**: MySQL is the heaviest decoy. Allow about 200 MB of memory for the two databases when idle, up to 1 GB under load.
- **New persona values**: each sensor draws a MySQL account and the application behind its web site. When the web decoy already exposes an ``.env`` file, the account written in it is taken over, and MySQL accepts it. Run ``persona`` to see them.
- **The decoys show other details**: the network of the shell honeypots gets new addresses, the ``mcp`` decoy offers its data under other names, and the ``modbus`` decoy becomes one device that no longer changes at each start. This happens once.
- **Twenty new rules** (MLS033 to MLS052) apply to the events received from now on, and several older ones match more precisely. MLS028 also covers the database account of the secrets file, and MLS030 the files written by MySQL.
- **Scores change**: the bonus of the ``low`` and ``medium`` rules is limited to 15 points, and a few rules weigh more or less than before (see :ref:`how-scoring-works`). An address that only scanned for a long time can go from malicious to suspicious.
- **Rules of your own**: if some of your files are named ``MLS033.yml`` to ``MLS052.yml``, rename them and change their ``id`` before the ``update``, otherwise it stops (see :ref:`authoring-rules`).
- **Manager already in 2.17**: the last fifteen rules (MLS038 to MLS052) were added after the first release of this version. If the *Detection rules* tab shows 37 rules, run ``update`` again on the manager. The sensors have nothing to update.

.. _upgrading-to-2-16:

Upgrading to 2.16
-----------------

These are the changes of v2.16, if you come from an older version. Follow the steps of :ref:`upgrading-to-2-17`, which bring you to the current version directly. Know what changes:

- **Your enabled modules do not change**, and neither does the page of your web decoy.
- **The web decoy leaves a secrets file** within reach of scanners, with the bait account inside (see :ref:`web-lure`). Run ``persona`` to see which one was drawn. If you expose your own website, or do not want this file, add ``WEB_LURE=none`` to ``sensor/.env`` before the ``update``.
- **The web decoy records more**: the bodies of the requests and, on the sensors whose site is ``portal``, the accounts tried on the sign-in page. ``RECORD_PASSWORDS=no`` turns off the bodies and the passwords.
- **Dropped files are identified** on the SSH, Telnet and FTP decoys (see :ref:`file-capture`). The files already in ``modules/ftp/server/`` are not read again.
- **Three new rules** (MLS030 to MLS032) apply to the events received from now on. MLS030 gives 80 points to whoever drops a program or a script, so expect higher scores.
- **The two Apache containers are gone**: nginx serves the site by itself, and a small ``melissae_web`` container handles the sign-in page. The update removes the old ones.

.. _upgrading-to-2-15:

Upgrading to 2.15
-----------------

These are the changes of v2.15, if you come from an older version. Follow the steps of :ref:`upgrading-to-2-17`, which bring you to the current version directly. Know what changes:

- **Your enabled modules do not change.** The new decoy stays off until you enable it.
- **New decoy**: to use the MCP server, open port 8000 in the sensor's firewall, then run ``enable mcp`` and ``start mcp`` once the console is open again. Enable ``ssh`` or ``telnet`` on the same sensor too, otherwise the bait account cannot be used (see :ref:`mcp-decoy`).
- **Bait account**: each sensor draws its own the first time the new console starts the modules. Run ``persona`` to see it.
- **Four new rules** (MLS026 to MLS029) apply to the events received from now on. MLS029 looks for AI tool configuration files in web requests, so it can raise alerts even without the MCP decoy.
- **MLS005** now counts the requests for ``.json``, ``.jsp`` and ``.jsf`` paths. It used to ignore them as static files, so a few more web scans are reported.
- **Attacker profile**: the *Shell sessions* tab is now called *Sessions*, because it also shows the MCP tool calls.
- **Manager installed as root**, or by a user whose id is not 1000: run ``restart`` once in the new console before the next ``enroll``. It gives the API access to the keys that it delivers to the sensors.

.. _upgrading-to-2-14:

Upgrading to 2.14
-----------------

These are the changes of v2.14, if you come from an older version. Follow the steps of :ref:`upgrading-to-2-17`, which bring you to the current version directly. Know what changes:

- **Your enabled modules do not change.** Only a new sensor starts without any module.
- **New decoy**: to use React2Shell, run ``enable cve-2025-55182`` then ``start cve-2025-55182`` once the console is open again. It uses port 80, like ``http``: on a sensor that runs ``http``, first run ``stop http`` and ``disable http``.
- **Probes of port scans** are readable: the bytes that cannot be displayed are written as ``\x16`` instead of being removed. The events already recorded keep their old form.
- **MLS018** only covers the two Apache CVEs. The commands run through React2Shell raise MLS025.

.. _upgrading-to-2-13:

Upgrading to 2.13
-----------------

These are the changes of v2.13, if you come from an older version. Follow the steps of :ref:`upgrading-to-2-17`, which bring you to the current version directly. Know what changes:

- **More commands are recorded** by the SSH, Telnet and CVE-2026-24061 decoys: those sent without a terminal (``ssh host 'command'``), scripts sent to the shell, what follows ``sh``, repeated commands, and the one still running when the session ends (see :ref:`command-recording`). Expect more MLS009 and MLS015 alerts, and higher scores for some attackers.
- **More Telnet attempts are recorded**: the decoys close the connection after one failed login, so that brute-force tools send every password of their list. Up to v2.12.1, the decoys missed most of the passwords tried by tools such as hydra.
- **Incomplete rules no longer run.** If you wrote your own rules, open *Alerts › Detection rules* after the update: a rule whose query lacks a term or a parenthesis used to match more events than intended, and is now marked *Not evaluated* with the reason. The built-in rules are not affected.
- **Decoy accounts**: up to v2.12, a sensor whose persona drew ``operator`` or ``backup`` refused every SSH and Telnet login, even with the right password. These accounts now work, so that sensor can start to see successful logins.
- **Passwords set by hand**: if you changed ``SHELL_PASSWORD`` or ``FTP_PASSWORD`` in ``sensor/.env`` and Docker Compose would alter the value (``$``, ``#`` or ``\``), ``start`` stops and asks you to write it between single quotes (see :ref:`sensor-persona`).
- **Scripts**: the sensor commands can be run without the console (``./melissae-sensor.sh status``), and more commands of both CLIs end with an error code when they fail. Check the scripts that call them.

.. _upgrading-to-2-12:

Upgrading to 2.12
-----------------

These are the changes of v2.12, if you come from v2.10 or v2.11. Follow the steps of :ref:`upgrading-to-2-17`, which bring you to the current version directly. Know what changes:

- **Passwords are recorded** by the SSH, Telnet and FTP decoys, as soon as a sensor is updated. To keep only the usernames, add ``RECORD_PASSWORDS=no`` to ``sensor/.env`` before the ``update`` (see :ref:`password-capture`).
- **Campaigns** can now link attackers that try the same rare username and password pair, so new campaigns can appear.
- **Inspektor** has a new default model, Claude Sonnet 5.5. AWS has retired the previous default (Claude 3.5 Sonnet): if you use it, ``start`` and the Inspektor page say so. Run ``inspektor`` again and press Enter at the model prompt. A ``temperature`` left in ``inspektor/config.yml`` is refused by recent models: remove it.
- **STIX exports** now have stable identifiers. Bundles exported by older versions had random ones, so remove those objects from your threat intelligence platform before you import a new bundle, or they will be there twice.
- **Network operators** (AS) appear at once for new attackers. The older ones are completed gradually, 200 per minute.
- **API**: the read-only API for other tools is under ``/api/v1/`` with its own tokens (see :doc:`api`). If a script used the dashboard routes with the dashboard login, move it there.
- **Expired sensor certificates** no longer make a sensor lose its events (see :ref:`certificate-refused`).

.. _upgrading-to-2-11:

Upgrading to 2.11
-----------------

These are the changes of v2.11, if you come from v2.10. The steps are those of :ref:`upgrading-to-2-15`, which brings you to the current version directly:

1. On the manager, run ``update`` and accept the restart.
2. On every sensor, run ``update`` and accept the restart. The decoys are created again with their new memory, process and log limits (see :ref:`decoy-limits`). The persona, the logs and the buffer are kept.
3. Leave each console (``exit``) and open it again: the one that ran ``update`` still has the v2.10 commands.

There is nothing to migrate and the sensors do not need to be enrolled again. Know what changes:

- **Five new rules** (MLS019 to MLS023) apply to the events received from now on, not to the past ones. MLS012 now detects Nmap on every protocol, not only HTTP.
- **Campaigns** show their confidence, detections, pace and evolution from the first clustering after the update. Members of a campaign with loose links no longer get the score boost, so some verdicts can go down.
- **Settings are checked**: a value out of range is replaced by the default. If you keep logs for more than 3650 days, note that ``MELISSAE_LOG_RETENTION_DAYS`` above that limit now means 30 days: lower it **before** updating.
- **Manager certificate**: it is valid for one year. ``certs renew manager`` renews it without enrolling the sensors again (see :doc:`cli-reference`).

.. _upgrading-to-2-10:

Upgrading to 2.10
-----------------

v2.10 and later update in place from v2.9. These steps bring you to the current version directly; read :ref:`upgrading-to-2-11`, :ref:`upgrading-to-2-12`, :ref:`upgrading-to-2-13`, :ref:`upgrading-to-2-14` and :ref:`upgrading-to-2-15` too for what they change.

1. On the manager, run ``update``. On the next rule engine run (within a minute), a one-time migration cleans up the CVE-2026-24061 history: failed logins on the decoy lose their ``cve`` field and the MLS001 alerts they raised are deleted, then the verdicts are recalculated. Attackers that only brute forced the decoy keep their other detections (MLS013 for a Telnet brute force).
2. On every sensor, **leave the console**, pull the code, and start the new console before updating. The v2.9 console cannot build the new images because the sensor has no persona yet:

   .. code-block:: text

      sensor:my-sensor [6 active] > exit
      $ git pull --ff-only
      $ ./melissae-sensor.sh
      sensor:my-sensor [6 active] > update

   The new console draws the persona, moves the raw logs to its ``LOGS_ROOT``, renames the CVE decoy log folders (``cve/CVE-2026-24061`` → ``telnetd``, ``cve/CVE-2021-41773`` → ``httpd``) without reading them again, and rebuilds the images. If an ``update`` from the old console already failed, the same steps fix it: ``start`` also rebuilds images that are older than the code.
3. Open the FTP passive range shown by ``persona`` in each sensor's firewall, and set ``FTP_PASV_ADDRESS`` in ``sensor/.env`` when the sensor sits behind NAT (see :ref:`sensor-persona`).

After the update, the accounts of v2.9 (``user:admin``, ``admin:telnet``, ``ftpuser:ftppass``) no longer work on the decoys: each sensor has its own.

.. _upgrading-to-2-9:

Upgrading to 2.9
----------------

v2.9 updates in place from v2.8:

1. On the manager, run ``update``. It pulls the code, rebuilds the containers and offers to restart them. The API now mounts ``manager/inspektor`` read-only to serve the skills.
2. On every sensor, run ``update``. The sensors need it for the fixed FTP module (stable sessions, working uploads, one event per transfer) and the new log parser.
3. If Inspektor is enabled, run ``inspektor`` on the manager and enter an Amazon Bedrock **API key**. The AWS access keys are no longer used: the next ``start`` removes them from ``.env``.

Campaigns need no setup: the first clustering starts within a minute of the update, over the last 30 days of logs, then runs every ten minutes. ``campaigns`` shows when it last ran.

.. _upgrading-to-2-8:

Upgrading to 2.8
----------------

v2.8 is a clean break from v2.7. Plan a fresh installation rather than an in-place update:

- **Agents are now sensors.** The ``agent/`` folder is now ``sensor/``, ``melissae-agent.sh`` is now ``melissae-sensor.sh``, the CLI commands are ``sensors``, ``sensor-exec`` and ``sensor-logs``, and the API and the database use ``sensor_id``. Install every sensor again from ``sensor/`` and enroll it with a new token. Events stored by 2.7 are not linked to a sensor.
- **Enrollment takes a third argument**, the manager pin printed by ``enroll``.
- **Rebuild the module images** (``stop``, ``build``, then ``start`` on each sensor) to get the hardened SSH and Telnet modules and the new ``cve-2021-41773`` decoy.
- **The dashboard API is rate limited** and answers ``429`` over the limit (see :doc:`architecture`). Scripts that poll the API should retry with a delay.
- **Old dashboard links still work**: ``/threats``, ``/map``, ``/rules`` and ``/stats/*`` redirect to the new pages.

Enabling Inspektor (optional)
-----------------------------

**Inspektor** is the optional AI threat analyst. It is **disabled by default** and requires an Amazon Bedrock **API key** with access to the model. Enable it at any time from the manager CLI:

.. code-block:: text

   manager [3 active] > inspektor

The command prompts for your Bedrock API key (created in the AWS console under **Amazon Bedrock › API keys**), the region and the model, saves them to the manager ``.env`` file (mode 600) with the ``inspektor`` Docker Compose profile, then builds and starts the ``melissae_inspektor`` container:

.. code-block:: text

   [?] Enable Inspektor AI analyst? [y/N] y
   Bedrock API key:
   AWS Region [us-east-1]:
   Bedrock Model ID [default: Claude Sonnet 5.5]:

Press Enter at the model prompt to use the default one, Claude Sonnet 5.5. Run ``inspektor`` again to reconfigure or disable it. Until it is configured, the **Inspektor** page shows a setup guide. See :doc:`inspektor` for the full reference.

.. note::

   The Inspektor service listens on port ``8088`` on the internal Docker network only and is reached exclusively through the manager API. It is never exposed.
