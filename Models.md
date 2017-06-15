 ![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Models

You can create the model's normally, but you need to inherit from ```BaseModel``` class, for the Json serializer and unserializer the EasyRest use ```Genome``` library.

## Example

```swift
import EasyRest
import Genome

class User : BaseModel {
    
    var id: String?
    var email: String?
    var name: String?
    var password: String?
   
    override func sequence(_ map: Map) throws {
        try id <~> map["id"]
        try email <~> map["email"]
        try name <~> map["name"]
        try password ~> map["password"]
    }
}
```

### Explain
If you use ```<~>``` operator the field is serialized and unserialized, if you use ```<~``` the field is only unserialized and if you use ```~>``` the field is only serialized.


### Serializer and Unserialize complex objects

```swift
import EasyRest
import Genome

class Dog : BaseModel {

    var id: String?
    var name: String?
    var owners: [User]?

    override func sequence(_ map: Map) throws {
        try id <~> map["id"]
        try name <~> map["name"]
        try owners <~> map["dog_owners"]
    }
}

class User : BaseModel {
    
    var id: String?
    var email: String?
    var name: String?
    var password: String?
    
    override func sequence(_ map: Map) throws {
        try id <~> map["id"]
        try email <~> map["email"]
        try name <~> map["name"]
        try password ~> map["password"]
    }
}
```