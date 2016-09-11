Log files in Slackware Linux
============================

| Path						| Program								| Configuration											| Rotation											|
| --------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| ```/var/log/modsec_audit.log```		| [ModSecurity](https://modsecurity.org/)				| [SecAuditLog](https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual#SecAuditLog)	|												|
| ```/var/log/pacct```				| Process accunting							|												|												|
| ```/var/log/boot```				| bootlogd								|												|												|
| ```/var/log/sbopkg/sbopkg-build-log```	| [sbopkg](https://sbopkg.org/) 					|												|												|
| ```/var/log/httpd/*```			| httpd									|												| ```/etc/logrotate.d/httpd```									|
| ```/var/log/sulog```				| su									| ```/etc/login.defs```:```SULOG_FILE```							|												|
| ```/var/log/clamav/*```			| [ClamAV](http://www.clamav.net/)					|												| [clamav.logrotate](http://slackbuilds.org/slackbuilds/14.1/system/clamav/logrotate.clamav)	|
| ```/var/log/sudo.log```			| [sudo](http://www.sudo.ws/)						| ```/etc/sudoers```:```logfile```								|												|
| ```/var/log/dmesg```				| ```/etc/rc.d/rc.M```							|												|												|
| ```/var/log/apcupsd.events```			| [apcupsd](http://www.apcupsd.org/)					|												| [apcupsd.logrotate](http://slackbuilds.org/slackbuilds/14.1/system/apcupsd/apcupsd.logrotate)	|
| ```/var/log/{messages,syslog,debug,secure,cron,maillog,spooler}``` | sysklogd						|												| ```/etc/logrotate.d/syslog```									|
| ```/var/log/rkhunter.log```			| [rkhunter](https://rootkit.nl/projects/rootkit_hunter.html)		|												|												|
| ```/var/log/rkhunter.log.old```		| [rkhunter](https://rootkit.nl/projects/rootkit_hunter.html)		|												|												|
| ```/var/log/rkhunter.log.YYYY-MM-DD_HH:MM:SS ``` | [rkhunter](https://rootkit.nl/projects/rootkit_hunter.html)	|												|												|
| ```/var/log/Xorg.0.log```			| [X.Org](http://www.x.org/wiki/)					|												|												|
| ```/var/log/Xorg.0.log.old```			| [X.Org](http://www.x.org/wiki/)					|												|												|
| ```/var/log/{b,w}tmp```			| Shadow suite								|												|												|
| ```/var/run/utmp```				| Shadow suite								|												|												|
| ```/var/log/{fail,last}log```			| Shadow suite								|												|												|
| ```/var/log/lynis{-report.dat,.log}```	| [Lynis](https://cisofy.com/lynis/)					|												|												|
| ```/var/log/tiger/*```			| [Tiger](http://www.nongnu.org/tiger/)					|												|												|
| ```/var/log/{packages,setup}/*```		| pkgtools								|												|												|
| ```/var/log/removed_{packages,scripts}/*```	| pkgtools								|												|												|
| ```/var/log/audit/audit.log```		| [auditd](https://people.redhat.com/sgrubb/audit/)			| ```/etc/audit/auditd.conf```:```log_file```							|												|
| ```/var/log/cups/```				| [Cups](https://www.cups.org/)						|												|												|
| ```/var/log/ConsoleKit/```			| [ConsoleKit](https://wiki.freedesktop.org/www/Software/ConsoleKit/)	|												|												|
| ```/var/log/sa/*```				| System accounting							|												|												|
| ```/var/log/{usr,sav}acct```			| Process accounting							|												|												|
| ```/var/log/uucp/*```				| [uucp](ftp://ftp.slackware.com/pub/slackware/slackware64-current/source/n/uucp/) |											|												|
