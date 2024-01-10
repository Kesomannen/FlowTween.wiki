# Overview

FlowTween is built with modularity and extensibility in mind, with all the interfaces and lower level classes public for you to customize.

# Tween Factories

Tween factories simplify the process of creating tweens that animate a specific property. They have three parts: a getter, setter and lerp function (linear interpolation). You *can* define your own factory type by implementing `ITweenFactory<T, in THolder>`, but using one of the built-in ones is usually easier and works perfectly fine:

```cs
public class MyComponent : MonoBehaviour {
    public float MyProperty;

    void Start() {
        var tweenFactory = new FloatTweenFactory<MyComponent>(
            getter: component => component.MyProperty,
            setter: (component, value) => component.MyProperty = value
        );

        // Tweens MyProperty to 10 over 1 second.
        this.Tween(tweenFactory, 10).SetDuration(1);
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

Sometimes you only want to tween one part of a property, like the X position of an object. To do this, there is the `ICompositeTweenFactory<T, in THolder, TComponent, in TComponentId>`, which has two extra generic parameters. The first is the type of the components of the composite, for example `float` for a `Vector3`. The second is a type to identify the components of the composite, usually an enum. For `Vector3`, there is the `Axis` enum, which has the members `X`, `Y` and `Z`.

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

## ReflectionTweenFactory



# Extending the Tweener

## Adding tween targets