<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [<samp>TbyConfig.Skin</samp>](#samptbyconfigskinsamp)
- [<samp>TbyConfig.Instance</samp>](#samptbyconfiginstancesamp)
- [<samp>TbyConfig.Callback</samp>](#samptbyconfigcallbacksamp)
- [<samp>TbyConfig.Placement</samp>](#samptbyconfigplacementsamp)
- [<samp>TbyConfig.Sound</samp>](#samptbyconfigsoundsamp)
- [<samp>TbyConfig.SoundPitch</samp>](#samptbyconfigsoundpitchsamp)
- [Text effect options for scribble](#text-effect-options-for-scribble)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
---

The `tby_add_config()` script inside a branch can modify a number of config options. These are the available options.

## <samp>TbyConfig.Skin</samp>
Sets the textbox skin.
### Reference
```js
tby_add_config(TbyConfig.Skin, skin:Array)
```
### Example
```js
var _skin = [
  sprTbySkinFrameA,
  sprTbySkinBubbleA,
  sprTbySkinPauseA,
  sprTbySkinArrowA
];

tby_branch_create([
  /* ... */
  tby_add_config(TbyConfig.Skin, _skin),
  /* ... */
]);
```


## <samp>TbyConfig.Instance</samp>
Sets the instance for text bubbles until it is changed again or the branch is finished.
### Reference
```js
tby_add_config(TbyConfig.Instance, instance:Number)
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_config(TbyConfig.Instance, instance_find(objMyObj, 0)),
  /* ... */
]);
```


## <samp>TbyConfig.Callback</samp>
Sets a callback script to be called right when the branch is finished.
### Reference
```js
tby_add_config(TbyConfig.Callback, script_id:Number)
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_config(TbyConfig.Callback, my_callback_script),
  /* ... */
]);
```


## <samp>TbyConfig.Placement</samp>
Sets the placement of normal textboxes to be one of the following: `TbyPlacement.Top`, `.Middle`, `.Bottom` or `.Auto`. `TbyPlacement.Auto` automatically adjust the placement to never obscure the instance defined as `tby_game_object_respect_auto` in the config. It is also the default.
### Reference
```js
tby_add_config(TbyConfig.Placement, placement:TbyPlacement)
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_config(TbyConfig.Placement, TbyPlacement.Top),
  /* ... */
]);
```


## <samp>TbyConfig.Sound</samp>
Sets the sound effect to be played when characters appear.
### Reference
```js
tby_add_config(TbyConfig.Sound, sound_asset:Number)
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_config(TbyConfig.Sound, sndTbySpeechDefault),
  /* ... */
]);
```


## <samp>TbyConfig.SoundPitch</samp>
Sets the random range a text sound is pitched. When the array is only one entry long, set the pitch to that level.
### Reference
```js
tby_add_config(TbyConfig.SoundPitch, pitch_range:Array)
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_config(TbyConfig.SoundPitch, [0.8, 1.2]),
  /* ... */
]);
```


## Text effect options for scribble
Various options to control the text effects scribble provides.
### Reference
```js
tby_add_config(TbyConfig.WaveSize, value:Number)
tby_add_config(TbyConfig.WaveFrequency, value:Number)
tby_add_config(TbyConfig.WaveSpeed, value:Number)
tby_add_config(TbyConfig.ShakeSize, value:Number)
tby_add_config(TbyConfig.ShakeSpeed, value:Number)
tby_add_config(TbyConfig.RainbowWeight, value:Number)
tby_add_config(TbyConfig.RainbowSpeed, value:Number)
```
### Example
```js
tby_branch_create([
  /* ... */
  tby_add_config(TbyConfig.WaveSpeed, 0.1),
  /* ... */
]);
```