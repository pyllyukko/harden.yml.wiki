auditd
======

* Promiscuous

Rules
-----

### What to audit?

As I had no idea, I had to resort to different hardening guides.

Here's a comparison between the [NSA RHEL guide](http://nsa.gov/ia/_files/os/redhat/rhel5-guide-i731.pdf) and the [CIS Debian 8 benchmark](https://benchmarks.cisecurity.org/downloads/browse/index.cfm?category=benchmarks.os.linux.debian) (version v1.0.0 - 12-31-2015):

| NSA											| CIS										|
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 2.6.2.4.1 Records Events that Modify Date and Time Information			| 8.1.4 Record Events That Modify Date and Time Information			|
| 2.6.2.4.2 Record Events that Modify User/Group Information				| 8.1.5 Record Events That Modify User/Group Information			|
| 2.6.2.4.3 Record Events that Modify the System's Network Environment			| 8.1.6 Record Events That Modify the System's Network Environment 		|
| 2.6.2.4.4 Record Events that Modify the System's Mandatory Access Controls		| 8.1.7 Record Events That Modify the System's Mandatory Access Controls 	|
| 2.6.2.4.5 Record Attempts to Alter Logon and Logout Events				| 8.1.8 Collect Login and Logout Events						|
| 2.6.2.4.6 Record Attempts to Alter Process and Session Initiation Information		| 8.1.9 Collect Session Initiation Information					|
| 2.6.2.4.7 Ensure auditd Collects Discretionary Access Control Permission Modification	| 8.1.10 Collect Discretionary Access Control Permission Modification Events	|
| 2.6.2.4.8 Ensure auditd Collects Unauthorized Access Attempts to Files		| 8.1.11 Collect Unsuccessful Unauthorized Access Attempts to Files 		|
| 2.6.2.4.9 Ensure auditd Collects Information on the Use of Privileged Commands	| 8.1.12 Collect Use of Privileged Commands					|
| 2.6.2.4.10 Ensure auditd Collects Information on Exporting to Media			| 8.1.13 Collect Successful File System Mounts					|
| 2.6.2.4.11 Ensure auditd Collects Files Deletion Events by User			| 8.1.14 Collect File Deletion Events by User					|
| 2.6.2.4.12 Ensure auditd Collects System Administrator Actions			| 8.1.15 Collect Changes to System Administration Scope (sudoers) 		|
| N/A											| 8.1.16 Collect System Administrator Actions (sudolog)				|
| 2.6.2.4.13 Ensure auditd Collects Information on Kernel Module Loading and Unloading	| 8.1.17 Collect Kernel Module Loading and Unloading 				|
| 2.6.2.4.14 Make the auditd Configuration Immutable					| 8.1.18 Make the Audit Configuration Immutable					|

As you can see, they're pretty much identical, so it's probably a good starting point. You can find rules for these in the ```stig.rules``` example.

### What else to audit?

Here is something else that we might be interested in:

* Log file tampering
* Access of private keys (e.g. ~/.gnupg/secring.gpg)
* Programs executed from /tmp and other world-writable places
* Screen locking
* Firewall changes
* Suspend / hibernate
* WWW server executing random stuff
* Listening sockets
* All file changes under web root
* When root executes file that is owned by someone else
* setresuid?
* ptrace
* dup2

#### tmp execs

For instance with the following rule:

```
auditctl -w /tmp -p x -k exec
```

You can spot potentially malicious stuff. Here's an example of Metasploit's session handling upgrading a shell to a meterpreter session:

```
----
time->Tue Jan 19 14:54:53 2016
type=PATH msg=audit(1453208093.787:13): item=0 name="/tmp/VMylO" inode=277938 dev=08:01 mode=0100755 ouid=1000 ogid=1000 rdev=00:00
type=CWD msg=audit(1453208093.787:13):  cwd="/run/shm"
type=EXECVE msg=audit(1453208093.787:13): argc=1 a0="/tmp/VMylO"
type=SYSCALL msg=audit(1453208093.787:13): arch=c000003e syscall=59 per=400000 success=yes exit=0 a0=16874a8 a1=16874d0 a2=1687608 a3=0 items=1 ppid=4053 pid=4059 auid=1000 uid=1000 gid=1000 euid=1000 suid=1000 fsuid=1000 egid=1000 sgid=1000 fsgid=1000 tty=pts1 ses=4 comm="VMylO" exe="/tmp/VMylO" key="exec"
```

Notes
-----

* pam_loginuid.so enables the login auditing (```type=USER_LOGIN```)

References
----------

