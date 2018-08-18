This page contains each Kotlin code sample from the rest of the documentation, converted to Java, so that they can be linked to.

## Style Appliers

```java
Paris.style(myView).apply(R.style.MyStyle);

// Is equivalent to
new MyViewStyleApplier(myView).apply(R.style.MyStyle);
```

## Style Builders

```java
Style style = Paris.styleBuilder(myView)
        .add(R.style.MyStyle)
        .build()

// Is equivalent to
Style style = new MyViewStyleApplier.StyleBuilder(myView)
        .add(R.style.MyStyle)
        .build();
```