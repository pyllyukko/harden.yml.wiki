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

TODO
----

* ```libpam-google-authenticator```
* ```/etc/pam.d/su``` could be just ```pam_rootok``` & ```pam_deny```?
* Enable ```lastlog```ging from display managers