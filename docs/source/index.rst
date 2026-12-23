Welcome to Melissae's documentation !
=====================================

.. note::

   You are reading the documentation for **Melissae v2.13** (current stable release). Coming from v2.10, v2.11 or v2.12? Read :ref:`upgrading-to-2-13`: run ``update`` on the manager, then on every sensor. Coming from v2.9? Follow :ref:`upgrading-to-2-10` instead: it brings you to v2.13 directly, but each sensor must pull the code before running ``update``.

**Melissae** is a distributed, modular honeypot framework built to emulate real-world network services. Lightweight **sensors** run the honeypots and push what they see to a central **manager** over mTLS. The manager scores every attacker with declarative detection rules and serves an investigation dashboard.

Check out the :doc:`getting-started` section to begin deploying your honeypot fleet.

.. toctree::
   :hidden:

   overview
   getting-started
   architecture
   structure
   modules
   dashboard
   scoring
   inspektor
   notifications
   api
   cli-reference
   contributing
