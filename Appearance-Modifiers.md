## Hide View
> Hide or show a view based on a Boolean flag without removing it from the view hierarchy.

**Parameters**
- `isHidden`: A Boolean value that determines whether the view should be hidden.

``` swift
public func hide(_ isHidden: Bool) -> some View
```

**Example**
``` swift
struct ContentView: View {
    @State private var isViewHidden = false
    var body: some View {
        VStack {
            Text("This is some content")
                .hide(isViewHidden)
               
            Button("Toggle View Visibility") {
               isViewHidden.toggle()
            }
       }
   }
}
```

<br/>

***

<br/>