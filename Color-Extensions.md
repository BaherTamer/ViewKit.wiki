## As UIColor
> Converts a SwiftUI `Color` to a `UIColor`.

``` swift
public var asUIColor: UIColor
```

**Examples:**
``` swift
let uiColor = Color.red.asUIColor
```

<br/>

***

<br/>

## Hexadecimal Color
> Initializes a `Color` from a hexadecimal `String`.

This initializer allows you to create a `Color` instance using a hexadecimal string that represents the color in either RGB (12-bit, 24-bit) or ARGB (32-bit) formats. If the provided hex string is invalid or not in one of the expected formats, the initializer defaults to an opaque black color (#000000).

**It supports different hex string lengths:**
- 3 characters (RGB, 12-bit), where each digit is repeated.
- 6 characters (RGB, 24-bit), where no alpha value is provided (assumes fully opaque).
- 8 characters (ARGB, 32-bit), where the first two characters represent the alpha (opacity) value.

**Parameters**
- `hex`: A `String` representing the hexadecimal color value. It can include the hash symbol `(#)` at the beginning, and the initializer will ignore any non-alphanumeric characters.

``` swift
public init(hex: String)
```

**Examples:**
``` swift
let color1 = Color(hex: "#FF5733")   // RGB (24-bit)
let color2 = Color(hex: "#FFF")      // RGB (12-bit)
let color3 = Color(hex: "#80FF5733") // ARGB (32-bit)
```

<br/>

***

<br/>