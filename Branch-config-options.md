The `tby_add_config()` script inside a branch can modify a number of config options. These are the available options.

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
<code lang="gml"><strong>TbyConfig.Skin</strong>,</code><br />
<code lang="gml">skin:Array</code><br />
</td>

<!-- Description -->
<td>Sets the textbox skin.</td> 

<!-- Example -->
<td>
<pre lang="gml">
var _skin = [
  sprTbySkinFrameA,
  sprTbySkinBubbleA,
  sprTbySkinPauseA,
  sprTbySkinArrowA
]
tby_branch_create([
  tby_add_config(
    TbyConfig.Skin,
    _skin
  )
]);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyConfig.Instance</strong>,</code><br />
<code lang="gml">instance_id:Number</code><br />
</td>

<!-- Description -->
<td>Sets the instance for text bubbles until it is changed again or the branch is finished.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  tby_add_config(
    TbyConfig.Instance, 
    instance_find(objTest, 0)
  )
]);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyConfig.Callback</strong>,</code><br />
<code lang="gml">script_id:Number</code><br />
</td>

<!-- Description -->
<td>Sets a callback script to be called right when the branch is finished.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  tby_add_config(
    TbyConfig.Callback, 
    my_callback_script
  )
]);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyConfig.Placement</strong>,</code><br />
<code lang="gml">placement:TbyPlacement</code><br />
</td>

<!-- Description -->
<td>Sets the placement of normal textboxes to be one of the following: <code>TbyPlacement.Top</code>, <code>.Middle</code>, <code>.Bottom</code> or <code>.Auto</code>.
<code>TbyPlacement.Auto</code> automatically adjust the placement to never obscure the instance defined as <code>tby_normal_object_respect_auto</code> in the config. It is also the default.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  tby_add_config(
    TbyConfig.Placement, 
    TbyPlacement.Top
  )
]);
</td>
</td>

</tr>
<!-- -->
<!-- -->
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyConfig.Sound</strong>,</code><br />
<code lang="gml">sound_asset:Number</code><br />
</td>

<!-- Description -->
<td>Sets the sound to be played when characters appear.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  tby_add_config(
    TbyConfig.Sound, 
    sndTbySpeechDefault
  )
]);
</td>
</td>

</tr>
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyConfig.SoundPitch</strong>,</code><br />
<code lang="gml">pitch_range:Array</code><br />
</td>

<!-- Description -->
<td>Sets the random range a text sound is pitched.
When the array is only one entry long, set the pitch to that level.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  tby_add_config(
    TbyConfig.SoundPitch, 
    [0.8, 1.2]
  )
]);
</td>
</td>

</tr>
<!-- New entry -->
<tr>

<!-- Definition -->
<td>
<code lang="gml"><strong>TbyConfig.WaveSize</strong></code>&nbsp;/<br />
<code lang="gml"><strong>TbyConfig.WaveFrequency</strong></code>&nbsp;/<br />
<code lang="gml"><strong>TbyConfig.WaveSpeed</strong></code>&nbsp;/<br />
<code lang="gml"><strong>TbyConfig.ShakeSize</strong></code>&nbsp;/<br />
<code lang="gml"><strong>TbyConfig.ShakeSpeed</strong></code>&nbsp;/<br />
<code lang="gml"><strong>TbyConfig.RainbowWeight</strong></code>&nbsp;/<br />
<code lang="gml"><strong>TbyConfig.RainbowSpeed</strong></code>,
<br />
<code lang="gml">pitch_range:Array</code><br />
</td>

<!-- Description -->
<td>Various config options for scribble text effects. The defaults are all defined in the config file.</td> 

<!-- Example -->
<td>
<pre lang="gml">
tby_branch_create([
  tby_add_config(
    TbyConfig.WaveSpeed, 
    0.1
  )
]);
</td>
</td>
</table>