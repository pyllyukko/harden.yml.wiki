List of places you can configure umask.

## Common

* `/etc/login.defs`
* `/etc/profile` or `/etc/profile.d/`
* `/etc/init.d/functions`
* `sudoers`

## PAM

* [pam\_umask](http://linux-pam.org/Linux-PAM-html/sag-pam_umask.html)
    * `umask=` entry in the user's [GECOS field](https://en.wikipedia.org/wiki/Gecos_field)
    * `umask=` argument
    * `UMASK` entry from `/etc/login.defs`
    * `UMASK=` entry from `/etc/default/login`

## Non-PAM (shadow)

* `/etc/limits`

## BSD

* `/etc/login.conf`

## CentOS

`/etc/bashrc`

## TODO: verify

* /etc/csh.login
* /etc/zprofile

## References

* [AUTH-9328](https://cisofy.com/lynis/controls/AUTH-9328/)