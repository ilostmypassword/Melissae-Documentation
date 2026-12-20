Modules
=======

Every honeypot is a container, so contributors can add new modules easily. v2.9 ships **6 native modules** and **2 CVE decoys**. The manager runs 3 system containers (plus Inspektor when enabled) and each sensor runs its daemon on the host.

.. note::

   **Port conflict rule**: modules that bind the same host port cannot run together. ``telnet`` and ``cve-2026-24061`` both use port 23: ``enable`` warns about the conflict and ``start`` refuses to run until one of them is disabled.

Summary
-------

.. list-table::
   :header-rows: 1
   :widths: 16 28 12 14 30

   * - Module
     - Container(s)
     - Port
     - Network
     - Notes
   * - ``http``
     - melissae_proxy, melissae_apache1, melissae_apache2
     - 80
     - Default
     - Nginx reverse proxy + two Apache sites
   * - ``ssh``
     - melissae_ssh
     - 22
     - Isolated
     - Weak credentials by design, real shell
   * - ``ftp``
     - melissae_ftp
     - 21
     - Default
     - Weak credentials by design
   * - ``modbus``
     - melissae_modbus
     - 502
     - Default
     - PLC emulation
   * - ``mqtt``
     - melissae_mqtt
     - 1883
     - Default
     - Mosquitto broker
   * - ``telnet``
     - melissae_telnet
     - 23
     - Isolated
     - Weak credentials by design, real shell
   * - ``cve-2026-24061``
     - melissae_cve_2026_24061
     - 23
     - Isolated
     - Telnet authentication bypass, root shell
   * - ``cve-2021-41773``
     - melissae_cve_2021_41773
     - 8080
     - Isolated
     - Apache 2.4.49 path traversal + CGI command execution

System services:

.. list-table::
   :header-rows: 1
   :widths: 28 22 50

   * - Service
     - Port
     - Role
   * - melissae_mongo (manager)
     - 127.0.0.1:27017
     - Data store
   * - melissae_api (manager)
     - 127.0.0.1:5000
     - Flask API
   * - melissae_dashboard (manager)
     - 443, 8443
     - Dashboard (:443) + sensor enrollment and ingestion over mTLS (:8443)
   * - melissae_inspektor (manager, optional)
     - internal 8088
     - AI threat analyst
   * - Sensor daemon (host process)
     - 8444
     - Health and command endpoint, manager only

Shell Isolation & Log Integrity
-------------------------------

The modules that hand out a shell (``ssh``, ``telnet`` and both CVE decoys) run on the ``melissae_shells`` Docker network (``172.30.1.0/24``, bridge ``melissae-sh0``):

- **No outbound access**: the egress firewall (``melissae-firewall.sh``) drops every connection opened from this network, so a compromised honeypot cannot be used to attack other hosts or download payloads. The ``Sensors`` page shows its state for each sensor, and ``firewall status`` shows it on the sensor.
- **No container-to-container traffic** on the network.
- **Logs out of the attacker's reach**: the authentication log and ``/dev/log`` cannot be written by the session user, and the client IP comes from the connection itself, never from reverse DNS (an attacker controls their own PTR record).
- **Commands attributed to real logins**: the sensor accepts a shell command only from an IP that logged in to the same module within the last 24 hours, so forged lines in ``commands.log`` cannot blame an arbitrary address.

.. warning::

   ``cve-2026-24061`` hands out a real root shell inside its container, so nothing inside that container is safe from the attacker. Its events show what the attacker did, but they are not tamper-proof: an attacker can still replay commands under an IP that has logged in.

Event Format
------------

Every module produces events with the same core fields:

.. code-block:: json

   {
     "protocol": "ssh",
     "date": "2026-12-18",
     "hour": "10:00:00",
     "timestamp": "2026-12-18T10:00:00.123456Z",
     "ip": "203.0.113.7",
     "action": "Login failed",
     "user": "root",
     "port": 51022,
     "sensor_id": "dmz-paris-01"
   }

Optional fields: ``user``, ``path``, ``user-agent``, ``port``, ``status`` (HTTP status code), ``cve`` (CVE decoys) and ``kind`` (``command`` for a command typed in a shell or run through a CVE). ``sensor_id`` is added by the manager from the sensor's certificate. All of these fields can be searched in :ref:`MQL <mql>`.

Web
---

.. list-table::
   :header-rows: 1
   :widths: 20 30 30

   * - Type
     - Image
     - Container
   * - Proxy
     - nginx:1
     - melissae_proxy
   * - Web server
     - httpd:2.4-alpine
     - melissae_apache1, melissae_apache2

.. code-block:: json

   {
     "protocol": "http",
     "ip": "203.0.113.7",
     "action": "GET",
     "path": "/wp-login.php",
     "user-agent": "Mozilla/5.0"
   }

