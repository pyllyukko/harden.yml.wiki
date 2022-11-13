cgroups in Slackware
====================

* [Using libcgroup Tools](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/resource_management_guide/chap-using_libcgroup_tools)
* [Control Groups](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v1/cgroups.html)
* [cgroups](https://wiki.archlinux.org/title/Cgroups)
* [Introduction to Control Groups](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/resource_management_guide/ch01)
* [A Linux sysadmin's introduction to cgroups](https://www.redhat.com/sysadmin/cgroups-part-one)
* Slackware 15 probably doesn't properly support cgroup v2 as the tooling was introduced in [v2.0](https://github.com/libcgroup/libcgroup/releases/tag/v2.0) and Slackware 15 has [0.41](https://github.com/libcgroup/libcgroup/releases/tag/v0.41)
* [Resource Management Guide](https://docs.fedoraproject.org/en-US/Fedora/17/html-single/Resource_Management_Guide/index.html)
* [Device Whitelist Controller](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v1/devices.html)

Services
--------

* `rc.cgconfig` is responsible for loading `/etc/cgconfig.conf`
* `rc.cgred` (CGroups Rules Engine Daemon) (`cgrulesengd`) places processes into appropriate cgroups based in `/etc/cgrules.conf` configuration

Commands
--------

* `lssubsys -am`
* `mount|grep cgroup`
* [Listing Controllers](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/resource_management_guide/sec-obtaining_information_about_control_groups-libcgroup#Listing_Controllers)
* `lscgroup`

Mount controllers:

```
for controller in cpuset cpu cpuacct blkio memory devices freezer net_cls perf_event net_prio pids misc; do mount -t cgroup -o ${controller} none /sys/fs/cgroup/${controller}; done
```

Problems
--------

```
/usr/sbin/cgconfigparser; error loading /etc/cgconfig.conf: Cgroup one of the needed subsystems is not mounted
```
