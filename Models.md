 ![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Models

You can create the model's normally, but you need to be conform Swift 4 `Codable` 


### Serializer and Unserialize complex objects

```swift
import EasyRest

struct User : Codable {
    
    var id: String?
    var email: String?
    var name: String?
    var password: String?

    ...
}
```

### For different keys:


```swift
struct User : Codable {
    
    enum CodingKeys: String, CodingKey {
       case fullName = "full_name"
       ...
    }

    var id: String?
    var email: String?
    var name: String?
    var password: String?
    var fullName :String?

    ...
}

```
