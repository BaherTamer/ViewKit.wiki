## Bottom Popup
> Displays a bottom popup view that can be presented and dismissed based on a binding state.

``` swift
public func bottomPopup<PopupContent: View>(
    isPresented: Binding<Bool>,
    @ViewBuilder popupContent: () -> PopupContent
) -> some View {
```

**Examples**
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

``` swift
public func datePicker(
    isPresented: Binding<Bool>,
    date: Binding<Date>,
    disableFutureDates: Bool = false,
    showsTodayButton: Bool = true
) -> some View
```

**Examples**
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
> Presents an image picker for selecting an image from the photo library..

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
















