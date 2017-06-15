![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Routes

Each service has its own route that's define the API's URL's and theirs body's and method's.

## Example

```swift
import EasyRest
import Alamofire


enum UserRoute: Routable {
    
    case me
    case register(user: User)
    case recoveryPassword(email: String)
    
    //...
}
```

### Explanation

The recommended method is create a enum that define which are the endpoint's that service can access, the API parameters is received in the case and in the rule is passed to the correct place.

## Rules
Every case create a corresponding Rule, that defines all the Rules of endpoint, this Rules is:

```swift
let isAuthenticable: Bool
let path: String
let method: HTTPMethod
let parameters: [ParametersType:  Any]
```

The isAuthenticable variable is if the endpoint requires the user to be authenticated to continue, if is passed true and the user is not authenticated, the library throw a Exception.

Path is the API's path like: ```api/v1/users/me/```

Method is the HTTP method of endpoint, the method's supported is:
```swift
public enum HTTPMethod {
    case options
    case get
    case head
    case post
    case put
    case patch
    case delete
    case trace
    case connect
}
```
The parameters field is the parameters passed's to the endpoint and the correct location, the parameters type's supported is:

```swift
public enum ParametersType {
    case query
    case path
    case body
    case multiPart
}
```

## Complete Route Example:
```swift
import Foundation
import EasyRest


enum UserRoute: Routable {
    
    case me
    case register(user: User)
    case recoveryPassword(email: String)
    case updateUser(user: User)
    
    var rule: Rule {
        switch (self) {
        case .me:
            return Rule(method: .get,
                        path: "api/v1/users/me/",
                        isAuthenticable: true,
                        parameters: [:])
        
        case let .register(user):
            return Rule(method: .post, path: "api/v1/users/",
                        isAuthenticable: true,
                        parameters: [.body: user])
        
        case let .recoveryPassword(email):
            return Rule(method: .post, path: "api/v1/users/lost_password/",
                        isAuthenticable: true,
                        parameters: [.body: ["email": email]])
            
        case let .updateUser(user):
            return Rule(method: .post, path: "api/v1/users/{id}/",
                        isAuthenticable: true,
                        parameters: [.body: user, .path: ["id": user.id]])
            
        }
    }
}
```

