 ![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Models

You can create the model's normally, but you need to be conform Swift 4 `Codable` 


### Serializer and Unserialize complex objects

```swift
import EasyRest
import Genome

class User : Codable {
    
    var id: String?
    var email: String?
    var name: String?
    var password: String?

    ...
}
```