## Web View
> A SwiftUI view that wraps a `WKWebView` for displaying web content.

``` swift
public init(urlString: String)
```

**Example**
``` swift
NavigationView {
    WebView(urlString: "https://www.example.com")
}
```

<br/>

***

<br/>

## Highlighted Text
> A view that displays text with alternating colors, allowing specific segments of the text to be highlighted.

The `HighlightedText` struct is designed to facilitate the display of text with custom highlighting. It takes a localized string value and applies different colors to alternating segments of the text based on a specified delimiter.

**Parameters**
- `text`: A localized string representing the text to be displayed. Segments of the text that should be
  highlighted must be wrapped in caret (`^`) within the localized string.
- `color`: The color to use for the regular text.
- `highlightedColor`: The color to use for the highlighted text segments.
- `isHighlightedBold`: A boolean indicating whether the highlighted text should be bold.

``` swift
public init(
    _ text: String.LocalizationValue,
    color: Color,
    highlightedColor: Color,
    isHighlightedBold: Bool = false
)
```

**Example**
``` swift
HighlightedText(
    "Hello, ^world^! Welcome to ^ViewKit^.",
    color: .blue.opacity(0.3),
    highlightedColor: .blue
) // "world" & "ViewKit" will be highlighted.
```

<br/>

***

<br/>

## Cached Async Image
> Creates a view that loads and caches an image asynchronously from a given URL, with the option to specify its content mode.

**`Important`**: If the `urlString` is nil or the image failed to fetch, a placeholder image will be displayed.

**`Tip`** Placeholder image can be configured using `ViewKitConfig.shared.placeholderImage`.

**Parameters**
- `urlString`: An optional `String` representing the URL of the image to be loaded.
- `contentMode`: The `ContentMode` that defines how the image is scaled and positioned within it's frame.

``` swift
public init(
    urlString: String?,
    contentMode: ContentMode
)
```

**Example**
``` swift
CachedAsyncImage(urlString: "https://www.example.com/image.png", contentMode: .fit)
    .frame(maxWidth: 400, maxHeight: 250)
    .clipped()
```

<br/>

***

<br/>

## Carousel
> A `SwiftUI` view that presents a horizontally auto scrollable collection of items with optional indicators to show the current selection.

Creates a `Carousel` with the specified data, identifier key path, and content view for each element.

**Parameters**
- `data`: A collection of elements to be displayed in the carousel.
- `id`: A key path for identifying elements in the data.
- `showsIndicators`: A Boolean indicating if indicators should be shown. Default is `true`.
- `content`: A closure that produces a view for each element in the data.

``` swift
public init(
    _ data: Data,
    id: KeyPath<Data.Element, Id>,
    showsIndicators: Bool = true,
    @ViewBuilder content: @escaping (Data.Element) -> Content
) where Indicator == EmptyView
```

**Example**
``` swift
struct ContentView: View {
    let items = ["Item 1", "Item 2", "Item 3"]

    var body: some View {
        Carousel(items, id: \.self) { item in
            Text(item)
                .frame(maxWidth: .infinity, maxHeight: 200)
                .background(.blue)
                .roundedCorners(10)
        }
    }
}
```

<br/>

Creates a `Carousel` with the specified data, identifier key path, content view, and a custom indicator view for each element.

**Parameters**
- `data`: A collection of elements to be displayed in the carousel.
- `id`: A key path for identifying elements in the data.
- `content`: A closure that produces a view for each element in the data.
- `indicator`: A closure that produces a custom indicator view for each element, taking the data element and a `Bool` indicating if it’s the current index.

``` swift
public init(
    _ data: Data,
    id: KeyPath<Data.Element, Id>,
    @ViewBuilder content: @escaping (Data.Element) -> Content,
    @ViewBuilder indicator: @escaping (Data.Element, Bool) -> Indicator
)
```

**Example**
``` swift
struct ContentView: View {
    let items = ["Item 1", "Item 2", "Item 3"]

    var body: some View {
        Carousel(items, id: \.self) { item in
            Text(item)
                .frame(maxWidth: .infinity, maxHeight: 200)
                .background(.blue)
                .roundedCorners(10)
        } indicator: { item, isActive in
            Capsule()
                .fill(.blue.opacity(isSelected ? 1 : 0.3))
                .frame(width: isSelected ? 24 : 8, height: 8)
        }
    }
}
```

<br/>

***

<br/>

## Input Field
> A customizable text field that supports validation, secure input, and optional placeholders.

Creates a `InputField` with a non localized placeholder.

**Parameters:**
- `text`: A binding to the text input, which updates the field’s content.
- `isSecure`: A binding to a `Bool` value that indicates whether the field is a secure text field. Default is `false`
- `placeholder`: An optional `String` that serves as a placeholder for the text field.
- `validator`: An optional ``ValidationType`` to be used for input validation.
- `onChangeValidation`: A closure that is called with an optional ``ValidationError`` when the text changes.
- `onEndValidation`: A closure that is called with an optional ``ValidationError`` when the user stops typing.

``` swift
public init(
    _ text: Binding<String>,
    isSecure: Binding<Bool> = .constant(false),
    placeholder: String? = nil,
    validator: ValidationType? = nil,
    onChangeValidation: ((ValidationError?) -> Void)? = nil,
    onEndValidation: ((ValidationError?) -> Void)? = nil
)
```

**Example**
``` swift
InputField(
    $email, 
    placeholder: "Enter your email", 
    validator: .email, 
    onChangeValidation: { error in
        // Display Error...
    }
)
.keyboardType(.emailAddress)
```

