<table>
  <tr>
    <th>Control</th><th>Affects root?</th><th>login</th><th>logoutd</th><th>su</th><th>sudo</th><th>OpenSSH</th><th>xscreensaver</th>
  </tr>
  <tr>
    <td>NOLOGINS_FILE</td><td>No</td><td>Yes</td><td>x</td><td>x</td><td>x</td><td>Yes</td><td>No</td>
  </tr>
  <tr>
    <td>Password locked</td><td>Yes</td><td>x</td><td>x</td><td>x</td><td>x</td><td>Yes</td><td>x</td>
  </tr>
  <tr>
    <td>/sbin/nologin as shell</td><td>Yes</td><td>x</td><td>x</td><td>Yes</td><td>x</td><td>x</td><td>x</td>
  </tr>
  <tr>
    <td>/etc/porttime</td><td>Yes</td><td>Yes*</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>/etc/limits: L</td><td>No</td><td>Yes</td><td>x</td><td>Yes</td><td>x</td><td>No</td><td>x</td>
  </tr>
  <tr>
    <td>Failure limit exceeded (faillog)</td><td>Yes</td><td>Yes</td><td>x</td><td>x</td><td>x</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>/etc/securetty</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>/etc/login.access</td><td>Yes</td><td>Yes</td><td>x</td><td>x</td><td>x</td><td>No</td><td>x</td>
  </tr>
  <tr>
    <td>/etc/suauth</td><td>No</td><td>N/A</td><td>N/A</td><td>Yes</td><td>N/A</td><td>N/A</td><td>N/A</td>
  </tr>
  <tr>
    <td>Account expired</td><td>x</td><td>Yes</td><td>x</td><td>x</td><td>x</td><td>Yes</td><td>x</td>
  </tr>
  <tr>
    <td>Missing home dir</td><td>x</td><td>x</td><td>x</td><td>x</td><td>x</td><td>No</td><td>x</td>
  </tr>
</table>
<table>
<tr>
<td>*</td><td>If PORTTIME_CHECKS_ENAB in /etc/login.defs</td>
</tr>
<tr>
<td>x</td><td>TODO</td>
</tr>
</table>