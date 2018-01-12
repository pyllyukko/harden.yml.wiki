The ```configure_pam()``` function does some PAM hardening in Debian & CentOS systems.

The main goals are:

* Deter brute-force attacks with ```pam_tally2```
* Enabling ```pam_access```
  * Also to configure limited accounts that are allowed to login in ```/etc/security/access.conf```
* Limiting password reuse with the ```remember``` option in ```pam_unix```
* Disallow use of empty passwords by removing the ```nullok``` option
  * Yet to be done in CentOS
* Disallowing the use of ```su``` with ```pam_wheel```
* Configure a secure default to ```/etc/pam.d/other```
* Configure password complexity requirement in ```/etc/security/pwquality.conf``` (CentOS)
* Configure polyinstantiated temp directories with ```pam_namespace```

## /usr/share/pam-configs

### tally2

The ```auth``` part needs to be at the top of the primary block, as if ```pam_unix``` fails, it calls ```requisite pam_deny``` and the execution of the stack stops and the failed attempt doesn't get counted. The priority is set to ```257```, so it would be just above ```pam_unix``` and others.

The ```account``` part doesn't seem to be needed, but is added just in case. Adding it to the additional block should be sufficient. As it's function is to deny access in case of failed logins, it is executed if some other module doesn't block the access before. End result is the same -> no access.

## lastlog

By default, ```lastlog``` is only enabled in ```login```. SSH (apparently) updates the log file by itself. This is added, so that logins from display managers will also be in the list and also that SSH would report failed logins:

```
Last login: Thu Jan 11 00:14:21 EET 2018 from 1.2.3.4 on pts/2
Last failed login: Thu Jan 11 00:14:32 EET 2018 from 1.2.3.4 on ssh:notty
There was 1 failed login attempt since the last successful login.
```

TODO
----

* ```libpam-google-authenticator```
* ```/etc/pam.d/su``` could be just ```pam_rootok``` & ```pam_deny```?
* ~~Enable ```lastlog```ging from display managers~~