Ordinarily views are styled via a generated Paris class. Calling `Paris.style(...)` or `Paris.styleBuilder(...)` automagically works regardless of the view type. In most cases that's all you need to know. For advanced usages it can be useful to understand what's going on under the hood.

## Style Appliers

For each styleable view Paris generates a `StyleApplier` implementation. For `MyView` the style applier would be named `MyViewStyleApplier` and the package is always the same as the view. This applies to custom views and to the supported Android views (for example a `ViewStyleApplier` class is generated).

Style appliers are responsible for applying style attribute values to views of their type. They also delegate to the style applier of the parent view type when necessary.

Whenever `Paris.style(myView)` is called, a new instance of `MyViewStyleApplier` is returned:
```java
Paris.style(myView).apply(R.style.MyStyle);

// Is equivalent to
new MyViewStyleApplier(myView).apply(R.style.MyStyle);
```

## Style Builders

Similarly, a `StyleBuilder` implementation is generated as a nested class in each `StyleApplier` class. For `MyView` the style builder would be named `MyViewStyleApplier.StyleBuilder`.

Style builders let you build complex styles that can be applied by style appliers.

Whenever `Paris.styleBuilder(myView)` is called, a new instance of `MyViewStyleApplier.StyleBuilder` is returned:
```java
Style style = Paris.styleBuilder(myView)
        .add(R.style.MyStyle)
        .build()

// Is equivalent to
Style style = new MyViewStyleApplier.StyleBuilder(myView)
        .add(R.style.MyStyle)
        .build();
```