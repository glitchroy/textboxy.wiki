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
<code lang="gml">[ev,wait,&lt;number&gt;]</code><br />
</td>

<!-- Description -->
<td>Waits for <code>number</code> seconds.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_add(
  "Stop![ev,wait,0.5] Wait a second![ev,wait,1] Huh."
);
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
<code lang="gml">[ev,speed,&lt;number&gt;]</code><br />
</td>

<!-- Description -->
<td>Changes the text speed. A higher <code>number</code> means a higher wait time between steps, resulting in a slower speed. The default can be changed in the config.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_add(
  "Stop![ev,wait,0.5] Wait a second![ev,wait,1] Huh."
);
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
<code lang="gml">[ev,script,&lt;script_name&gt;,&lt;optional_arguments&gt;]</code><br />
</td>

<!-- Description -->
<td>Calls the specified script with optional arguments.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_add(
  "I'll show you a message box!
  [ev,script,show_message,Hey there]"
);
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
tby_branch_add(
  "I look [newFont]different somehow...[/f]!"
);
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
tby_branch_add(
  "I can't [c_red]believe it[/c_red]!"
);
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
tby_branch_add(
  "Everything is [rainbow]awesome[/rainbow]!"
);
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
<td>Draws the text in a moving wave form. Strength can be adjusted on a per-branch level using <code>TbyOption.SetWave</code>. The default can be changed in the config.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_add(
  "Why, [wave]hello there[/wave]..."
);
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
<td>Draws the text in a shaky fashion. Strength can be adjusted on a per-branch level using <code>TbyOption.SetShake</code>. The default can be changed in the config.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_add(
  "[shake]I'm scared![/shake]"
);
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
tby_branch_add(
  "Look at this: [sprTest,0]"
);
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
<code lang="gml">[fa_left]</code>,<code lang="gml">[fa_center]</code>or<code lang="gml">[fa_right]</code><br />
</td>

<!-- Description -->
<td>Aligns the text horizontally.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_add(
  "Look at this: [sprTest,0]"
);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
</table>