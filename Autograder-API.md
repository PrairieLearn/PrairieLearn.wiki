<table>
<!------------------------------------>
<tr>
<th>Path</th>
<th>Method</th>
<th>Description</th>
<th>Send</th>
<th>Receive</th>
</tr>
<!------------------------------------>
<tr>
<td><tt>/grading/status</tt></td>
<td>GET</td>
<td>Information about the grading queue.</td>
<td></td>
<td><pre>{
  length: 4,
}</pre></td>
</tr>
<!------------------------------------>
<tr>
<td><tt>/grading/next</tt></td>
<td>GET</td>
<td>Get the next item that needs grading.</td>
<td></td>
<td><pre>{
  valid: true,
  id: 2456232,
  qInstance: &lt;qInstance&gt;,
  submission: &lt;submission&gt;,
}</pre></td>
</tr>
<!------------------------------------>
<tr>
<td><tt>/grading</tt></td>
<td>POST</td>
<td>Submit a grading.</td>
<td></td>
<td><pre>{
  id: 2456232,
  grading: &lt;grading&gt;,
}</pre></td>
</tr>
<!------------------------------------>
</table>
