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

## faillog
*faillog* is mysterious. You can set the defaults for non-existent UIDs with *--all --user RANGE*, but when you use useradd without the *--no-log-init* parameter, it resets the values for that UID to zero. Also the man page says that the created user is not added to the lastlog database, which might cause problems.

## TODO
* xdm
* Examples of different log messages
