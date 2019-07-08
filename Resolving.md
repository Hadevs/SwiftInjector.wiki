```swift
func resolve<T: Containerable.Object>(name: String? = nil) -> T?
```

Using:
```swift
let object: ProductViewController? = container.resolve()
let object2: TestClass? = container.resolve()
let object3: ProductViewController? = container.resolve(name: "specific name")
```
