<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [<samp>TbyBranch</samp>](#tbybranch)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
---

This article provides a full API reference for scripts intended to be used by the user.  
- `variable:Type` syntax refers to the expected type the variable should have
- `?variable:Type` denotes that the argument is optional
- `variable:Type = value` denotes that the variable has a default value of `value` if no other value is provided

# <samp>TbyBranch</samp>
<table>
<!-- -->
<!-- -->

<tr>
  <th>

`TbyBranch` lifecycle</th>
  <th>Note</th>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_branch_create(command_list:Array)
</pre>
</td>

<!-- Note -->
<td></td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_branch_run(branch:TbyBranch,
               destroy_on_finish:Boolean = false)</pre>
</td>

<!-- Note -->
<td>

`TbyBranch` is an array value returned by `tby_branch_create()`.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_branch_destroy(branch:TbyBranch)
</pre>
</td>

<!-- Note -->
<td>


</td> 

</td>
</tr>

<tr>
  <th>

`TbyCmd` for branches

</th>
  <th>Note</th>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_box(text:String,
			?placement:TbyPlacement)
</pre>
</td>

<!-- Note -->
<td>

`TbyPlacement` is either `TbyPlacement.Bottom`, `.Middle`, `.Top` or `.Auto`.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_bubble(text:String,
               ?instance:Number)
</pre>
</td>

<!-- Note -->
<td>

`instance` is a GML instance `id`, so something like `instance_find(objMyObject, 0)`. No object references (e.g. `objMyObject`) should be used.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_choice(text:String,
			   choice_a:String,
			   choice_b:String,
               option_a:TbyBranch,
               option_b:TbyBranch,
               ?placement:TbyPlacement)
</pre>
</td>

<!-- Note -->
<td>

`option_a` and `option_b` are arrays in the same form as the usual TbyBranch syntax.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_config(config:TbyConfig,
               value:any);
</pre>
</td>

<!-- Note -->
<td>

Please see [branch config options](https://github.com/glitchroy/textboxy/wiki/Branch-config-options) for valid `TbyConfig` values.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_script(script:Script,
               ?...arguments:any)
</pre>
</td>

<!-- Note -->
<td>

`script` is a script resource, e.g. `function`. Do not call the function, e.g. `function()`.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_set_var(identifier:String,
                value:any,
                instance = id)
</pre>
</td>

<!-- Note -->
<td>

`identifier` is a string representation of a variable. `instance` is the instance scope for the variable, defaulting to the calling instance (`id`).
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_set_global(identifier:String,
                   value:any)
</pre>
</td>

<!-- Note -->
<td>

The string identifier should not include the `global.` prefix.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_pause(seconds:Number)
</pre>
</td>

<!-- Note -->
<td>

Decimals are allowed.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_label(label_name:String)
</pre>
</td>

<!-- Note -->
<td>


</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_goto(label_name:String)
</pre>
</td>

<!-- Note -->
<td>


</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_exit()
</pre>
</td>

<!-- Note -->
<td>


</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- Definition -->
<td>
<pre lang="gml">
tby_add_if(compare_a:TbyPointer,
           comparison:TbyCondition,
           compare_b:TbyPointer,
		   if_true:TbyBranch,
           ?if_false:TbyBranch)
</pre>
</td>

<!-- Note -->
<td>

Please see [Conditionals and pointers](https://github.com/glitchroy/textboxy/wiki/Conditionals-and-pointers) for an explanation. The `if_false` branch is optional.
</td> 

</td>
</tr>

<!-- Row -->
<tr>

<!-- -->
<!-- -->
</table>