The header byte is a 8 bit signal to treat better the messages your client or server will be receiving.

## Header byte table:

<table style="width:100%" border="1px">
<tr>
    <th>Representation </th>
    <th>Signal</th>
    <th>Meaning</th>
</tr>
<tr>
     <td>PING</td>
     <td>0</td>
     <td>Just one byte signal asking if the connection still alive</td>
</tr>
<tr>
     <td>SYNC</td>
     <td>1</td>
     <td>Send and receive a position to keep all clients synchronized</td>
</tr>
<tr>
     <td>CHAT</td>
     <td>2</td>
     <td>Every byte after that one is treat as an ASCII text message</td>
</tr>
<tr>
     <td>INPUT</td>
     <td>3</td>
     <td>Broadcasts a player input to every connected client **Not implemented yet**</td>
</tr>
<tr>
     <td>HELLO</td>
     <td>4</td>
     <td>Signal to Authenticate and create a instance of a connected client</td>
</tr>
<tr>
     <td>GOODBYE</td>
     <td>5</td>
     <td>Just a signal sent from a client to disconnect itself from the server</td>
</tr>
<tr>
     <td>JOIN</td>
     <td>6</td>
     <td>Signal to broadcast to everybody to create a local instance</td>
</tr>
<tr>
     <td>HANDSHAKE</td>
     <td>7</td>
     <td>Response signal for the client know if it was accepted</td>
</tr>
<tr>
     <td>ALERT</td>
     <td>8</td>
     <td>Signal to advise custom things. Be creative!</td>
</tr>
<tr>
     <td>ERROR</td>
     <td>255</td>
     <td>Tell somebody that it needs to connect to the server first.</td>
</tr>
</table>