# `TbyOption`s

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
<code lang="gml"><strong>TbyOption.SetShake</strong>,</code><br />
<code lang="gml">intensity:Number</code><br />
</td>

<!-- Description -->
<td>Sets the intensity for the [shake] control code.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_set(TbyOption.SetShake, 3);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyOption.SetWave</strong>,</code><br />
<code lang="gml">intensity:Number</code><br />
</td>

<!-- Description -->
<td>Sets the intensity for the [wave] control code.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_set(TbyOption.SetWave, 4);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyOption.SetInstance</strong>,</code><br />
<code lang="gml">instance_id:Number</code><br />
</td>

<!-- Description -->
<td>Sets the instance for text bubbles until it is changed again or the branch is finished.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_set(
  TbyOption.SetInstance, 
  instance_find(objTest, 0)
);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyOption.SetCallback</strong>,</code><br />
<code lang="gml">script_id:Number</code><br />
</td>

<!-- Description -->
<td>Sets a callback script to be called right when the branch is finished.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_set(
  TbyOption.SetCallback, 
  my_callback_script
);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyOption.SetPlacement</strong>,</code><br />
<code lang="gml">placement:TbyPlacement</code><br />
</td>

<!-- Description -->
<td>Sets the placement of normal textboxes to be one of the following: <code>TbyPlacement.Top</code>, <code>TbyPlacement.Middle</code>, <code>TbyPlacement.Bottom</code> or <code>TbyPlacement.Auto</code>.<code>TbyPlacement.Auto</code> automatically adjust the position to never obscure the entity defined as <code>tby_object_respect_auto_placement</code> in the config. It is also the default.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_set(
  TbyOption.SetPlacement, 
  TbyPlacement.Top
);
</td>
</td>

</tr>
<!-- -->
<!-- -->
</table>