List of places you can configure umask.

## Common

* `/etc/login.defs`
* `/etc/profile` or `/etc/profile.d/`
* `/etc/init.d/functions`
* `sudoers`
* systemd units (see [UMask=](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#UMask=))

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

Debian:

```
pam (1.5.3-7) unstable; urgency=medium

    Starting with PAM version 1.5.3, Debian supports usergroups for default
    umask of users logging in.  If the primary group name of a user
    matches their primary user name (user pat's default group is also
    called pat), then files will be group writable by default. To disable
    this use a group name that differs from the user name or add
    nousergroups to the pam_umask line in
    /etc/pam.d/common-session and
    /etc/pam.d/common-session-noninteractive:

    session optional                    pam_umask.so nousergroups

 -- Sam Hartman <hartmans@debian.org>  Mon, 08 Apr 2024 16:15:58 -0600
```