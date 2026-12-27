CLI Reference
=============

Both CLIs use an interactive console. Enter the directory and run the script.

.. tip::

   Run ``status`` first to verify which containers are up before issuing ``start`` or ``stop`` commands.

The commands of both CLIs also work without opening the console, for scripts and quick checks. The exit code is ``0`` when the command succeeds, and another value when it fails (service that does not stop, database down, unknown command…):

.. code-block:: bash

   ./melissae-manager.sh sensors
   ./melissae-manager.sh trusted add 192.0.2.10 Weekly vulnerability scan
   ./melissae-sensor.sh status
   ./melissae-sensor.sh restart ssh

Manager CLI
-----------

.. code-block:: bash

   cd manager/
   ./melissae-manager.sh
   manager [3 active] >

.. note::

   The number in brackets (e.g. ``[3 active]``) shows how many manager containers are currently running.

.. list-table::
   :header-rows: 1
   :widths: 15 30 55

   * - Category
     - Command
     - Description
   * - **Core**
     - ``status``
     - Show manager services status, including the stopped ones
   * -
     - ``start``
     - Start manager services
   * -
     - ``stop``
     - Stop manager services
   * -
     - ``restart``
     - Restart manager services
   * -
     - ``build``
     - Rebuild manager containers
   * -
     - ``update``
     - Stop services, ``git pull --ff-only``, rebuild containers without cache, then prompt to restart
   * - **Sensors**
     - ``enroll <name> <host>``
     - Generate a one-time enrollment token for a new sensor (``<host>`` is its IPv4 address or hostname) and print the ``install`` line to run on it (URL, token and manager pin). For a sensor that is already enrolled, it asks for a confirmation, then revokes the old certificate
   * -
     - ``sensors``
     - List registered sensors with their health status
   * -
     - ``sensor-exec <name> <action> [mod]``
     - Remote control of a sensor over mTLS. ``<action>`` is one of ``start``, ``stop``, ``restart``, ``status``. ``[mod]`` is a module name (``ssh``, ``ftp``, ``http``, ``modbus``, ``mqtt``, ``telnet``, ``cve-2026-24061``, ``cve-2021-41773``, ``cve-2025-55182``, ``mcp``, ``mysql``, ``redis``) or ``all`` (default). With ``start`` and ``restart``, ``all`` leaves the disabled modules stopped, and naming a disabled module shows a warning: its events are not collected. A sensor refuses a command meant for another name. The command waits up to 100 seconds for the answer, only acts on honeypot containers, and ends with an error when the action fails on the sensor
   * -
     - ``revoke <name>``
     - Revoke the sensor certificate (CRL) and unregister the sensor, after a confirmation (type ``yes``). It refuses the certificate of the manager itself: replace that one with ``certs renew manager``
   * -
     - ``sensor-logs <name> [n]``
     - Show the latest events from a specific sensor (``n`` from 1 to 999999)
   * - **Certificates**
     - ``certs list``
     - List all issued certificates with expiry
   * -
     - ``certs renew <name>``
     - Renew a sensor certificate and print the ``install`` line to run on that sensor
   * -
     - ``certs renew manager``
     - Renew the manager certificate with the same names, and reload Nginx. Enrolled sensors keep working. The key changes, so the ``install`` lines printed before no longer match: run ``enroll`` again for the pending sensors
   * - **Modules**
     - ``modules``
     - List available honeypot module types
   * - **Monitoring**
     - ``stats``
     - Show attack statistics: events, protocols and most active IPs, with a mark on the trusted ones
   * -
     - ``threats``
     - Show top threat IPs with scores
   * -
     - ``events [count]``
     - Show recent events (default: 20, from 1 to 999999)
   * -
     - ``campaigns [rebuild]``
     - List the latest attacker campaigns with their size, stage and last activity, and when the clustering last ran. ``rebuild`` runs the clustering now instead of waiting for the next run (see :ref:`campaigns`)
   * - **Trusted IPs**
     - ``trusted``
     - List the addresses that never raise alerts. See :ref:`trusted-ips`
   * -
     - ``trusted add <ip|range> [comment]``
     - Trust an address or a range (CIDR). Asks for a confirmation when the address already has alerts, a score or a campaign: they are deleted, its logs are kept
   * -
     - ``trusted remove <ip|range>``
     - Stop trusting it. Only its new activity counts
   * - **API Tokens**
     - ``tokens``
     - List the read-only tokens with their last use and expiry. See :doc:`api`
   * -
     - ``tokens create <name> [expiry]``
     - Create a token and show it once. Expiry: ``90d`` or ``2030-12-31``, none by default
   * -
     - ``tokens revoke <name>``
     - Revoke a token immediately, after a confirmation
   * - **Notifications**
     - ``webhook``
     - Show where the alerts are sent, the last message and the last error. See :doc:`notifications`
   * -
     - ``webhook set``
     - Set the webhook (Discord, Slack or JSON) and send a test message
   * -
     - ``webhook test``
     - Send a test message
   * -
     - ``webhook off``
     - Stop sending notifications
   * - **Inspektor AI Analyst**
     - ``inspektor``
     - Enable, reconfigure or disable the optional Inspektor AI analyst (Amazon Bedrock API key, region and model). See :doc:`inspektor`
   * - **Management**
     - ``install``
     - Install manager and initialize PKI
   * -
     - ``destroy``
     - Stop and remove all containers
   * - **Shell**
     - ``clear``, ``banner``, ``version``, ``exit``
     - Console utilities

