Log files in Slackware Linux
============================

^ Path						^ Program			^ Configuration					^ Rotation	^
| --------------------------------------------- | ----------------------------- | --------------------------------------------- | ------------- |
| ```/var/log/modsec_audit.log```		| ModSecurity			|						|		|
| ```/var/log/pacct```				| Process accunting		|						|		|
| ```/var/log/boot```				| bootlogd			|						|		|
| ```/var/log/sbopkg/sbopkg-build-log```	| [sbopkg](https://sbopkg.org/) |						|		|
| ```/var/log/httpd/*```			| httpd				|						| ```/etc/logrotate.d/httpd``` |
| ```/var/log/sulog```				| su				| ```/etc/login.defs```:```SULOG_FILE```	|		|
