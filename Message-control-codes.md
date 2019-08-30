# Message control codes
<table>
<tr>
  <th>Definition</th>
  <th>Description</th>
  <th>Example</th>
</tr>

<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[pause,&lt;number&gt;]</code><br />
</td>

<!-- Description -->
<td>Pauses the text typewriter for <code>number</code> seconds.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "Stop![pause,0.5] Wait a second![pause,1] Huh."
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[speed,&lt;number&gt;]</code><br />
</td>

<!-- Description -->
<td>Changes the text speed. A higher <code>number</code> corresponds to a higher typewriter speed. The default can be changed in the config.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "Let's talk [speed,0.1]slowly[]."
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[script,&lt;script_name&gt;,&lt;optional_arguments&gt;]</code><br />
</td>

<!-- Description -->
<td>Calls the specified script with optional arguments.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "I'll show you a message box!
  [script,show_message,Hey there]"
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[wait]</code><br />
</td>

<!-- Description -->
<td>Waits for the user to press the advance key before continuing showing the message.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "Stop.[wait] Wait a minute."
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[&lt;font_name&gt;]</code><br />
</td>

<!-- Description -->
<td>Changes the font used.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "I look [newFont]different somehow...[/f]!"
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[c_&lt;color&gt;]</code>or<code>[#HEXCODE_IN_RGB]</code><br />
</td>

<!-- Description -->
<td>Changes the text color. The default is white and can be adjusted in the config. Color names can be adjusted in the <code>__scribble_string_to_colour</code> script (under <code>Lib &gt; textboxy &gt; Scribble &gt; Config</code>).</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "I can't [c_red]believe it[/c_red]!"
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[rainbow]</code><br />
</td>

<!-- Description -->
<td>Colors the text in a moving rainbow pattern.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "Everything is [rainbow]awesome[/rainbow]!"
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[wave]</code><br />
</td>

<!-- Description -->
<td>Draws the text in a moving wave form. Strength and Frequency can be adjusted on a per-branch level. The default can also be changed in the config.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "Why, [wave]hello there[/wave]..."
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[shake]</code><br />
</td>

<!-- Description -->
<td>Draws the text in a shaky fashion. Strength can be adjusted on a per-branch level. The default can also be changed in the config.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "[shake]I'm scared![/shake]"
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[&lt;name_of_sprite&gt;,&lt;image_index&gt;]</code><br />
</td>

<!-- Description -->
<td>Insert a static sprite using the specified image index.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "Look at this: [sprTest,0]"
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml">[fa_left]</code>,<code lang="gml">[fa_center]</code>or<code lang="gml">[fa_right]</code><br />
</td>

<!-- Description -->
<td>Aligns the text horizontally.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  "Look at this: [sprTest,0]"
]);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
</table>