## Capsule Border
> Adds a capsule-shaped border around a view with a specified style and line width.

``` swift
public func capsuleBorder<Style: ShapeStyle>(
    style: Style,
    lineWidth: CGFloat = 1
) -> some View
```

**Examples:**
``` swift
Text("Hello, World!")
    .padding()
    .capsuleBorder(style: .blue, lineWidth: 2)
````

<br/>

***

<br/>

## Circle Border
> Adds a circle-shaped border around a view with a specified style and line width.

``` swift
public func circleBorder<Style: ShapeStyle>(
    style: Style,
    lineWidth: CGFloat = 1
) -> some View
```

**Examples:**
``` swift
Text("Hello, World!")
    .padding()
    .circleBorder(style: .blue, lineWidth: 2)
````

<br/>

***

<br/>

## Rounded Border
> Adds a rounded border around a view with a specified radius, style and line width.

``` swift
public func roundedBorder<Style: ShapeStyle>(
    radius: CGFloat
    style: Style,
    lineWidth: CGFloat = 1
) -> some View
```

**Examples:**
``` swift
Text("Hello, World!")
    .padding()
    . roundedBorder(radius: 8, style: .blue, lineWidth: 2)
````

<br/>

***

<br/>