* <https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Security_Guide/chap-system_auditing.html>
@severi:harden.sh.git$ view auditd.md 
@severi:harden.sh.git$ cat auditd.md 
auditd
======

* Promiscuous

Rules
-----

### What to audit?

As I had no idea, I had to resort to different hardening guides.

Here's a comparison between the [NSA RHEL guide](http://nsa.gov/ia/_files/os/redhat/rhel5-guide-i731.pdf) and the [CIS Debian 8 benchmark](https://benchmarks.cisecurity.org/downloads/browse/index.cfm?category=benchmarks.os.linux.debian) (version v1.0.0 - 12-31-2015):

| NSA											| CIS										|
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 2.6.2.4.1 Records Events that Modify Date and Time Information			| 8.1.4 Record Events That Modify Date and Time Information			|
| 2.6.2.4.2 Record Events that Modify User/Group Information				| 8.1.5 Record Events That Modify User/Group Information			|
| 2.6.2.4.3 Record Events that Modify the System's Network Environment			| 8.1.6 Record Events That Modify the System's Network Environment 		|
| 2.6.2.4.4 Record Events that Modify the System's Mandatory Access Controls		| 8.1.7 Record Events That Modify the System's Mandatory Access Controls 	|
| 2.6.2.4.5 Record Attempts to Alter Logon and Logout Events				| 8.1.8 Collect Login and Logout Events						|
| 2.6.2.4.6 Record Attempts to Alter Process and Session Initiation Information		| 8.1.9 Collect Session Initiation Information					|
| 2.6.2.4.7 Ensure auditd Collects Discretionary Access Control Permission Modification	| 8.1.10 Collect Discretionary Access Control Permission Modification Events	|
| 2.6.2.4.8 Ensure auditd Collects Unauthorized Access Attempts to Files		| 8.1.11 Collect Unsuccessful Unauthorized Access Attempts to Files 		|
| 2.6.2.4.9 Ensure auditd Collects Information on the Use of Privileged Commands	| 8.1.12 Collect Use of Privileged Commands					|
| 2.6.2.4.10 Ensure auditd Collects Information on Exporting to Media			| 8.1.13 Collect Successful File System Mounts					|
| 2.6.2.4.11 Ensure auditd Collects Files Deletion Events by User			| 8.1.14 Collect File Deletion Events by User					|
| 2.6.2.4.12 Ensure auditd Collects System Administrator Actions			| 8.1.15 Collect Changes to System Administration Scope (sudoers) 		|
| N/A											| 8.1.16 Collect System Administrator Actions (sudolog)				|
| 2.6.2.4.13 Ensure auditd Collects Information on Kernel Module Loading and Unloading	| 8.1.17 Collect Kernel Module Loading and Unloading 				|
| 2.6.2.4.14 Make the auditd Configuration Immutable					| 8.1.18 Make the Audit Configuration Immutable					|

As you can see, they're pretty much identical, so it's probably a good starting point. You can find rules for these in the ```stig.rules``` example.

### What else to audit?

Here is something else that we might be interested in:

* Log file tampering
* Access of private keys (e.g. ~/.gnupg/secring.gpg)
* Programs executed from /tmp and other world-writable places
* Screen locking
* Firewall changes
* Suspend / hibernate
* WWW server executing random stuff
* Listening sockets
* All file changes under web root
* When root executes file that is owned by someone else
* setresuid?
* ptrace
* dup2

#### tmp execs

For instance with the following rule:

```
auditctl -w /tmp -p x -k exec
```

You can spot potentially malicious stuff. Here's an example of Metasploit's session handling upgrading a shell to a meterpreter session:

```
----
time->Tue Jan 19 14:54:53 2016
type=PATH msg=audit(1453208093.787:13): item=0 name="/tmp/VMylO" inode=277938 dev=08:01 mode=0100755 ouid=1000 ogid=1000 rdev=00:00
type=CWD msg=audit(1453208093.787:13):  cwd="/run/shm"
type=EXECVE msg=audit(1453208093.787:13): argc=1 a0="/tmp/VMylO"
type=SYSCALL msg=audit(1453208093.787:13): arch=c000003e syscall=59 per=400000 success=yes exit=0 a0=16874a8 a1=16874d0 a2=1687608 a3=0 items=1 ppid=4053 pid=4059 auid=1000 uid=1000 gid=1000 euid=1000 suid=1000 fsuid=1000 egid=1000 sgid=1000 fsgid=1000 tty=pts1 ses=4 comm="VMylO" exe="/tmp/VMylO" key="exec"
```

Notes
-----

* pam_loginuid.so enables the login auditing (```type=USER_LOGIN```)

References
----------

* <https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Security_Guide/chap-system_auditing.html>