<br/>

Creates a `InputField` with a localized placeholder.

**Parameters**
- text: A binding to the text input, which updates the field’s content.
- isSecure: A binding to a `Bool` value that indicates whether the field is a secure text field. Default is `false`
- localizedPlaceholder: A `LocalizedStringKey` that serves as a localized placeholder for the text field.
- validator: An optional ``ValidationType`` to be used for input validation.
- onChangeValidation: A closure that is called with an optional ``ValidationError`` when the text changes.
- onEndValidation: A closure that is called with an optional ``ValidationError`` when the user ends editing the field.

``` swift 
public init(
    _ text: Binding<String>,
    isSecure: Binding<Bool> = .constant(false),
    localizedPlaceholder: LocalizedStringKey,
    validator: ValidationType? = nil,
    onChangeValidation: ((ValidationError?) -> Void)? = nil,
    onEndValidation: ((ValidationError?) -> Void)? = nil
)
```

**Example**
``` swift
InputField(
    $password, 
    isSecure: $isSecure, 
    localizedPlaceholder: "Enter your password", 
    validator: .password,
    onEndValidation: { error in
        // Display Error...
    }
)
.font(.body.bold())
```

<br/>

***

<br/>

## OTP Fields
> Displays a series of customizable input fields for entering a One-Time Password (OTP).

**Parameters**
- `pins`: A binding to an array of strings representing the individual pins for the OTP fields. It is important that this array is initialized with empty strings to ensure proper count behavior, as the view relies on the number of elements in this array to determine how many fields to display.
- `spacing`: The spacing between the OTP fields. Default value is `24`.
- `content`: A closure that produces the content for each OTP field. It takes two parameters:
  - An `Int` representing the index of the current field.
  - A `Bool` indicating whether the field is currently focused.
- `onSubmit`: A closure that is called when all values are added.

``` swift
public init(
    pins: Binding<[String]>,
    spacing: CGFloat = 24,
    content: @escaping (Int, Bool) -> Content,
    onSubmit: @escaping () -> Void
)
```

**Example**
``` swift
struct ContentView: View {
    @State private var pins = [String](repeating: "", count: 4)

    var body: some View {
        OTPFields(pins: $pins, spacing: 21) { index, isFocused in
            TextField(text: $pins[index], label: {})
                .font(.title3.bold())
                .foregroundStyle(.blue)
                .frame(width: 74, height: 84)
                .roundedBorder(radius: 20, style: Color.secondary)
                .background {
                    Rectangle()
                        .fill(.secondary)
                        .frame(height: 1)
                        .padding(.horizontal, 20)
                        .opacity(pins[index].isEmpty ? 1 : 0)
                }
        } onSubmit: {
            // All values are added...
        }
        .padding()
    }
}
```

<br/>

***

<br/>

## Collapsable Group
> A collapsable view with a header and content view, providing optional customizations.

The `CollapsableGroup` offers a collapsible view group, with the ability to customize its header, content, and spacing, and provides the option for users to tap the header to toggle the expanded state. The `header` and `content` views are passed as closures and the expanded state is controlled externally through the `isExpanded` binding.

**Parameters**
- `isExpanded`: A binding to a `Bool` value that determines whether the group is expanded or collapsed. When `true`, the content is visible, otherwise, it is hidden.
- `isHeaderTappable`: A `Bool` value that indicates whether tapping on the header should toggle the collapsed/expanded state. The default is `true`.
- `spacing`: A `CGFloat` value representing the vertical spacing between the header and the content. The default is `8`.
- `header`: A `ViewBuilder` that constructs the view to be used as the header of the collapsable group.
- `content`: A `ViewBuilder` that constructs the view to be used as the content of the collapsable group, which will be shown or hidden based on the `isExpanded` state.

``` swift
public init(
    isExpanded: Binding<Bool>,
    isHeaderTappable: Bool = true,
    spacing: CGFloat = 8,
    @ViewBuilder header: () -> Header,
    @ViewBuilder content: () -> Content
)
```

**Example**
``` swift
struct ContentView: View {
   @State private var isExpanded = false

   var body: some View {
       CollapsableGroup(isExpanded: $isExpanded) {
           HStack {
               Text("Header")
               Image(systemName: isExpanded ? "chevron.up" : "chevron.down")
           }
       } content: {
           Text("Content")
       }
   }
}
```

<br/>

***

<br/>

## Dashed Line
> Draws a dashed line that can be either horizontal or vertical, and it's appearance can be customized with various parameters such as color, line width, and dash length.

**Parameters**
- `color`: The color of the dashed line.
- `lineWidth`: The width of the line. The default value is `1`.
- `dash`: The length of each dash segment in the line. The default value `10`.
- `direction`: The direction of the line, either `.horizontal` or `.vertical`. The default value is `.horizontal`.

``` swift
public init(
    color: Color,
    lineWidth: CGFloat = 1,
    dash: CGFloat = 10,
    direction: LineDirection = .horizontal
)
```

**Example**
``` swift
struct ContentView: View {
    var body: some View {
        VStack {
            // Horizontal dashed line
            DashedLine(
                color: .gray,
                lineWidth: 2,
                dash: 5,
                direction: .horizontal
            )
            .frame(height: 1)

            // Vertical dashed line
            DashedLine(
                color: .blue,
                lineWidth: 2,
                dash: 8,
                direction: .vertical
            )
            .frame(width: 1, height: 100)
        }
    }
}
```

<br/>

***

<br/>







