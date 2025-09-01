PAM return values can been sen in [\_pam\_types.h](https://github.com/linux-pam/linux-pam/blob/ab30f16cc7021f8d9b8446e050fd1e384d282c92/libpam/include/security/_pam_types.h#L27-L84) and `PAM(3)`.

Different modules might (and will) return different return values. E.g. `pam_succeed_if` will return `PAM_AUTH_ERR` (`7`) and `pam_access` will return `PAM_PERM_DENIED` (`6`) in the esentially exact same case of denying access.

## Modules

### pam\_env

> Since setting of PAM environment variables can have side effects to other modules, this module should be the last one on the stack.

[pam\_namespace](#polyinstation) also demands to be the last one in stack for `session`.

### Polyinstation

* [5.11.4. Setting Up Polyinstantiated Directories](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/security-enhanced_linux/polyinstantiated-directories)
* `PAM_NAMESPACE(8)`: Needs to be "the last line for session"
    * From [6.22. pam\_namespace](http://www.linux-pam.org/Linux-PAM-html/sag-pam_namespace.html): "as the last line for session group"
    * [pam\_env](#pam_env) also states that it needs to be last, but comparing the two modules I think it's safer to put `pam_namespace` as last
* `pam_namespace` breaks SSH X11 forwarding, because `/tmp/.X11-unix/X*` does not exist for regular users. See [Red Hat Bugzilla – Bug 598671](https://bugzilla.redhat.com/show_bug.cgi?id=598671).
* It might also break some Kerberos stuff, as user's tickets aren't in `/tmp` anymore from where `rpc.gssd` (which is running as `root`) tries to look for them.
    * `ssh -K` sets `KRB5CCNAME` in [auth-krb5.c](https://github.com/openssh/openssh-portable/blob/master/auth-krb5.c) via `do_pam_putenv` in [auth-pam.c](https://github.com/openssh/openssh-portable/blob/master/auth-pam.c). "Set a PAM environment string. We need to do this so that the session modules can handle things like Kerberos/GSI credentials that appear during the ssh authentication process."

```
pam_namespace(sshd:session): open_session - start
pam_namespace(sshd:session): Parsing config file /etc/security/namespace.conf
pam_namespace(sshd:session): Expanded polydir: '/tmp'
pam_namespace(sshd:session): Expanded ruser polydir: '/tmp'
pam_namespace(sshd:session): Expanded instance prefix: '/tmp/tmp-inst/'
pam_namespace(sshd:session): Expanded polydir: '/var/tmp'
pam_namespace(sshd:session): Expanded ruser polydir: '/var/tmp'
pam_namespace(sshd:session): Expanded instance prefix: '/var/tmp/tmp-inst/'
pam_namespace(sshd:session): Configured poly dirs:
pam_namespace(sshd:session): dir='/tmp' iprefix='/tmp/tmp-inst/' meth=3
pam_namespace(sshd:session): override user 0
pam_namespace(sshd:session): dir='/var/tmp' iprefix='/var/tmp/tmp-inst/' meth=3
pam_namespace(sshd:session): override user 0
pam_namespace(sshd:session): Set up namespace for pid 2676
pam_namespace(sshd:session): Checking for ns override in dir /tmp for uid 1000
pam_namespace(sshd:session): Need poly ns for user 1000 for dir /tmp
pam_namespace(sshd:session): The / mount point was marked as slave
pam_namespace(sshd:session): Checking for ns override in dir /tmp for uid 0
pam_namespace(sshd:session): Checking for ns override in dir /tmp for uid 1000
pam_namespace(sshd:session): Setting poly ns for user 1000 for dir /tmp
pam_namespace(sshd:session): Set namespace for directory /tmp
pam_namespace(sshd:session): poly_name pi
pam_namespace(sshd:session): instance_dir /tmp/tmp-inst/pi
pam_namespace(sshd:session): Protect mount of /tmp/tmp-inst over itself
pam_namespace(sshd:session): Checking for ns override in dir /var/tmp for uid 0
pam_namespace(sshd:session): Checking for ns override in dir /var/tmp for uid 1000
pam_namespace(sshd:session): Setting poly ns for user 1000 for dir /var/tmp
pam_namespace(sshd:session): Set namespace for directory /var/tmp
pam_namespace(sshd:session): poly_name pi
pam_namespace(sshd:session): instance_dir /var/tmp/tmp-inst/pi
pam_namespace(sshd:session): Protect mount of /var/tmp/tmp-inst over itself
pam_namespace(sshd:session): namespace setup ok for pid 2676
```

### pwhistory

`pwhistory` is a bit problematic in Debian when e.g. `ldap` is also used. As the man page says: "In general, it does not make much sense to use this module in conjunction with NIS or LDAP, since the old passwords are stored on the local machine and are not available on another machine for password history checking.".

`pam-auth-update` will write the following:

```
password        requisite                       pam_passwdqc.so 
password        required                        pam_pwhistory.so use_authtok debug
password        [success=2 default=ignore]      pam_unix.so obscure use_authtok try_first_pass sha512
password        [success=1 default=ignore]      pam_ldap.so minimum_uid=1000 try_first_pass
```

So that means `pwhistory` is in use with the LDAP module. It would be better to use the `remember` option with `pam_unix`, as then it would apply only to local accounts.

### pam\_krb5

<https://www.eyrie.org/~eagle/software/pam-krb5/>

If `pam_krb5` comes after `pam_unix` (and others) you will want to use `use_first_pass` (instead of `try_first_pass`) or the `pam_krb5` will prompt for the password again.

### pam\_loginuid.so

* For `auditd`
* "This PAM module should only be used for entry point applications like: login, sshd, gdm, vsftpd, crond and atd."

If the [loginuid is immutable](https://raw.githubusercontent.com/linux-audit/audit-userspace/master/rules/11-loginuid.rules) you might experience problems e.g. in a scenario where you login via SSH, then `sudo` to `root` and restart your SSH daemon in a non-systemd system. When you do this the `loginuid` of `sshd` gets set to that of the user who logged in with SSH and `sshd` is unable to change `loginuid` upon further logins. When PAM is configured with `session required pam_loginuid.so` the logins will fail and you're unable to login at all. For a better explanation see [this post in Stack Exchange](https://unix.stackexchange.com/questions/146138/loginuid-should-be-allowed-to-change-or-not-mutable-or-not/197725#197725).

If this happens you can see `pam_loginuid` failing in your logs:

```
sshd[17265]: pam_loginuid(sshd:session): Error writing /proc/self/loginuid: Operation not permitted
sshd[17265]: pam_loginuid(sshd:session): set_loginuid failed
```

### pam\_unix

`pam_unix` (`account`) will warn about expiring password.

### pam\_limits

#### Debian

Do note that `pam_limits` & `limits.conf` behaves differently for the `root` user in Debian because of [027\_pam\_limits\_better\_init\_allow\_explicit\_root](https://sources.debian.org/src/pam/1.5.2-6/debian/patches-applied/027_pam_limits_better_init_allow_explicit_root/) patch.

The man page says:

> NOTE: group and wildcard limits are not applied to the root user. To set a limit for the root user, this field must contain the literal
> username root.

Somewhat related Debian bugs:

* [#995236: libpam-modules: pam\_limits.so always overwrites rlimits, contrary to man page and upstream behaviour](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=995236)
* [#917374: pam: 027\_pam\_limits\_better\_init\_allow\_explicit\_root is having serious negative interactions with systemd 240](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=917374)
* [#63230: pam\_limits.so adds limits instead of replacing them [PATCH]](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=63230) from Fri, 28 Apr 2000
* [#62448: allow explicit limits also for root [PATCH]](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=62448) from Sat, 15 Apr 2000
* Apparently the current `027_pam_limits_better_init_allow_explicit_root` patch is a combination of both #63230 and #62448

Here is the changelog entry:

> pam (0.72-8) frozen unstable; urgency=low
>
>  * Build depends added in previous version, closes: #60817, #61439
>  * Allow use of ":0" in group.conf, closes: #61966
>  * Added syslog entry to notify that a user succesfully changed their
>    password, closes: #61724
>  * Make pam\_unix compatible with HP-UX style NIS+ password information,
>    patch from ldaffner@rsn.hp.com, closes: #61942
>  * If "audit" is not enabled, don't let pam\_unix print the names of
>    unknown users for auth attempts, closes: #61942
>  * Fixed ttyname() parsing in pam\_access to match that of the old shadow
>    access.conf s,/dev/,, closes: #61644
>  * Set some sane defaults for pam\_limits.so instead of carrying over
>    potentially bad defaults, patch from Peter Paluch
>    <peterp@frcatel.fri.utc.sk> closes: #63230
>  * Allow explicit (e.g. specified specifically for) limits for root,
>    patch from Topi Miettinen <Topi.Miettinen@nic.fi>, closes: #62448
>  * Added information to time.conf about logoutd, which is now enabled via
>    this file.
>  * cracklib maintainer claims this isn't a bug, closes: #54180
>  * fixed control syntax handling which was causing segfaults, closes: #62237
>
> -- Ben Collins <bcollins@debian.org>  Sat, 29 Apr 2000 11:39:59 -0400

#### nproc and root

The man page for `setrlimit` states the following for `RLIMIT_NPROC`:

> This is a limit on the number of extant process (or, more precisely on Linux, threads) for the real user ID of the calling process.  So long
> as  the  current number of processes belonging to this process's real user ID is greater than or equal to this limit, fork(2) fails with the
> error EAGAIN.
>
> The RLIMIT\_NPROC limit is not enforced for processes that have either the CAP\_SYS\_ADMIN or the CAP\_SYS\_RESOURCE capability.

Apparently this holds true, as if you take a `root` shell, check it's PID and run `prlimit --nproc=0` for that PID it doesn't seem to affect anything. Except the output of `ulimit -u`.

### pam\_lastlog (in general)

**Deprecated** in [PAM 1.5.3](https://github.com/linux-pam/linux-pam/releases/tag/v1.5.3) (see [357a4dd](https://github.com/linux-pam/linux-pam/commit/357a4ddbe9b4b10ebd805d2af3e32f3ead5b8816)).

Even though it's disabled by default since 1.5.3, Slackware still [has it enabled](http://ftp.slackware.com/pub/slackware/slackware64-15.0/patches/source/pam/pam.SlackBuild) in 1.6.0, which was a patch released in 2024-01-26:

```
Fri Jan 26 20:59:27 UTC 2024
patches/packages/pam-1.6.0-x86_64-1_slack15.0.txz:  Upgraded.
  pam_namespace.so: fixed a possible local denial-of-service vulnerability.
  For more information, see:
    https://seclists.org/oss-sec/2024/q1/31
    https://www.cve.org/CVERecord?id=CVE-2024-22365
  (* Security fix *)
```

### pam\_keyinit

`PAM_KEYINIT(8)`:

* "Moreover this module should be included as early as possible in a PAM configuration."
* "This module is intended primarily for use by login processes."
* "This module should not, generally, be invoked by programs like `su`, since it is usually desirable for the key set to percolate through to the alternate context."

### pam\_faillock

* [FAILLOCK\_DEFAULT\_TALLYDIR](https://github.com/linux-pam/linux-pam/blob/ab30f16cc7021f8d9b8446e050fd1e384d282c92/modules/pam_faillock/faillock.h#L69)
* `preauth` [seems to return PAM\_AUTH\_ERR](https://github.com/linux-pam/linux-pam/blob/ab30f16cc7021f8d9b8446e050fd1e384d282c92/modules/pam_faillock/pam_faillock.c#L484-L489)

`PAM_FAILLOCK(8)`:

```
RETURN VALUES
       PAM_AUTH_ERR
           An invalid option was given, the module was not able to retrieve the user name, no valid counter file was found, or too many failed logins.
```

## Configurations

### /etc/pam.d/sudo-i

Sudo needs to be compiled with `--with-pam-login` that "allows for a separate pam configuration for sudo's initial login mode" as stated in [INSTALL.md](https://github.com/sudo-project/sudo/blob/main/INSTALL.md).

### /etc/pam.d/su-l

* This file is supported (or used) only by `util-linux`'s `su` and not `shadow`'s `su`
* See [su-common.c](https://github.com/util-linux/util-linux/blob/2bf297b55f78b77b0e585502546afa79264e693d/login-utils/su-common.c#L92-L94)

```C
/* name of the pam configuration files. separate configs for su and su -  */
#define PAM_SRVNAME_SU "su"
#define PAM_SRVNAME_SU_L "su-l"
```

[SU(1)](https://github.com/util-linux/util-linux/blob/master/login-utils/su.1.adoc) (from util-linux):

```
/etc/pam.d/su-l
    PAM configuration file if --login is specified
```

### /etc/pam.d/remote

* Comes from `util-linux`
* See <https://github.com/util-linux/util-linux/blob/master/Documentation/PAM-configuration.txt>

`LOGIN(1)`:

```
-h
    Used by other servers (such as telnetd(8) to pass the name of the remote host to login so that it can be placed in utmp and wtmp. Only the
    superuser is allowed use this option.

    Note that the -h option has an impact on the PAM service name. The standard service name is login, but with the -h option, the name is remote.
    It is necessary to create proper PAM config files (for example, /etc/pam.d/login and /etc/pam.d/remote).
```

<http://ftp.slackware.com/pub/slackware/slackware64-15.0/ChangeLog.txt>:

```
Tue Oct 17 19:34:56 UTC 2023
patches/packages/util-linux-2.37.4-x86_64-2_slack15.0.txz:  Rebuilt.
  Copy /etc/pam.d/login to /etc/pam.d/remote. This is needed for /bin/login's
  '-h' option, used (for example) by telnetd. If -h is used without
  /etc/pam.d/remote, pam will not be configured properly, and /etc/securetty
  will be ignored, possibly allowing root to login from a tty that is not
  considered secure. Of course, the usual disclaimers about the security of
  telnet/telnetd apply.
  Thanks to HytronBG and Petri Kaukasoina.
  (* Security fix *)
```

## /usr/share/pam-configs

### tally2

tally2 is **deprecated** in [PAM 1.5.0](https://github.com/linux-pam/linux-pam/releases/tag/v1.5.0) (see [709e37b](https://github.com/linux-pam/linux-pam/commit/709e37b7e131d35b0ec30d31f858bc6917dd2b2e)).

tally2 pam-config was replaced with faillock in [f712cd1](https://github.com/pyllyukko/harden.yml/commit/f712cd138b0d3d686bdb3145a1b430b07ba958c7).

The `auth` part needs to be at the top of the primary block, as if `pam_unix` fails, it calls `requisite pam_deny` and the execution of the stack stops and the failed attempt doesn't get counted. The priority is set to `257`, so it would be just above `pam_unix` and others.

The `account` part doesn't seem to be needed, but is added just in case. Adding it to the additional block should be sufficient. As it's function is to deny access in case of failed logins, it is executed if some other module doesn't block the access before. End result is the same -> no access.

```
ACCOUNT OPTIONS
    Account phase resets attempts counter if the user is not magic root. This phase can be used optionally for services which don't call
    pam_setcred(3) correctly or if the reset should be done regardless of the failure of the account phase of other modules.
```

### lastlog

By default, `lastlog` is only enabled in `login`. SSH (apparently) updates the log file by itself. This is added, so that logins from display managers will also be in the list and also that SSH would report failed logins:

```
Last login: Thu Jan 11 00:14:21 EET 2018 from 1.2.3.4 on pts/2
Last failed login: Thu Jan 11 00:14:32 EET 2018 from 1.2.3.4 on ssh:notty
There was 1 failed login attempt since the last successful login.
```

If `lastlog` is added to `common-session-noninteractive`, PAM sessions from `cron` also get logged.

```
root             cron                      Sat Jan 13 12:17:01 +0200 2018
daemon           cron                      Sat Jan 13 11:43:01 +0200 2018
bin              cron                      Sat Jan 13 11:43:01 +0200 2018
```

Not having `lastlog` in `common-session-noninteractive` stops `sudo` lastlogging also.

#### btmp

When `pam_lastlog` displays failed logins it reads the [btmp](https://en.wikipedia.org/wiki/Utmp#utmp,_wtmp_and_btmp) file. Unfortunately it's up to the authenticating software to log failed logins to `btmp` and not all programs do this. Here is incomplete table about which programs log these and which don't:

| Program         | Logs to btmp                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------- |
| sudo            | No                                                                                                                  |
| OpenSSH         | Yes                                                                                                                 |
| login           | [Yes](https://github.com/shadow-maint/shadow/blob/e101219ad71de11da3fdd1b3ec2620fd1a97b92c/src/login.c#L1042-L1058) |
| su (shadow)     | No?                                                                                                                 |
| su (util-linux) | Yes (`log_btmp()`)                                                                                                  |
| Dovecot         | No                                                                                                                  |

### uid\_ge\_1000

This configuration prohibits authentication (& account) of system users. In `auth` it is set as `requisite` so that system users don't even get to `pam_unix`. It could be also as `required`, but it doesn't seem to provide any additional benefit. It would be nice to continue to `pam_unix` and see the situation where system user password authentication would succeed (shouldn't happen, and would be an anomaly), but `pam_unix` doesn't log that until `session` (`pam_unix(sshd:session): session opened for user ...`).

In addition to `auth` this also needs to exist in `account` if the system user is authenticating through `sshd` with SSH keys, krb5 etc., as in that case PAM `auth` is not processed by `sshd`.

TODO
----

* `libpam-google-authenticator`
* `/etc/pam.d/su` could be just `pam_rootok` & `pam_deny`?
* ~~Enable ```lastlog```ging from display managers~~
* `libpam-cap`

## Docs

* <https://www.debian.org/doc/manuals/debian-reference/ch04.en.html>
* <http://linux-pam.org/Linux-PAM-html/Linux-PAM_SAG.html>
* <https://wiki.ubuntu.com/PAMConfigFrameworkSpec>
* <https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=583492>
* <https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/4/html/Reference_Guide/s1-pam-sample-simple.html>
