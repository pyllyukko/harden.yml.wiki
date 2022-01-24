8.1
---

### passwd

```
root:x:0:0::/root:/bin/bash
bin:x:1:1:bin:/bin:
daemon:x:2:2:daemon:/sbin:
adm:x:3:4:adm:/var/log:
lp:x:4:7:lp:/var/spool/lpd:
sync:x:5:0:sync:/sbin:/bin/sync
shutdown:x:6:0:shutdown:/sbin:/sbin/shutdown
halt:x:7:0:halt:/sbin:/sbin/halt
mail:x:8:12:mail:/:
news:x:9:13:news:/usr/lib/news:
uucp:x:10:14:uucp:/var/spool/uucppublic:
operator:x:11:0:operator:/root:/bin/bash
games:x:12:100:games:/usr/games:
ftp:x:14:50::/home/ftp:
smmsp:x:25:25:smmsp:/var/spool/clientmqueue:
mysql:x:27:27:MySQL:/var/lib/mysql:/bin/bash
rpc:x:32:32:RPC portmap user:/:/bin/false
gdm:x:42:42:GDM:/var/state/gdm:/bin/bash
pop:x:90:90:POP:/:
nobody:x:99:99:nobody:/:
```

### group

```
root::0:root
bin::1:root,bin,daemon
daemon::2:root,bin,daemon
sys::3:root,bin,adm
adm::4:root,adm,daemon
tty::5:
disk::6:root,adm
lp::7:lp
mem::8:
kmem::9:
wheel::10:root
floppy::11:root
mail::12:mail
news::13:news
uucp::14:uucp
man::15:
games::20:
slocate:x:21:
smmsp::25:smmsp
mysql::27:
rpc:x:32:
gdm::42:
ftp::50:
pop::90:pop
nobody::98:nobody
nogroup::99:
users::100:
console:x:101:
```

8.1 -> 9.0
----------

No changes

9.0 -> 9.1
----------

passwd:

```diff
17a18
> sshd:x:33:33:sshd:/:
```

group:

```diff
18c18,19
< slocate:x:21:
---
> slocate::21:
> utmp::22:
21c22,23
< rpc:x:32:
---
> rpc::32:
> sshd::33:sshd
22a25
> shadow::43:
28c31
< console:x:101:
---
> console::101:
```

ChangeLog:

```
Tue Jun 17 16:20:17 PDT 2003
a/etc-5.1-noarch-3.tgz:  Added /etc/shadow entry for sshd user.
+--------------------------+
Fri Jun 13 23:02:35 PDT 2003
a/etc-5.1-noarch-2.tgz:  Removed 'x' from non-shadowed /etc/group entries.
  Added sshd user to /etc/passwd and sshd group to /etc/group.
  Fixed a bug installing a new /var/run/utmp.
```

9.1 -> 10.0
-----------

group:

```diff
16a17,19
> audio::17:
> video::18:
> cdrom::19:
```

ChangeLog:

```
Sun Jun 20 02:07:22 PDT 2004
This is Slackware 10.0 release candidate 2.
a/etc-5.1-noarch-9.tgz:  Make sure audio/video/cdrom groups are installed.
  (Thanks to Piter PUNK)
+--------------------------+
Fri May 21 01:39:02 PDT 2004
a/etc-5.1-noarch-8.tgz:  Add to /etc/group: audio(17), video(18), cdrom(19).
```

10.0 -> 10.1
------------

No changes

10.1 -> 10.2
------------

group:

```diff
30a31
> scanner::93:
```

ChangeLog:

```
Fri Jul 29 10:33:59 PDT 2005
a/etc-5.1-noarch-10.tgz:  Added scanner group.
```

10.2 -> 11.0
------------

No changes

11.0 -> 12.0
------------

passwd:

```diff
2,5c2,5
< bin:x:1:1:bin:/bin:
< daemon:x:2:2:daemon:/sbin:
< adm:x:3:4:adm:/var/log:
< lp:x:4:7:lp:/var/spool/lpd:
---
> bin:x:1:1:bin:/bin:/bin/false
> daemon:x:2:2:daemon:/sbin:/bin/false
> adm:x:3:4:adm:/var/log:/bin/false
> lp:x:4:7:lp:/var/spool/lpd:/bin/false
9,11c9,11
< mail:x:8:12:mail:/:
< news:x:9:13:news:/usr/lib/news:
< uucp:x:10:14:uucp:/var/spool/uucppublic:
---
> mail:x:8:12:mail:/:/bin/false
> news:x:9:13:news:/usr/lib/news:/bin/false
> uucp:x:10:14:uucp:/var/spool/uucppublic:/bin/false
13,15c13,15
< games:x:12:100:games:/usr/games:
< ftp:x:14:50::/home/ftp:
< smmsp:x:25:25:smmsp:/var/spool/clientmqueue:
---
> games:x:12:100:games:/usr/games:/bin/false
> ftp:x:14:50::/home/ftp:/bin/false
> smmsp:x:25:25:smmsp:/var/spool/clientmqueue:/bin/false
18c18
< sshd:x:33:33:sshd:/:
---
> sshd:x:33:33:sshd:/:/bin/false
20,21c20,24
< pop:x:90:90:POP:/:
< nobody:x:99:99:nobody:/:
---
> apache:x:80:80:User for Apache:/srv/httpd:/bin/false
> messagebus:x:81:81:User for D-BUS:/var/run/dbus:/bin/false
> haldaemon:x:82:82:User for HAL:/var/run/hald:/bin/false
> pop:x:90:90:POP:/:/bin/false
> nobody:x:99:99:nobody:/:/bin/false
```

group:

```diff
11.0 -> 12.0
29a30,34
> apache:x:80:
> messagebus:x:81:
> haldaemon:x:82:
> plugdev:x:83:
> power:x:84:
```

ChangeLog:

```
Mon May 28 20:03:53 CDT 2007
a/etc-11.1-noarch-6.tgz:  Added power (84) group to /etc/group.
  Added haldaemon (82) user to /etc/passwd, group to /etc/group, and empty
  shadow line to /etc/shadow.
+--------------------------+
Sat May 19 15:49:00 CDT 2007
a/etc-11.1-noarch-5.tgz:  Added plugdev group (83).  Added apache user and
  group (80).
+--------------------------+
Tue May 15 21:50:17 CDT 2007
a/etc-11.1-noarch-4.tgz:  The lack of a shadow entry for "messagebus" was
  bothering some people, so it was added (but it should make no difference).
+--------------------------+
Sat Mar 17 19:14:35 CDT 2007
a/etc-11.1-noarch-1.tgz:
  Added messagebus uid/gid (81).
```
