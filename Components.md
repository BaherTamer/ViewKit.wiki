## Web View
> A SwiftUI view that wraps a `WKWebView` for displaying web content.

``` swift
public init(urlString: String)
```

**Examples**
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

_Segments of the text that should be highlighted must be wrapped in caret (`^`)_

``` swift
public init(
    _ text: String.LocalizationValue,
    color: Color,
    highlightedColor: Color
)
```

**Examples**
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

**Important:** _If the `urlString` is nil or the image failed to fetch, a placeholder image will be displayed._

**Tip:** _Placeholder image can be configured using `ViewKitConfig.shared.placeholderImage`._

``` swift
public init(
    urlString: String?,
    contentMode: ContentMode
)
```

**Examples**
``` swift
CachedAsyncImage(urlString: "https://www.example.com/image.png", contentMode: .fit)
    .frame(maxWidth: 400, maxHeight: 250)
    .clipped()
```

<br/>

***

<br/>

## Carousel
> A `SwiftUI` view that presents a auto horizontally scrollable collection of items with optional indicators to show the current selection.

``` swift
public init(
    _ data: Data,
    id: KeyPath<Data.Element, Id>,
    showsIndicators: Bool = true,
    @ViewBuilder content: @escaping (Data.Element) -> Content
) where Indicator == EmptyView

// For custom indicator use:
public init(
    _ data: Data,
    id: KeyPath<Data.Element, Id>,
    @ViewBuilder content: @escaping (Data.Element) -> Content,
    @ViewBuilder indicator: @escaping (Data.Element, Bool) -> Indicator
)
```

**Example**
``` swift
VStack(spacing: 24) {
    Carousel(
        squads,
        id: \.id,
        showsIndicators: true,
        content: squadItem
    )
    
    Carousel(
        squads,
        id: \.id,
        content: squadItem,
        indicator: indicatorItem
    )
}

private func squadItem(_ squad: Squad) -> some View {
    Text(verbatim: squad.name)
        .font(.largeTitle)
        .fontWeight(.bold)
        .frame(width: 250, height: 80)
        .foregroundStyle(squad.color)
        .background(squad.color.opacity(0.2))
        .roundedCorners(20)
}

private func indicatorItem(_ squad: Squad, _ isSelected: Bool) -> some View {
    Capsule()
        .fill(squad.color.opacity(isSelected ? 1 : 0.3))
        .frame(width: isSelected ? 24 : 8, height: 8)
}
```

<br/>

***

<br/>

## Input Field
> A customizable text field that supports validation, secure input, and optional placeholders.

- Parameters:
  - text: A binding to the text input, which updates the field’s content.
  - isSecure: A binding to a `Bool` value that indicates whether the field is a secure text field. Default is `false`
  - placeholder: An optional `String` that serves as a placeholder for the text field.
  - validator: An optional ``ValidationType`` to be used for input validation.
  - onChangeValidation: A closure that is called with an optional ``ValidationError`` when the text changes.
  - onEndValidation: A closure that is called with an optional ``ValidationError`` when the user ends editing the field.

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

- Parameters:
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
