- The proxy and web server configuration lives in ``modules/web/conf``.
- Put the files of the website you want to expose in ``modules/web/server``.

SSH
---

.. list-table::
   :header-rows: 1
   :widths: 20 30 30

   * - Type
     - Image
     - Container
   * - SSH server
     - ubuntu:24.04 + OpenSSH
     - melissae_ssh

.. code-block:: json

   [
     {"protocol": "ssh", "ip": "203.0.113.7", "action": "Login failed", "user": "root", "port": 51022},
     {"protocol": "ssh", "ip": "203.0.113.7", "action": "Login successful", "user": "user", "port": 51040},
     {"protocol": "ssh", "ip": "203.0.113.7", "action": "uname -a", "kind": "command"}
   ]

- Credentials are set in ``modules/ssh/Dockerfile`` (default: ``user:admin``).
- Every command typed in the shell is logged as a ``kind: command`` event and shows up in the attacker's shell session replay.

FTP
---

.. list-table::
   :header-rows: 1
   :widths: 20 30 30

   * - Type
     - Image
     - Container
   * - FTP server
     - debian:bookworm-slim + vsftpd (built locally)
     - melissae_ftp

.. code-block:: json

   [
     {"protocol": "ftp", "ip": "203.0.113.7", "action": "Connection established"},
     {"protocol": "ftp", "ip": "203.0.113.7", "action": "Login failed", "user": "anonymous"},
     {"protocol": "ftp", "ip": "203.0.113.7", "action": "Login successful", "user": "ftpuser"},
     {"protocol": "ftp", "ip": "203.0.113.7", "action": "PUT /bot.sh (2048 bytes)", "user": "ftpuser"},
     {"protocol": "ftp", "ip": "203.0.113.7", "action": "DELETE /bot.sh", "user": "ftpuser"}
   ]

- Each transfer produces **one event** with its outcome: ``PUT /file (N bytes)`` or ``GET /file (N bytes)`` when it succeeds, ``(failed)`` when the server refuses it, and ``(refused)`` when the client never opened the data connection. Other commands are logged as ``LIST``, ``CD``, ``MKDIR``, ``RMDIR``, ``DELETE``, ``RENAME FROM`` / ``RENAME TO``, ``SITE``…
- Commands typed after a login are not counted as credential attempts.
- The folder shared with the container is ``modules/ftp/server``: uploaded files land in ``modules/ftp/server/ftpuser/``, which git ignores. The base configuration is ``modules/ftp/conf/vsftpd.conf``.
- Credentials are set in ``modules/ftp/Dockerfile`` (default: ``ftpuser:ftppass``).
- The server only supports **active mode** (``PORT``): passive mode is disabled, so a client that insists on it can log in but cannot list or transfer files.

Modbus
------

.. list-table::
   :header-rows: 1
   :widths: 20 30 30

   * - Type
     - Image
     - Container
   * - Modbus TCP server
     - python:3.11-slim
     - melissae_modbus

.. code-block:: json

   [
     {"protocol": "modbus", "ip": "203.0.113.7", "action": "Read request - Read Holding Registers"},
     {"protocol": "modbus", "ip": "203.0.113.7", "action": "Write attempt - Write Multiple Registers"}
   ]

- **PLC emulation**: Siemens S7-1200 (default) or Schneider Electric M340; change the profile in ``modules/modbus/Dockerfile``.
- **Randomized identifiers**: serial numbers and firmware versions change at each start.
- **Siemens profile**: S7-xxxxxx serials, V3.x–V4.x firmware, 1000 registers. **Schneider profile**: M340-xxxxx-X serials, V2.x–V3.x firmware, 2000 registers.
- Write attempts trigger rule MLS007 (ICS tampering).

MQTT
----

.. list-table::
   :header-rows: 1
   :widths: 20 30 30

   * - Type
     - Image
     - Container
   * - Mosquitto broker
     - eclipse-mosquitto:2
     - melissae_mqtt

.. code-block:: json

   [
     {"protocol": "mqtt", "ip": "203.0.113.7", "action": "Client connected"},
     {"protocol": "mqtt", "ip": "203.0.113.7", "action": "Subscribe to \"#\"", "user": "auto-1F2A"}
   ]

Telnet
------

.. list-table::
   :header-rows: 1
   :widths: 20 30 30

   * - Type
     - Image
     - Container
   * - Telnet server
     - ubuntu:24.04 + inetutils-telnetd
     - melissae_telnet

.. code-block:: json

   [
     {"protocol": "telnet", "ip": "203.0.113.7", "action": "Login failed", "user": "admin"},
     {"protocol": "telnet", "ip": "203.0.113.7", "action": "Login successful", "user": "admin"},
     {"protocol": "telnet", "ip": "203.0.113.7", "action": "cat /proc/cpuinfo", "user": "admin", "kind": "command"}
   ]

