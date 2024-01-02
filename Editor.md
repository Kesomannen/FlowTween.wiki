# Overview

FlowTween has great editor tooling that allows designers to create and customize tweens easily.

**Note: FlowTween uses the new UI Toolkit system for its editor capabilities. If you have an editor that only uses IMGUI (`OnInspectorGUI`), some of FlowTweens features will not work. This also goes for packages that override all editors with an IMGUI one, such as NaughtyAttributes.**

# Tween Settings

Serializing a `TweenSettings` will let you modify the properties that affect how a tween looks and "feels":

![Tween Settings 1](https://github.com/Kesomannen/FlowTween/assets/113015915/2419191d-1e57-4a84-920b-c250896f6e4d)

- **Duration:** duration of one cycle of the tween, in seconds.
- **Type:** the type of easing to use. This can be a preset ease or a custom animation curve.

    - **Preset Ease:** lets you choose a preset easing style. These can also be found on https://easings.net/.
    - **Custom Ease:** lets you define an animation curve to control the tween's easing. The tween starts out at time=0 and ends at time=1. The value can go above 1 or below 0, but it's recommended to keep it close to that range. The curve should be 0 when time is 0 and 1 when time is 1.

- **Loop Mode:** how the tween should loop. Note that looping tweens do not stop until explicitly cancelled from code.

    - **Loop:** makes the tween go from start to finish, then loop back to the start and repeat.
    - **Ping Pong:** makes the tween go from start to finish, then reverse and keep bouncing back and forth.

- **Preview:** pressing play will tween the bar according to the current settings, letting you preview the settings right in the editor.

## Templates

Changing the type from `TweenSettings` to `TweenSettingsProperty` allows you to create a `ScriptableObject` that holds shared settings.

![Tween Settings 2](https://github.com/Kesomannen/FlowTween/assets/113015915/ceb88c9b-d85b-4ce3-9468-e4cc7c36399b)

Editing without a template works like normal. Clicking the "Save" button will let you save the current configuration anywhere in the project.
You can edit the template in its own inspector and your edits will be reflected on the original, and vice versa. Assigning this template to a `TweenSettingsProperty` anywhere else will work the same way, letting you change a tween's feel everywhere at once!

You can also create a template directly by going to **Create > FlowTween > Tween Settings**:

![Tween Settings 3](https://github.com/Kesomannen/FlowTween/assets/113015915/ff478a8f-b127-44a9-a1af-a2c9ec8972f0)

# Tweener

The tweener is a powerful component that can tween tons of properties without a single line of code.

## Tweens

You can any number of tweens on a single Tweener, which are distinguished by their index.

![Tweener](https://github.com/Kesomannen/FlowTween/assets/113015915/95292e3f-ca5f-4d28-828e-85a93f2fd3b0)

- **Target:** the target property of the tween. Make sure the game object has the required component on it. The tweener will warn you if it's missing, but won't add it forcefully.
- Below the target data is shown. This depends on which target you chose, but usually it consists of a *Start* and an *End* section.

    - **Relative:** whether or not the value to the left is constant, or affected by the current value of the **Source**.
    - **Operation:** only applicable if **Relative** is true. What operation to use to get the relative value. For example, *Subtract* gives `Source Value - Value`.
    - **Source:** only applicable if **Relative** is true. Here a component from another game object can be assigned to use as the **Source**. IF unassigned, a component on the Tweener's own game object is used.

- **Settings:** a `TargetSettingsProperty` to apply to the resulting tween.
- **Play On Enable:** plays the tween whenever OnEnable is called.
- **Play On Disable:** plays the tween whenever the object is disabled using the `Disabling` system. **Does not trigger from normal OnDisable calls!**
- **Reset On Disable:** only applicable if **Play On Disable** is true. If enabled, the target property is reset after the tween finishes after being triggered via the `Disabling` system. For example, if you shrink the object to have it disappear, the object will reset to its original size when it is finally disabled.


## Other Settings 

- **Prevent Overlapping:** prevents multiple tweens from playing at once, unless they were started at the exact same time (for example using `PlayTweens(IEnumerable<int>)`)