## Capsule Border
> Adds a capsule-shaped border around a view with a specified style and line width.

This function allows you to apply a capsule-shaped border to any view using a customizable `ShapeStyle` for the border color and
appearance. You can also specify the line width of the border.

**Parameters**
- `style`: A generic `ShapeStyle` that defines the appearance of the border (e.g., Color, LinearGradient, etc.).
- `lineWidth`: A `CGFloat` value that specifies the width of the border line. The default value is `1`.

``` swift
public func capsuleBorder<Style: ShapeStyle>(
    style: Style,
    lineWidth: CGFloat = 1
) -> some View
```

**Example**
``` swift
struct ContentView: View {
    var body: some View {
        Text("Hello, World!")
            .padding()
            .capsuleBorder(style: .blue, lineWidth: 2)
    }
}
```

<br/>

***

<br/>

## Circle Border
> Adds a circle-shaped border around a view with a specified style and line width.

This function allows you to apply a circle-shaped border to any view using a customizable `ShapeStyle` for the border color and appearance. You can also specify the line width of the border.

**Parameters**
- `style`: A generic `ShapeStyle` that defines the appearance of the border (e.g., Color, LinearGradient, etc.).
- `lineWidth`: A `CGFloat` value that specifies the width of the border line. The default value is `1`.

``` swift
public func circleBorder<Style: ShapeStyle>(
    style: Style,
    lineWidth: CGFloat = 1
) -> some View
```

**Examples:**
``` swift
struct ContentView: View {
    var body: some View {
        Text("Hello, World!")
            .padding()
            .circleBorder(style: .blue, lineWidth: 2)
    }
}
````

<br/>

***

<br/>

## Rounded Border
> Adds a rounded border around a view with a specified radius, style and line width.

This function allows you to apply a rounded border to any view using corner radius and a customizable `ShapeStyle` for the border color and appearance. You can also specify the line width of the border.

**Parameters**
- `radius`: A `CGFloat` value that defines the radius of the rounded corners.
- `style`: A generic `ShapeStyle` that defines the appearance of the border (e.g., Color, LinearGradient, etc.).
- `lineWidth`: A `CGFloat` value that specifies the width of the border line. The default value is `1`.

``` swift
public func roundedBorder<Style: ShapeStyle>(
    radius: CGFloat
    style: Style,
    lineWidth: CGFloat = 1
) -> some View
```

**Examples:**
``` swift
struct ContentView: View {
    var body: some View {
        Text("Hello, World!")
            .padding()
            .roundedBorder(radius: 8, style: .blue, lineWidth: 2)
    }
}
````

<br/>

***

<br/>