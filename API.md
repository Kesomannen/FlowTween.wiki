# Overview

You can use FlowTween's API like most other tweening libraries:

```cs
transform
    .TweenRotationZ(180)
    .SetDuration(1) // the duration cannot be specified in the previous method
    .SetEase(EaseType.BackOut);
```

But this is quite verbose and leaves magic numbers buried in the code.
A more designer friendly way is to serialize a `TweenSettings` object.

```cs
[SerializeField] TweenSettings _tweenSettings;

transform.TweenRotationZ(180).Apply(_tweenSettings);
```

`TweenSettings` contains properties that affect how a tween looks and "feels", like the duration and easing.

They can also be created from code and reused wherever you want:

```cs
public static readonly TweenSettings Pop = new() {
    Duration = 0.3f,
    PresetEase = Ease.Out(EaseType.Back)
}
```
