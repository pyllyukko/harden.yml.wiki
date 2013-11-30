This is an access control matrix I made, so I could get a better view of how different mechanisms affects different operations. It's still a work-in-progress.

<table>
  <tr>
    <th>Control</th><th>Affects root?</th><th>login</th><th>logoutd</th><th>su</th><th>sudo</th><th>OpenSSH</th><th>xscreensaver</th>
  </tr>
  <tr>
    <td>NOLOGINS_FILE</td><td>No</td><td>Yes</td><td></td><td></td><td></td><td>Yes</td><td>No</td>
  </tr>
  <tr>
    <td>Password locked</td><td>Yes</td><td></td><td></td><td></td><td></td><td>Yes</td><td></td>
  </tr>
  <tr>
    <td>Password expired</td><td></td><td></td><td></td><td></td><td></td><td>No***</td><td>No</td>
  </tr>
  <tr>
    <td>/sbin/nologin as shell</td><td>Yes</td><td></td><td></td><td>Yes</td><td></td><td>No**</td><td></td>
  </tr>
  <tr>
    <td>/etc/porttime</td><td>Yes</td><td>Yes*</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>/etc/limits: L</td><td>No</td><td>Yes</td><td></td><td>Yes</td><td></td><td>No</td><td></td>
  </tr>
  <tr>
    <td>Failure limit exceeded (faillog)</td><td>Yes</td><td>Yes</td><td></td><td></td><td></td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>/etc/securetty</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>/etc/login.access</td><td>Yes</td><td>Yes</td><td></td><td></td><td></td><td>No</td><td></td>
  </tr>
  <tr>
    <td>/etc/suauth</td><td>No</td><td>N/A</td><td>N/A</td><td>Yes</td><td>N/A</td><td>N/A</td><td>N/A</td>
  </tr>
  <tr>
    <td>Account expired</td><td></td><td>Yes</td><td></td><td></td><td></td><td>Yes</td><td></td>
  </tr>
  <tr>
    <td>Missing home dir</td><td></td><td></td><td></td><td></td><td></td><td>No</td><td></td>
  </tr>
</table>
<table>
<tr>
<td>*</td><td>If PORTTIME_CHECKS_ENAB in /etc/login.defs</td>
</tr>
<tr>
<td>**</td><td>Users can still connect and authenticate with **ssh -N** and do malicious stuff like tunnel traffic through the server, or connect to other services through the server's loopback address</td>
</tr>
<tr>
<td>***</td><td>With PubkeyAuthentication</td>
</tr>
</table>

## Log messages
<table>
<tr>
<th>Service</th><th>Message to user (if any)</th><th>Log message</th><th>Control</th>
</tr>
<tr>
<td>login</td><td>Too many logins.</td><td>
<ul>
<li>No logins allowed for `user'</li>
<li>Too many logins (max 1) for user</li>
</ul>
</td><td>/etc/limits</td>
</tr>
<tr>
<td>login</td><td>Invalid login time</td><td>invalid login time for 'user' on '/dev/tty1'</td><td>/etc/porttime</td>
</tr>
<tr>
<td>login</td><td></td><td>LOGIN 'user' REFUSED on '/dev/tty1'</td><td>/etc/login.access</td>
</tr>
<tr>
<td>login</td><td>Your password is inactive.  Contact the system administrator.</td><td></td><td>Password expired</td>
</tr>
</table>

## shadow suite

This is how shadow suite is being [built in Slackware
14.1](ftp://ftp.slackware.com/pub/slackware/slackware-14.1/source/a/shadow/shadow.SlackBuild):

```
shadow will be compiled with the following features:

        auditing support:               no
        CrackLib support:               no
        PAM support:                    no
        SELinux support:                no
        ACL support:                    yes
        Extended Attributes support:    yes
        tcb support (incomplete):       no
        shadow group support:           yes
        S/Key support:                  no
        SHA passwords encryption:       yes
        nscd support:                   yes
```

### faillog
*faillog* is mysterious. You can set the defaults for non-existent UIDs with *--all --user RANGE*, but when you use *useradd* without the *--no-log-init* parameter, it resets the values for that UID to zero. Also the man page says that the created user is not added to the lastlog database, which might cause problems.

I think this whole thing in shadow suite is somehow inconsistent. This is what
is said on the *src/useradd.c* file:

```
/*
 * Initialize faillog and lastlog entries for this UID in case
 * it belongs to a previously deleted user. We do it only if
 * no user with this UID exists yet (entries for shared UIDs
 * are left unchanged).  --marekm
 */
/* local, no need for xgetpwuid */
if ((!lflg) && (getpwuid (user_id) == NULL)) {
        faillog_reset (user_id);
        lastlog_reset (user_id);
}
```

That's kinda odd, since *useradd* doesn't seem to do UID 'recycling', which is
also stated in the *adduser* script:

```
# This setting enables the 'recycling' of older unused UIDs.
# When you userdel a user, it removes it from passwd and shadow but it will
# never get used again unless you specify it expliticly -- useradd (appears to) just
# look at the last line in passwd and increment the uid.  I like the idea of 
# recycling uids but you may have very good reasons not to (old forgotten
# confidential files still on the system could then be owned by this new user).
# We'll set this to no because this is what the original adduser shell script
# did and it's what users expect.
recycleuids=no
```

...And if it did, that would be a grande bad idea(tm).

#### Bug

There is also some bug/feature in faillog, when running it against zero sized db:

```
# ls -l /var/log/faillog 
-rw-r--r-- 1 root root 0 Oct  5 00:03 /var/log/faillog
# faillog -l 300 -m 1 -u root
# faillog -u root
Login       Failures Maximum Latest                   On

root            0        1   01/01/70 02:00:00 +0200  
# faillog -l 300 -m 1 -u root
# faillog -u root
Login       Failures Maximum Latest                   On

root            0        1   01/01/70 02:00:00 +0200   [300s lock]
```

### porttime

For some reason, you need to specify the rules differently for *logoutd* and
*login*:

 * login requires absolute path with */dev/* prefix
 * logoutd without

You can apparenly create a custom message for *logoutd* (from
*src/logoutd.c*):
```
#ifndef HUP_MESG_FILE
#define HUP_MESG_FILE "/etc/logoutd.mesg"
#endif
```

## TODO
* xdm
* Examples of different log messages
