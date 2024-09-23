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