- Credentials are set in ``modules/telnet/Dockerfile`` (default: ``admin:telnet``).
- Raw logs are written to ``sensor/logs/telnet/`` (``auth.log`` and ``commands.log``).

CVE Decoys
----------

CVE decoys reproduce **specific, real-world vulnerabilities** to attract and detect targeted exploitation. Each one lives under ``modules/cve/<CVE-ID>/`` and its events carry a ``cve`` field, so ``cve:CVE-2026-24061`` or ``cve:CVE`` finds them in the search.

.. warning::

   The decoys give the attacker code execution inside their container. Deploy them only on dedicated machines, isolated from your production infrastructure.

CVE-2026-24061: Telnet authentication bypass
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Property
     - Value
   * - CVE
     - `CVE-2026-24061 <https://nvd.nist.gov/vuln/detail/CVE-2026-24061>`_
   * - CVSS
     - 9.8 CRITICAL
   * - CWE
     - CWE-88 Improper Neutralization of Argument Delimiters in a Command
   * - Affected
     - GNU inetutils telnetd ≤ 2.7
   * - Module / container
     - ``cve-2026-24061`` / melissae_cve_2026_24061
   * - Port
     - 23
   * - Image
     - ubuntu:24.04 + inetutils-telnetd 2:2.5-3ubuntu4

**Vulnerability**: GNU inetutils ``telnetd`` passes the client's ``USER`` environment variable to ``login`` unchecked. A value of ``-f root`` is read by ``login`` as "already authenticated", which grants a root shell without credentials.

.. code-block:: json

   [
     {"protocol": "telnet", "ip": "203.0.113.7", "action": "Root login successful", "user": "root", "cve": "CVE-2026-24061"},
     {"protocol": "telnet", "ip": "203.0.113.7", "action": "id", "user": "root", "kind": "command", "cve": "CVE-2026-24061"}
   ]

Detected by rule MLS001. The container has a read-only root filesystem, a reduced set of capabilities and tight resource limits.

CVE-2021-41773 / CVE-2021-42013: Apache path traversal and CGI command execution
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Property
     - Value
   * - CVE
     - `CVE-2021-41773 <https://nvd.nist.gov/vuln/detail/CVE-2021-41773>`_ and `CVE-2021-42013 <https://nvd.nist.gov/vuln/detail/CVE-2021-42013>`_
   * - Affected
     - Apache HTTP Server 2.4.49 (CVE-2021-41773) and 2.4.50 (CVE-2021-42013, incomplete fix)
   * - Module / container
     - ``cve-2021-41773`` / melissae_cve_2021_41773
   * - Port
     - 8080
   * - Image
     - httpd:2.4.49 with ``mod_cgi`` enabled and ``<Directory />`` open, as in the `vulhub environment <https://github.com/vulhub/vulhub/tree/master/httpd/CVE-2021-41773>`_

**Vulnerability**: Apache 2.4.49 normalizes paths before decoding ``%2e``, so ``/.%2e/`` escapes the document root. Through ``/icons/`` the attacker reads files outside the web root; through ``/cgi-bin/`` they reach ``/bin/sh`` and execute the request body as a shell script. CVE-2021-42013 bypasses the 2.4.50 fix with a double encoding (``%%32%65``).

The decoy records the request body (up to 8 KB) and the response status. A traversal request produces a ``GET`` or ``POST`` event tagged with the CVE; a command sent through ``/cgi-bin/`` produces an additional ``kind: command`` event whose action is the command itself:

.. code-block:: json

   [
     {"protocol": "http", "ip": "203.0.113.7", "action": "GET", "path": "/icons/.%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd", "status": 200, "cve": "CVE-2021-41773"},
     {"protocol": "http", "ip": "203.0.113.7", "action": "id", "user": "daemon", "kind": "command", "status": 200, "cve": "CVE-2021-41773"}
   ]

Detection: MLS016 (traversal attempt), MLS017 (file disclosed: status 200 outside ``/cgi-bin/``) and MLS018 (command execution). The commands also appear in the attacker's shell session replay.

To check the decoy after enabling it, use the public proof-of-concept requests from vulhub:

.. code-block:: bash

   curl -v --path-as-is 'http://<sensor-ip>:8080/icons/.%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd'
   curl -v --data 'echo;id' 'http://<sensor-ip>:8080/cgi-bin/.%2e/.%2e/.%2e/.%2e/bin/sh'

Then look for ``cve:CVE-2021-41773`` in the search and for MLS016–MLS018 in the alerts. The container runs as a read-only filesystem with the CGI process as ``daemon``, without outbound access.
