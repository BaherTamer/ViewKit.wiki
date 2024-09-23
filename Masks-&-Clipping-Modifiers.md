## Rounded Corners
> Rounds specified corners of a view with a given radius.

This function provides a way to apply rounded corners to specific corners of a view using a custom `ViewModifier`. You can specify the radius for the rounding and which corners to round using `UIRectCorner`. The default behavior is to round all corners. The layout direction is taken into account to ensure the correct corners are rounded for both left-to-right and right-to-left layouts.

**Parameters**
- `radius`: A `CGFloat` value that defines the radius of the rounded corners.
- `corners`: A `UIRectCorner` value that specifies which corners to round. The default is `.allCorners`, which rounds all corners of the view.

``` swift
public func roundedCorners(
    _ radius: CGFloat,
    corners: UIRectCorner = .allCorners
) -> some View
```

**Examples**
``` swift
struct ContentView: View {
    var body: some View {
        Rectangle()
            .fill(.blue)
            .frame(width: 200, height: 100)
            .roundedCorners(20, corners: [.topLeft, .topRight])
    }
}
```

<br/>

***

<br/>