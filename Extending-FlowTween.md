# Overview

FlowTween is built with modularity and extensibility in mind, with all the interfaces and lower level classes public for you to customize.

# Tween Factories

Tween factories simplify the process of creating tweens that animate a specific property. They have three parts: a getter, setter and lerp function (linear interpolation). You *can* define your own factory type by implementing `ITweenFactory<T, in THolder>`, but most often the built-in ones will suffice and spare you some boilerplate.
```cs
public class MyComponent : MonoBehaviour {
    public float MyProperty;

    void Start() {
        var tweenFactory = new TweenFactory<float, MyComponent>(
            getter: component => component.MyProperty,
            setter: (component, value) => component.MyProperty = value,
            lerp: Mathf.LerpUnclamped
        );
 
        // using a built-in factory type
        tweenFactory = new FloatTweenFactory<MyComponent>(
            getter: component => component.MyProperty,
            setter: (component, value) => component.MyProperty = value
        );

        // Tweens MyProperty to 10 over 1 second.
        this.Tween(tweenFactory , 10).SetDuration(1);
    }
}
```

To make this usable anywhere and smoother to use, declare a static field and an extension method:

```cs
public class MyComponent : MonoBehaviour {
    public float MyProperty;

    void Start() {
        // Tweens MyProperty to 10 over 1 second.
        this.TweenMyProperty(10).SetDuration(1);
    }
}

public static class MyComponentTweens {
    public static FloatTweenFactory<MyComponent> MyProperty { get; } = new FloatTweenFactory<MyComponent>(
        getter: component => component.MyProperty,
        setter: (component, value) => component.MyProperty = value
    );
    
    public static Tween<float> TweenMyProperty(this MyComponent component, float value) => component.Tween(MyProperty, value);
}
```

This is how easy it is to add your own types of tweens, and actually how the built-in ones are implemented!

```cs
// Actual FlowTween code
public static class TransformTweens {
    public static Vector3TweenFactory<Transform> Position { get; } = new(t => t.position, (t, v) => t.position = v);

    public static Tween<Vector3> TweenPosition(this Transform transform, Vector3 position) => transform.Tween(Position, position);
}
```

There are `ITweenFactory<T, in THolder>` implementations for all of the following types:
- `float`
- `Vector2`
- `Vector3`
- `Quaternion`
- `Color`

## Composite factories

Sometimes you only want to tween one part of a property, like the X position of an object. To do this, there is the `ICompositeTweenFactory`. It is already implemented for some of the built-in factory types.

```cs
public class MyComponent : MonoBehaviour {
    public Vector3 MyProperty;

    void Start() {
        var tweenFactory = new Vector3TweenFactory<MyComponent>(
            getter: component => component.MyProperty,
            setter: (component, value) => component.MyProperty = value
        );

        // Tween the X value to 10 over 0.5 seconds.
        this.Tween(tweenFactory, Axis.X, 10).SetDuration(0.5f);
        
        // Tween the X and Z values to 10 and 20 respectively, over 3 seconds.
        this.Tween(tweenFactory, new [] { Axis.X, Axis.Z }, new Vector3(10, 0, 20)).SetDuration(3);
    }
}
```

A factory can implement multiple `ICompositeTweenFactory` interfaces, for instance `ColorTweenFactory` implements both for RGBA and HSV color spaces.

```cs
[RequireComponent(typeof(SpriteRenderer))]
public class MyComponent : MonoBehaviour {
    void Start() {
        var spriteRenderer = GetComponent<SpriteRenderer>();
        var factory = new ColorTweenFactory<SpriteRenderer>(c => c.color, (c, v) => c.color = v);
        // alternatively: var factory = SpriteRendererTweens.Color;

        // Tween the sprite's red value to 0.5.
        spriteRenderer.Tween(factory.AsRGBA(), RGBA.R, 0.5f).SetDuration(0.3f);

        // Tween the sprite's brightness (a.k.a value) to 0.
        spriteRenderer.Tween(factory.AsHSV(), HSV.V, 0).SetDuration(0.3f);
    }
}
```

Note that `.AsRGBA()` and `.AsHSV()` are needed, otherwise you can't compile to due an ambiguous call error.

## ReflectionTweenFactory

Creating tween factories can be tedious. To make it easier, there is the static `ReflectionTweenFactory` class, which uses reflection to dynamically create tween factories for any property.

```cs
public class MyComponent : MonoBehaviour {
    public Color MyProperty;

    void Start() {
        var factory = ReflectionTweenFactory.Create<ColorTweenFactory<MyComponent>>("MyProperty");

        // Shorthand for the above
        factory = ColorTweenFactory<MyComponent>.From("MyProperty");

        // Make the color hue shift over 1 second
        this.Tween(factory.AsHSV(), HSV.H, 1).SetDuration(1).From(0).Loop();
    }
}
```

There are also a couple of methods that automatically choose an appropriate tween factory type based on the type of the property.
The supported types for these are `float`, `Vector2`, `Vector3`, `Quaternion` and `Color`:

```cs
var factory = ReflectionTweenFactory.Create<Vector3, Transform>("position");
transform.Tween(factory, new Vector3(5, 0, 0));

// Shorthand for the above
transform.Tween("position", new Vector3(5, 0, 0));
```

Since this uses reflection under the hood (and a couple of heap allocations), the performance is significantly worse than using a manually created tween factory. It also doesn't provide any compile-time safety.

# Extending the Tweener

You can add your own targets to the Tweener in order to support more properties. You *can* define your own target type by implementing `ITweenTarget<T, in THolder>`, but as with tween factories, there are built-in ones for most use cases. 

To make a target available for the Tweener, it needs to be registered in `TweenerTargets` with an associated id. Because targets are not serializable, the registry resets every domain reload. To make sure your targets are always available, use the `[InitializeOnLoadMethod]` attribute.

```cs
[InitializeOnLoadMethod]
static void RegisterTweenerTargets() {
    // First create a factory to define the behavior of the target
    var factory = ColorTweenFactory<Image>.From("color");

    // The "FromTo" family of targets are the most common and simply
    // tween between two values, using a factory passed in the constructor
    // to get and set the property
    var target = new ColorFromToTweenerTarget<Image>(factory);

    // Naming scheme for ids is "<Component><Property>"
    TweenerTargets.Register("ImageColor", target);
}
```

Now you can use it like any other target:

![Custom Tweener Target](image0.png)
