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