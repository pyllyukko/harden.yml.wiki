| Guide      | /tmp               | /var | /var/log/audit | /home | Removable Media Partitions | /run/shm            |
| ---------- | ------------------ | ---- | -------------- | ----- | -------------------------- | ------------------- |
| CIS Debian | nodev,nosuid,noexe |      |                | nodev | nodev,noexec,nosuid        | nodev,nosuid,noexec |

Other notes
-----------

* Bind Mount the ```/var/tmp``` directory to ```/tmp```
