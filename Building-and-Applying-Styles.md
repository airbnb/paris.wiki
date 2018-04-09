Paris lets you apply styles programmatically to Android views, for example:
```java
Paris.style(textView).apply(R.style.Title1);
```

Where `textView` is an arbitrary `TextView` instance and `Title1` is defined as such:
```xml
<style name="Title1">
    <item name="android:paddingTop">20dp</item>
    <item name="android:textColor">#000000</item>
    <item name="android:textSize">30sp</item>
</style>
```

`textView`'s top padding, text color and text size will be changed according to `Title1`'s attribute values. Simple as that.

## Supported View Types and Attributes

For a list of currently supported attributes see [[Supported View Types and Attributes|Supported-View-Types-and-Attributes]].

Unsupported attributes are ignored when applying styles. With that said, adding support for new Android attributes is easy and is a great way to start contributing to Paris!

To support custom views attributes see [[Custom Views|]].

To support third-party view types see [[View Proxies|View-Proxies]].

## Combining Styles

Using style builders we can combine multiple styles and apply them as one:
```java
Paris.styleBuilder(textView)
        .add(R.style.MyGreenTextView)
        .add(R.style.MySmallTextView)
        .apply();
```

**Note:** We're calling `Paris.styleBuilder...` instead of `Paris.style...`.

Where `MyGreenTextView` and `MySmallTextView` are defined as follows:
```xml
<style name="MyGreenTextView">
    <item name="android:textColor">#00FF00</item>
    <item name="android:textSize">18sp</item>
</style>

<style name="MySmallTextView">
    <item name="android:textSize">14sp</item>
</style>
```

In cases where there's some overlap (here both styles define a `textSize`) the attribute value from the last style added prevails, in this case `MySmallTextView`'s `14sp`.

There is no limit to the number of styles that can be combined together.

## Defining Styles Programmatically

XML can be a bit of a drag. Style builders enable us to define styles programmatically:
```java
Paris.styleBuilder(textView)
        .textColor(Color.GREEN) // Using an actual value
        .textSizeRes(R.dimen.my_text_size_small) // Or a resource
        .apply();
```

They can be combined with style resources as well:
```java
Paris.styleBuilder(textView)
        .add(R.style.MyGreenTextView)
        .textSizeRes(R.dimen.my_text_size_small)
        .apply();
```

The same rules apply: the small text size takes precedence over the one defined in the `MyGreenTextView` style because it was specified last.

## Style Objects

It's also possible to save styles to apply them later:
```java
Style myStyle = Paris.styleBuilder(textView)
        .add(R.style.MyGreenTextView)
        .textSizeRes(R.dimen.my_text_size_small)
        .build();

// Later
Paris.style(anyTextView).apply(myStyle);
```

In this case a `TextView` instance is needed to access the style builder, but the resulting style is reusable and can be applied to any `TextView`. It is also possible to create style objects without a view instance, see [[Style Appliers and Builders|Style-Appliers-and-Builders]].