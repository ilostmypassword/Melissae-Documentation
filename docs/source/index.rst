Welcome to Melissae's documentation !
=====================================

.. note::

   You are reading the documentation for **Melissae v2.17** (current stable release). Coming from v2.10 or later? Read :ref:`upgrading-to-2-17`: run ``update`` on the manager, then on every sensor. Coming from v2.9? Follow :ref:`upgrading-to-2-10` instead: it brings you to the current version directly, but each sensor must pull the code before running ``update``.

**Melissae** is a distributed, modular honeypot framework built to emulate real-world network services. Lightweight **sensors** run the honeypots and push what they see to a central **manager** over mTLS. The manager scores every attacker with declarative detection rules and serves an investigation dashboard.

.. raw:: html

   <video controls muted playsinline preload="metadata" poster="_static/melissae-2.16.jpg" aria-label="Melissae v2.16 in one minute" style="display: block; width: 100%; aspect-ratio: 16 / 9; border-radius: 8px; margin: 1.5rem 0">
     <source src="_static/melissae-2.16.mp4" type="video/mp4">
     <a href="_static/melissae-2.16.mp4">Watch Melissae v2.16 in one minute</a>
   </video>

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
