## Rounded Corners
> Rounds specified corners of a view with a given radius.

``` swift
public func roundedCorners(
    _ radius: CGFloat,
    corners: UIRectCorner = .allCorners
) -> some View
```

**Examples**
``` swift
Rectangle()
    .fill(.blue)
    .frame(width: 200, height: 100)
    .roundedCorners(20, corners: [.topLeft, .topRight])
```

<br/>

***

<br/>