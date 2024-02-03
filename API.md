# Overview

You can use FlowTween's API like most other tweening libraries, with some minor differences.

```cs
transform.TweenRotationZ(180)
    .SetDuration(1) // the duration cannot be specified in the previous method
    .EaseOut(EaseType.Back);
```

But this is quite verbose and leaves magic numbers buried in the code.
A more designer friendly way is to serialize a `TweenSettings` field.

```cs
[SerializeField] TweenSettings _tweenSettings;

transform.TweenRotationZ(180).Apply(_tweenSettings);
```

`TweenSettings` contains properties that affect how a tween looks and "feels", like the duration and easing.
Going an extra step and changing the type to `TweenSettingsProperty` allows you to save the configuration to a scriptable object (see [Editor#Templates](https://github.com/Kesomannen/FlowTween/wiki/Editor#templates)), enabling global style management right in the editor.

This is the core focus of FlowTween: to move as much of the authoring to the editor as possible. The editor functionality is also easily extendible to suit your own needs (see [Extending FlowTween](https://github.com/Kesomannen/FlowTween/wiki/Extending-FlowTween)). Despite this there is still an extensive API, but keep in mind the primary focus of the library is not here.

# Tweens

The main tween class is `Tween<T>` which has a non-generic base class called `TweenBase`. The most common way to create tweens is with extension methods. You can then use a builder-like pattern to configure your tween.

```cs
public void Start() {
    transform.TweenY(20)
        .From(-20)
        .SetDuration(1.5f)
        .SetDelay(2)
        .EaseInOut(EaseType.Sine)
        .Loop(LoopMode.PingPong)
        .OnUpdate(value = Debug.Log(value))
        .OnComplete(() => gameObject.SetActive(false))
        .SetIgnoreTimescale();
}
```

By default, and if we are at runtime, the created tween is ran automatically by the `TweenManager`.