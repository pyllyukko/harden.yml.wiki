Bare minimum hardening
======================

Just some ideas about what should be bare minimum hardening on any given Linux installation. In addition to keeping it fully patched at all times that is!! :)

Network
-------

* Basic firewall
* TCP wrappers
* IP stack hardening (```sysctl.conf```)
* Disable IPv6 if not needed

Services
--------

* SSH hardening

User accounts
-------------

* Tweak password policy
* Lock down system accounts
* Improve password hashing & rounds

File system
-----------

* ```fstab``` hardening

System
------

* System accounting
* Auditing
* CA certs
* ```ulimit```?
* Disable core dumps