Sensor CLI
----------

.. code-block:: bash

   cd sensor/
   ./melissae-sensor.sh
   sensor:my-sensor [6 active] >

.. note::

   The sensor name (e.g. ``my-sensor``) is set during enrollment and matches the CN of the sensor's TLS certificate. The number in brackets shows the running honeypot containers. Before enrollment the prompt shows ``sensor:?``.

.. list-table::
   :header-rows: 1
   :widths: 15 30 55

   * - Category
     - Command
     - Description
   * - **Core**
     - ``status``
     - Show all containers, the enabled modules that stopped, and the daemon status
   * -
     - ``start [module|all]``
     - Apply the egress firewall, start the honeypots and the sensor daemon. Ends with an error when a service or the daemon fails to start, or when a disabled module still holds a port that is needed (run ``stop <module>``). ``start mcp`` also updates ``ssh`` and ``telnet`` when they run, so that they accept the bait account
   * -
     - ``stop [module|all]``
     - Stop modules. ``all`` (default) also stops the daemon. Ends with an error when a service does not stop
   * -
     - ``restart [module|all]``
     - Restart one module, or everything (default)
   * -
     - ``build``
     - Rebuild the honeypot images without cache. ``start`` also rebuilds them when the code changed since the last build
   * -
     - ``update``
     - Stop modules and daemon, ``git pull --ff-only``, rebuild the honeypot images without cache, then prompt to restart enabled modules. The build of the SSH, Telnet and FTP images takes several minutes. When upgrading from v2.9, pull the code first: see :ref:`upgrading-to-2-10`
   * - **Modules**
     - ``list``
     - List available modules with their state
   * -
     - ``enable <module>...``
     - Enable one or more modules, for example ``enable ssh ftp telnet``. Warns when two enabled modules use the same port, or when ``http`` or ``mcp`` is enabled without a decoy that accepts the bait account (``ssh``, ``telnet``, ``mysql`` or ``redis``). When one of the names is unknown, nothing is changed. No module is enabled on a new sensor
   * -
     - ``disable <module>...``
     - Disable one or more modules. For each one that is still running, it warns that its events are no longer collected: run ``stop <module>``
   * -
     - ``persona [show|rotate]``
     - Show the decoy identity of this sensor (accounts, hostname, web page and its secrets file, database, FTP passive ports, logs location), or draw a new one (then run ``restart``). The bait account and the logs location are kept. See :ref:`sensor-persona`
   * - **Monitoring**
     - ``buffer``
     - Show the SQLite buffer status (pending events, size)
   * -
     - ``test-connection``
     - Test mTLS connectivity to the manager. Tells a network problem from a refused certificate (see :ref:`certificate-refused`)
   * -
     - ``logs <module> [n]``
     - Show the local raw logs of a module
   * -
     - ``daemon-log [n]``
     - Show the sensor daemon log
   * - **Management**
     - ``install <url> <token> <pin>``
     - Install the sensor and enroll it with the manager (copy the line printed by ``enroll``). On a sensor that is already installed, the daemon restarts with the new certificate
   * -
     - ``firewall [status|apply]``
     - Show or re-apply the egress firewall of the shell honeypots
   * - **Shell**
     - ``clear``, ``banner``, ``version``, ``exit``
     - Console utilities
