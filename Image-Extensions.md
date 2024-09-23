## Base64 Image
> Initializes an `Image` from a Base64-encoded string.

This failable initializer attempts to create an `Image` instance using a Base64-encoded string representation of image data.

**Parameters**
- `base64String`: A `String` containing the Base64-encoded representation of the image data.

``` swift
public init?(base64String: String)
```

**Examples:**
``` swift 
let base64String = "iVBORw0KGgoAAAANSUhEUgAAAOEAA..."

if let image = Image(base64String: base64String) {
    // Use the image in SwiftUI
} else {
    // Handle failure to decode the Base64 string
}
```

<br/>

***

<br/>