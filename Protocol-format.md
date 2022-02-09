handshake phase


sending phase
request
<table>
  <tr>
    <td colspan="1">length (int32)</td><td colspan="5">body (byte array)</td>
  </tr>
  <tr>
    <td colspan="1"></td>
    <td colspan="1">length of methods name (int32)</td><td colspan="1">methods name (byte array)</td>
    <td colspan="1">length of param (int32)</td><td colspan="1">param (byte array)</td>
    <td colspan="1">...</td>
  </tr>
</table>

example.
<table>
  <tr>
    <td colspan="1">18</td><td colspan="5">body (byte array)</td>
  </tr>
  <tr>
    <td colspan="1"></td>
    <td colspan="1">4</td><td colspan="1">echo</td>
    <td colspan="1">4</td><td colspan="1">param0</td>
  </tr>
</table>

response