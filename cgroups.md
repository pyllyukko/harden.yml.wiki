cgroups in Slackware
--------------------

* [Using libcgroup Tools](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/resource_management_guide/chap-using_libcgroup_tools)
* [Control Groups](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v1/cgroups.html)
* [cgroups](https://wiki.archlinux.org/title/Cgroups)
* [Introduction to Control Groups](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/resource_management_guide/ch01)
* [A Linux sysadmin's introduction to cgroups](https://www.redhat.com/sysadmin/cgroups-part-one)
* Slackware 15 probably doesn't properly support cgroup v2 as the tooling was introduced in [v2.0](https://github.com/libcgroup/libcgroup/releases/tag/v2.0) and Slackware 15 has [0.41](https://github.com/libcgroup/libcgroup/releases/tag/v0.41)
* [Resource Management Guide](https://docs.fedoraproject.org/en-US/Fedora/17/html-single/Resource_Management_Guide/index.html)
* [Device Whitelist Controller](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v1/devices.html)

From [slackware64-current's ChangeLog](https://ftp.osuosl.org/pub/slackware/slackware64-current/ChangeLog.txt):

```
Sun Jan 26 21:35:58 UTC 2025
a/libcgroup-3.1.0-x86_64-1.txz:  Upgraded.
  Thanks to 0XBF for the many upgrade hints.
a/sysvinit-scripts-15.1-noarch-25.txz:  Rebuilt.
  rc.S: support mounting cgroups v2 (but still default to v1).
  Please note that unless you have a specific need for cgroups v2, it is better
  to stick with v1. In particular, rc.cgred is no longer supported with v2.
  Thanks to 0XBF.
```

### Services

* `rc.cgconfig` is responsible for loading `/etc/cgconfig.conf`
* `rc.cgred` (CGroups Rules Engine Daemon) (`cgrulesengd`) places processes into appropriate cgroups based in `/etc/cgrules.conf` configuration
    * ["Cgrulesengd is a hack anyway."](https://github.com/libcgroup/libcgroup/issues/84#issuecomment-1004197908)

### Commands

* `lssubsys -am`
* `mount|grep cgroup`
* [Listing Controllers](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/resource_management_guide/sec-obtaining_information_about_control_groups-libcgroup#Listing_Controllers)
* `lscgroup`

Mount controllers:

```
for controller in cpuset cpu cpuacct blkio memory devices freezer net_cls perf_event net_prio pids misc; do mount -t cgroup -o ${controller} none /sys/fs/cgroup/${controller}; done
```

### Devices

Some tests.

```
crw-rw-rw- 1 root tty 5, 2 Nov 14 20:41 /dev/ptmx
```

On the server:

```
# echo 'c 5:2 rwm' 1>/sys/fs/cgroup/devices/daemons/httpd/devices.deny
```

On Metasploit:

```
meterpreter > shell -t
[*] env TERM=xterm HISTFILE= /usr/bin/script -qc /bin/bash /dev/null
Process 29615 created.
Channel 5 created.
script: failed to create pseudo-terminal: Operation not permitted
```

```
meterpreter > shell
Process 13870 created.
Channel 9 created.
python -c 'import pty;pty.spawn("/bin/bash")'
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/usr/lib64/python2.7/pty.py", line 165, in spawn
    pid, master_fd = fork()
  File "/usr/lib64/python2.7/pty.py", line 107, in fork
    master_fd, slave_fd = openpty()
  File "/usr/lib64/python2.7/pty.py", line 29, in openpty
    master_fd, slave_name = _open_terminal()
  File "/usr/lib64/python2.7/pty.py", line 70, in _open_terminal
    raise os.error, 'out of pty devices'
OSError: out of pty devices
```

### Problems

```
/usr/sbin/cgconfigparser; error loading /etc/cgconfig.conf: Cgroup one of the needed subsystems is not mounted
```
