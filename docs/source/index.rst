Welcome to Melissae's documentation !
=====================================

.. note::

   You are reading the documentation for **Melissae v2.9** (current stable release). Coming from v2.8? Read :ref:`upgrading-to-2-9`: the update is done in place, and Inspektor now needs an Amazon Bedrock API key.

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
   cli-reference
   contributing
