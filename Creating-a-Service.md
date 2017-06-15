![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Service

The service is the core of EasyRest, but is very simple to use.

The ```Service<T> where T: Routable ``` class, receives a route that can be passed to ```call``` function, you need to override the ```base``` field with the URI of server it will be append with the path defined in the Rule.

## Example

```swift
import EasyRest

class SystemService : Service<SystemRoute> {
    
    override var base: String {return RestConfig.kServerEndPoint}
    
    func getValues(_ onSuccess: @escaping (_ result: Response<SystemValues>?) -> Void, onError: @escaping (RestError?) -> Void, always: @escaping () -> Void) {
        try! call(.getValues, type: SystemValues.self, onSuccess: onSuccess, onError: onError, always: always)
    }
}

```
