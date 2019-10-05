<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Events](#events)
  - [<samp>Pause</samp>](#samppausesamp)
  - [<samp>Speed</samp>](#sampspeedsamp)
  - [<samp>Script</samp>](#sampscriptsamp)
  - [<samp>Wait</samp>](#sampwaitsamp)
- [Formatting commands](#formatting-commands)
  - [<samp>Reset</samp>](#sampresetsamp)
  - [<samp>Font</samp>](#sampfontsamp)
  - [<samp>Color</samp>](#sampcolorsamp)
  - [<samp>Sprite</samp>](#sampspritesamp)
  - [<samp>Alignment</samp>](#sampalignmentsamp)
  - [Further formatting commands](#further-formatting-commands)
- [Formatting flags](#formatting-flags)
  - [<samp>Rainbow</samp>](#samprainbowsamp)
  - [<samp>Shake</samp>](#sampshakesamp)
  - [<samp>Wave</samp>](#sampwavesamp)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
---

# Events

## <samp>Pause</samp>
Pauses the text typewriter for `number` seconds.
### Reference
```gml
[pause,<number>]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("Stop![pause,0.5] Wait a second![pause,1] Huh."),
  /* ... */
]);
```


## <samp>Speed</samp>
Changes the text speed. A higher `number` corresponds to a higher typewriter speed. The default can be changed in the config.
### Reference
```gml
[speed,<number>]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("Let's talk [speed,0.1]slowly[]."),
  /* ... */
]);
```


## <samp>Script</samp>
Calls the specified script with optional arguments.
### Reference
```gml
[script,<script_name>,<optional_arguments>]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("I'll show you a message box![script,show_message,Hey there]"),
  /* ... */
]);
```


## <samp>Wait</samp>
Waits for the user to press the advance key before continuing showing the message.
### Reference
```gml
[script,<script_name>,<optional_arguments>]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("Stop.[wait] Wait a minute."),
  /* ... */
]);
```

# Formatting commands

## <samp>Reset</samp>
Resets all effects.
### Reference
```gml
[]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("[c_red]I'm red![] I'm default!"),
  /* ... */
]);
```


## <samp>Font</samp>
Changes the font used.
### Reference
#### Set
```gml
[<font_name>]
```
#### Unset
```gml
[/font] or [/f]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("I look [newFont]different somehow...[/f]!"),
  /* ... */
]);
```


## <samp>Color</samp>
Changes the text color.
### Reference
#### Set
```gml
[c_<color>] or [#HEXCODE_IN_RGB]
```
#### Unset
```gml
[/color] or [/c]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("I can't [c_red]believe it[/c]!"),
  /* ... */
]);
```


## <samp>Sprite</samp>
Insert a static sprite using the specified image index.
### Reference
```gml
[<name_of_sprite>,<image_index>]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("Cool sprites! [sprMySprite,0]"),
  /* ... */
]);
```


## <samp>Alignment</samp>
Aligns text to the left, right or center.
### Reference
```gml
[fa_left] or [fa_center] or [fa_right]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("[fa_right]I'm right!"),
  /* ... */
]);
```

## Further formatting commands
- <samp>Scale</samp>
- <samp>Slant</samp>

# Formatting flags

## <samp>Rainbow</samp>
Colors the text in a moving rainbow pattern.
### Reference
#### Set
```gml
[rainbow]
```
#### Unset
```gml
[/rainbow]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("Everything is [rainbow]awesome[/rainbow]!"),
  /* ... */
]);
```


## <samp>Shake</samp>
Draws the text in a shaky fashion. Strength can be adjusted on a per-branch level. The default can also be changed in the config.
### Reference
#### Set
```gml
[shake]
```
#### Unset
```gml
[/shake]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("[shake]I'm scared![/shake]"),
  /* ... */
]);
```


## <samp>Wave</samp>
Draws the text in a moving wave form. Strength and Frequency can be adjusted on a per-branch level. The default can also be changed in the config.
### Reference
#### Set
```gml
[wave]
```
#### Unset
```gml
[/wave]
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_box("Why, [wave]hello there[/wave]..."),
  /* ... */
]);
```