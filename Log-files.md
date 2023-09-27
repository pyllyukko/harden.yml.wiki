[rfc5424 - The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424.html)

Log files in Slackware Linux
----------------------------

| Path                                                           | Program                                                                          | Configuration                                                                                           | Rotation                                                                                       |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `/var/log/modsec_audit.log`                                    | [ModSecurity](https://modsecurity.org/)                                          | [SecAuditLog](https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual#SecAuditLog)              |                                                                                                |
| `/var/log/pacct`                                               | Process accunting                                                                |                                                                                                         |                                                                                                |
| `/var/log/boot`                                                | bootlogd                                                                         |                                                                                                         |                                                                                                |
| `/var/log/sbopkg/sbopkg-build-log`                             | [sbopkg](https://sbopkg.org/)                                                    |                                                                                                         |                                                                                                |
| `/var/log/httpd/*`                                             | httpd                                                                            |                                                                                                         | `/etc/logrotate.d/httpd`                                                                       |
| `/var/log/sulog`                                               | su                                                                               | `login.defs`:`SULOG_FILE`                                                                               |                                                                                                |
| `/var/log/clamav/clamd.log`                                    | [ClamAV](https://www.clamav.net/)                                                | [clamd.conf](https://docs.clamav.net/manual/Usage/Configuration.html#clamdconf):`LogFile`               | [clamav.logrotate](https://slackbuilds.org/slackbuilds/14.2/system/clamav/logrotate.clamav)    |
| `/var/log/clamav/freshclam.log`                                | [ClamAV](https://www.clamav.net/)                                                | [rc.clamav](https://slackbuilds.org/slackbuilds/14.2/system/clamav/rc.clamav)                           | [clamav.logrotate](https://slackbuilds.org/slackbuilds/14.2/system/clamav/logrotate.clamav)    |
| `/var/log/sudo.log`                                            | [sudo](https://www.sudo.ws/)                                                     | [sudoers](https://www.sudo.ws/man/1.9.8/sudoers.man.html):`logfile`                                     |                                                                                                |
| `/var/log/dmesg`                                               | `/etc/rc.d/rc.M`                                                                 |                                                                                                         |                                                                                                |
| `/var/log/apcupsd.events`                                      | [apcupsd](http://www.apcupsd.org/)                                               |                                                                                                         | [apcupsd.logrotate](https://slackbuilds.org/slackbuilds/14.2/system/apcupsd/apcupsd.logrotate) |
| `/var/log/{messages,syslog,debug,secure,cron,maillog,spooler}` | sysklogd                                                                         |                                                                                                         | `/etc/logrotate.d/syslog`                                                                      |
| `/var/log/rkhunter.log`                                        | [rkhunter](https://rootkit.nl/projects/rootkit_hunter.html)                      |                                                                                                         |                                                                                                |
| `/var/log/rkhunter.log.old`                                    | [rkhunter](https://rootkit.nl/projects/rootkit_hunter.html)                      |                                                                                                         |                                                                                                |
| `/var/log/rkhunter.log.YYYY-MM-DD_HH:MM:SS`                    | [rkhunter](https://rootkit.nl/projects/rootkit_hunter.html)                      |                                                                                                         |                                                                                                |
| `/var/log/Xorg.0.log`                                          | [X.Org](https://www.x.org/wiki/)                                                 |                                                                                                         |                                                                                                |
| `/var/log/Xorg.0.log.old`                                      | [X.Org](https://www.x.org/wiki/)                                                 |                                                                                                         |                                                                                                |
| `/var/log/[bw]tmp`                                             | Shadow suite                                                                     |                                                                                                         |                                                                                                |
| `/var/run/utmp`                                                | Shadow suite                                                                     |                                                                                                         |                                                                                                |
| `/var/log/{fail,last}log`                                      | Shadow suite                                                                     |                                                                                                         |                                                                                                |
| `/var/log/lynis{-report.dat,.log}`                             | [Lynis](https://cisofy.com/lynis/)                                               |                                                                                                         |                                                                                                |
| `/var/log/tiger/*`                                             | [Tiger](https://www.nongnu.org/tiger/)                                           |                                                                                                         |                                                                                                |
| `/var/log/pkgtools/`                                           | pkgtools                                                                         |                                                                                                         |                                                                                                |
| `/var/log/audit/audit.log`                                     | [auditd](https://people.redhat.com/sgrubb/audit/)                                | `auditd.conf`:`log_file`                                                                                |                                                                                                |
| `/var/log/cups/`                                               | [Cups](https://www.cups.org/)                                                    |                                                                                                         |                                                                                                |
| `/var/log/ConsoleKit/`                                         | [ConsoleKit](https://wiki.freedesktop.org/www/Software/ConsoleKit/)              |                                                                                                         |                                                                                                |
| `/var/log/sa/*`                                                | System accounting                                                                |                                                                                                         |                                                                                                |
| `/var/log/{usr,sav}acct`                                       | Process accounting                                                               |                                                                                                         |                                                                                                |
| `/var/log/uucp/*`                                              | [uucp](ftp://ftp.slackware.com/pub/slackware/slackware64-current/source/n/uucp/) |                                                                                                         |                                                                                                |
|                                                                | MIT Kerberos                                                                     | `kdc.conf`:[logging](https://web.mit.edu/kerberos/krb5-1.12/doc/admin/conf_files/kdc_conf.html#logging) |                                                                                                |
| `/var/log/docker.log`                                          | Docker                                                                           | [rc.docker](https://slackbuilds.org/slackbuilds/14.2/system/docker/config/rc.docker):`DOCKER_LOG`       |                                                                                                |
| `/var/log/mcelog`                                              | [mcelog](https://www.mcelog.org/)                                                |                                                                                                         | `/etc/logrotate.d/mcelog`                                                                      |

Facilities
----------

Default syslog facilities for various programs.

| Facility                                        | Software                                                         |
| ----------------------------------------------- | ---------------------------------------------------------------- |
| local6                                          | ClamAV                                                           |
| local4                                          | OpenLDAP `slapd` (debugging statements and operation statistics) |
| [local7](https://nginx.org/en/docs/syslog.html) | Nginx                                                            |
| local7                                          | [THOR Lite](https://www.nextron-systems.com/thor-lite/)          |
| user                                            | [Kismet](https://github.com/kismetwireless/kismet/tree/master/plugin-alertsyslog) |
| [auth](https://web.mit.edu/kerberos/krb5-latest/doc/admin/conf_files/kdc_conf.html) | MIT Kerberos KDC |

### TrueNAS

`/etc/krb5.conf`:

```
#
# krb5.conf(5) - configuration file for Kerberos 5
# $FreeBSD$
#

[logging]
            default = SYSLOG:INFO:LOCAL7
```
