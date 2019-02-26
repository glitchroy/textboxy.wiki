# `TbyType`s

### Table of contents
- [Different textboxes](#Different-textboxes)
- [Flow control](#Flow-control)
- [Technical](#Technical)
---

## Different textboxes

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
<code lang="gml"><strong>TbyType.Normal</strong>,</code><br />
<code lang="gml">message:String,</code><br />
<code lang="gml">?placement:TbyPlacement</code>
</td>

<!-- Description -->
<td>Shows the <code>message</code> in a normal textbox. If no placement is given, the global setting is used.</td>

<!-- Example -->
<td>
<pre lang="gml">
// Long form
tby_branch_add(TbyType.Normal, "Normal textbox!");
</pre>
<pre lang="gml">
// Shorthand
tby_branch_add("Normal textbox!");
</pre>
<pre lang="gml">
// Explicit positioning
tby_branch_add("Normal textbox!", TbyPlacement.Middle);
</pre>
<pre lang="gml">
// Global positioning
// Default is Auto
tby_branch_set(
  TbyOption.SetPlacement, 
  TbyPlacement.Top
);
tby_branch_add("Normal textbox!");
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
<code lang="gml"><strong>TbyType.Bubble</strong>,</code><br />
<code lang="gml">message:String,</code><br />
<code lang="gml">?instance_id:Number</code>
</td>

<!-- Description -->
<td>Shows the <code>message</code> in a text bubble. If no instance is given, the global setting is used. Not having a talking instance defined may lead to undesired results.</td>

<!-- Example -->
<td>
<pre lang="gml">
// Long form
tby_branch_add(TbyType.Bubble, "Text bubble!");
</pre>
<pre lang="gml">
// Shorthand
// "§" as the character can be changed in the config file
tby_branch_add("§Text bubble");
</pre>
<pre lang="gml">
// Explicit instance
tby_branch_add("§Text bubble", instance_find(objTest, 0));
</pre>
<pre lang="gml">
// Global instance option
tby_branch_set(
  TbyOption.SetInstance, 
  instance_find(objTest, 0)
);
tby_branch_add("§Text bubble");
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
<code lang="gml"><strong>TbyType.Choice</strong>,</code><br />
<code lang="gml">message:String,</code><br />
<code lang="gml">choiceArray:String[],</code><br />
<code lang="gml">?placement:TbyPlacement</code>
</td>

<!-- Description -->
<td>Shows the <code>message</code> and two choice options below it. A choice is always presented as a <code>TbyType.Normal</code> textbox. If no placement is given, the global setting is used.</td> 

<!-- Example -->
<td>
<pre lang="gml">
// Long form
tby_branch_add(
  TbyType.Choice, 
  "What do I choose?", 
  ["Choice A!", "Choice B!"]
);
</pre>
<pre lang="gml">
// Explicit positioning
tby_branch_add(
  TbyType.Choice, 
  "What do I choose?", 
  ["Choice A!", "Choice B!"],
  TbyPlacement.Middle
);
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
</table>

## Flow Control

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
<code lang="gml"><strong>TbyType.ChoiceResult</strong>,</code><br />
<code lang="gml">choiceIndex:Number,</code><br />
<code lang="gml">&lt;any other TbyType&gt;,</code>
<code lang="gml">&lt;any other TbyType&gt;</code>

</td>

<!-- Description -->
<td>Is <strong>only executed</strong> when the <code>choiceIndex</code> <strong>matches with the last selected choice</strong>. The last selected choice is tracked by the variable <code lang="gml">global.tby_choice_result</code>. Any other <code>TbyType</code> can be nested, even <code>TbyType.Batch</code>.</td>

<!-- Example -->
<td>
<pre lang="gml">
// Assuming the following command before
tby_branch_add(
  TbyType.Choice, 
  "A choice:",
  ["Choice A", "Choice B"]
);
...
</pre>
<pre lang="gml">
// Simple choice branch
...
tby_branch_add(TbyType.Normal, "What does normal say?")
tby_branch_add(TbyType.ChoiceResult, 0, TbyType.Normal, "Normal says A!");
tby_branch_add(TbyType.ChoiceResult, 1, TbyType.Normal, "Normal says B!");

</pre>
<pre lang="gml">
// Simple choice branch using TbyType.Normal shorthand
...
tby_branch_add("What does normal say?")
tby_branch_add(TbyType.ChoiceResult, 0, "Normal says A!");
tby_branch_add(TbyType.ChoiceResult, 1, "Normal says B!");
</pre>
<pre lang="gml">
// See the advanced examples for examples with
// TbyType.Terminate and TbyType.Label/TbyType.GoTo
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
<code lang="gml"><strong>TbyType.Batch</strong>,</code><br />
<code lang="gml">typeArray:Array</code><br />
</td>

<!-- Description -->
<td>Inserts an array of commands as <code>tby_branch_add()</code> calls. Useful for defining the message elsewhere.</td> 

<!-- Example -->
<td>
<pre lang="gml">
// Example for a generic "sign" object

// Sign CREATE event
branch_name = "event_" + string(id)
batch = []
</pre>
<pre lang="gml">
// Sign INSTANCE CREATION Code (in a room)
batch = [
    [TbyType.Option, TbyOption.SetInstance, id],
    ["$I am a sign."],
    ["$What, you didn't think I could talk?"],
    [TbyType.Wait, 1],
    ["You slowly walk away from the sign."]
]
</pre>
<pre lang="gml">
// Sign USER event
// This gets called when the sign is talked to
tby_branch_create(branch_name);
tby_branch_use(branch_name);
tby_branch_set(TbyOption.SetPlacement, TbyPlacement.Auto);
tby_branch_add(TbyType.Batch, batch);
tby_branch_run(branch_name)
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
<code lang="gml"><strong>TbyType.Label</strong>,</code><br />
<code lang="gml">identifier:String</code><br />
<br />
<code lang="gml"><strong>TbyType.GoTo</strong>,</code><br />
<code lang="gml">identifier:String</code><br />
</td>

<!-- Description -->
<td>Marks a point in the branch where execution can be jumped to later.</td> 

<!-- Example -->
<td>
<pre lang="gml">
// Basic example
tby_branch_add("Hello there.");
tby_branch_add(TbyType.Label, "beginning");
//
tby_branch_add(TbyType.Choice, "Would you help me out?", ["Sure.", "Nah."]);
tby_branch_add(TbyType.ChoiceResult, 1, "Please! I will just ask again!!");
tby_branch_add(TbyType.ChoiceResult, 1, TbyType.GoTo, "beginning");
//
tby_branch_add(TbyType.ChoiceResult, 0, "Thank you.");
</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
</table>

## Technical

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
<code lang="gml"><strong>TbyType.Wait</strong>,</code><br />
<code lang="gml">seconds:Number</code><br />
</td>

<!-- Description -->
<td>Delays the next command for <code>seconds</code>.</td>

<!-- Example -->
<td>
<pre lang="gml">
// Pause for 2 seconds
tby_branch_add("It's going to be legen- wait for it-");
tby_branch_add(TbyType.Wait, 2);
tby_branch_add("-dary!!");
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
<code lang="gml"><strong>TbyType.Terminate</strong></code><br />
</td>

<!-- Description -->
<td>Clears the branch when called and immediately cancels execution.</td>

<!-- Example -->
<td>
<pre lang="gml">
// Basic use
tby_branch_add("Hi there");
tby_branch_add(TbyType.Terminate);
tby_branch_add("This will never be seen.");
</pre>
<pre lang="gml">
// Used in flow control
tby_branch_add(TbyType.Choice, "Explode?", ["No", "Yes"]);
tby_branch_add(TbyType.ChoiceResult, 0, "Seems reasonable.");
tby_branch_add(TbyType.ChoiceResult, 0, TbyType.Terminate);
//
tby_branch_add(TbyType.ChoiceResult, 1, "For real?!", ["NO", "YES"]);
tby_branch_add(TbyType.ChoiceResult, 0, "Good.");
tby_branch_add(TbyType.ChoiceResult, 0, TbyType.Terminate);
tby_branch_add(TbyType.ChoiceResult, 1, "Fine. KABLOW!!!");

</pre>
</td>
</td>

</tr>
<!-- -->
<!-- -->
</table>
