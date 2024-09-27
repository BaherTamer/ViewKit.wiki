## Bottom Popup
> Displays a bottom popup view that can be presented and dismissed based on a binding state.

This function enables you to present a customizable bottom popup that appears over the existing content. The popup can be dismissed by dragging it downwards.

**Parameters**
- `isPresented`: A `Binding` to `Bool` that determines whether the bottom popup is currently presented.
- `popupContent`: A closure that returns a `@ViewBuilder SwiftUI` view representing the content of the popup.

``` swift
public func bottomPopup<PopupContent: View>(
    isPresented: Binding<Bool>,
    @ViewBuilder popupContent: () -> PopupContent
) -> some View {
```

**Example**
``` swift
struct ContentView: View {
    @State private var isPopupPresented = false

    var body: some View {
        Button("Show Popup") {
            isPopupPresented = true
        }
        .bottomPopup(isPresented: $isPopupPresented) {
            GiftCardView()
        }
    }
}
```

<br/>

***

<br/>

## Date Picker
> Presents a date picker in a bottom popup, allowing users to select a date.

This function enables the display of a customizable date picker within a bottom popup. It allows for selection of a date and optionally disables future dates and shows a button to select today’s date.

**Parameters**
- `isPresented`: A binding to a Boolean value that determines whether to present the date picker.
- `date`: A binding for the selected date.
- `disableFutureDates`: A `Bool` indicating whether future dates should be disabled in the picker. Default is `false`.
- `showsTodayButton`: A `Bool` indicating whether to show a button that sets the date to today. Default is `true`.

``` swift
public func datePicker(
    isPresented: Binding<Bool>,
    date: Binding<Date>,
    disableFutureDates: Bool = false,
    showsTodayButton: Bool = true
) -> some View
```

**Example**
``` swift
struct ContentView: View {
    @State private var isDatePickerPresented = false
    @State private var selectedDate = Date()

    var body: some View {
        VStack {
            Button("Show Date Picker") {
                isDatePickerPresented = true
            }

            Text("Selected Date: \(selectedDate)")
                .padding()
        }
        .datePicker(
            isPresented: $isDatePickerPresented,
            date: $selectedDate,
            disableFutureDates: true,
            showsTodayButton: false
        )
    }
}
```

<br/>

***

<br/>

## Picker
> Presents a picker view in a bottom popup, allowing users to select an item from a collection.

This function displays a custom picker within a bottom popup when the specified binding is `true`.

**`Important`**: Ensure that the items in the collection conform to Hashable, as this is required for proper identification and selection. If no item is selected when the picker appears, the first item in the collection will be automatically selected.

**Parameters**
- `isPresented`: A binding to a `Boolean` value that determines whether to present the picker.
- `data`: A  collection containing `Hashable` elements to display in the picker.
- `selection`: A binding to the selected element in the picker.
- `id`: A key path to uniquely identify each element in the collection.
- `title`: A key path to the title (or displayed string) for each element.

``` swift 
public func picker<Collection: RandomAccessCollection, Id: Hashable, Title: Hashable>(
    isPresented: Binding<Bool>,
    data: Collection,
    selection: Binding<Collection.Element?>,
    id: KeyPath<Collection.Element, Id>,
    title: KeyPath<Collection.Element, Title>
) -> some View where Collection.Element: Hashable
```

**Example**
``` swift
struct ContentView: View {
    @State private var isPickerPresented = false
    @State private var selectedItem: MyData?

    let items = [
        MyData(id: 1, name: "Option 1", description: "Description 1"),
        MyData(id: 2, name: "Option 2", description: "Description 2"),
        MyData(id: 3, name: "Option 3", description: "Description 3")
    ]

    var body: some View {
        VStack {
            Button("Show Picker") {
                isPickerPresented = true
            }

            if let selectedItem = selectedItem {
                Text("Selected: \(selectedItem.name)")
            }
        }
        .picker(
            isPresented: $isPickerPresented,
            data: items,
            selection: $selectedItem,
            id: \.id,
            title: \.name
        )
    }
}
```

<br/>

***

<br/>

## Image Picker
> Presents an image picker for selecting an image from the photo library.

This function support choosing only one image. Also, it adapts to the iOS version, using `SwiftUI` native photo picker for iOS 16 and above, while falling back to a standard `PHPickerViewController` for earlier versions.

**Parameters**
- `isPresented`: A binding to a `Bool` value that determines whether to present the image picker.
- `image`: A binding to an optional `UIImage` where the selected image will be stored.

``` swift
public func imagePicker(
    isPresented: Binding<Bool>,
    image: Binding<UIImage?>
) -> some View
```

**Example**
``` swift
struct ContentView: View {
    @State private var isImagePickerPresented = false
    @State private var selectedImage: UIImage?

    var body: some View {
        Button("Select Image") {
            isImagePickerPresented = true
        }
        .imagePicker(
            isPresented: $isImagePickerPresented,
            image: $selectedImage
        )
    }
}
```

<br/>

***

<br/>

## WebSheet
> Presents a sheet containing a web view that displays the specified URL.

This function allows you to present a web view in a sheet, enabling users to view web content directly within your app.

**Parameters**
- `isPresented`: A `Binding` to `Bool` that determines whether the web sheet is currently presented.
- `urlString`: A `String` representing the URL to be loaded in the web view.
- `navigationTitle`: An optional `String` for the navigation bar title. If not provided, the navigation bar title will be hidden.

``` swift
public func webSheet(
    isPresented: Binding<Bool>,
    urlString: String,
    navigationTitle: String? = nil
) -> some View
```

**Example**
``` swift
struct ContentView: View {
    @State private var isWebSheetPresented = false
    private let urlString = "https://www.example.com"

    var body: some View {
        Button("Open Web Page") {
            isWebSheetPresented = true
        }
        .webSheet(
            isPresented: $isWebSheetPresented,
            urlString: urlString,
            navigationTitle: "Example Website"
        )
    }
}
```

<br/>

***

<br/>

## ShareSheet
> Presents a share sheet for sharing items.

**Parameters**
- `isPresented`: A binding to a `Bool` value that determines whether the share sheet is currently presented.
- `items`: This can contain any type of objects conforming to the `UIActivityItemSource` protocol or types supported by the share sheet.

``` swift
public func shareSheet(
    isPresented: Binding<Bool>,
    items: [Any]
) -> some View
```

**Example**
``` swift
struct ContentView: View {
    @State private var isPresented = false
    private let shareText = "This is a sharable text from ViewKit!"

    var body: some View {
        Button("Share") {
            isPresented.toggle()
        }
        .shareSheet(
            isPresented: $isPresented,
            items: [shareText]
        )
    }
}
```

<br/>

***

<br/>










