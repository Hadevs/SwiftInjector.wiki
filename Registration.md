For now, you can pass only 3 arguments when registering your service.
Lets figure it out:
```swift
func register<T: Containerable.Object>(registrationType: ContainerObject.RegistrationType = .automatic, name: String? = nil, _ registration: @escaping (() -> T))
```

1) `registrationType` - is enum with two cases

```swift
enum RegistrationType {
    case manual
    case automatic
}
```

If you'll select the automatic case, all your properties of class you registering, will be resolved automatically.
So, if you'll select the manual case, you will be able to manually select how to resolve any of your properties. And no one of them will be resolved automatically.

2) `name` - It's just a _String_

This parameter specifies your services. For example, if you registered two classes with same type, framework have to know which one on them should be resolved. And this argument helps to figure it out. So, if you will register two objects with same type, **SwiftInjector** will return the first registered object.

3) `registration` - Closure with return type

In this closure you have to return object you want to register. It will be putted in RAM memmory only after first resolve, not after registration.