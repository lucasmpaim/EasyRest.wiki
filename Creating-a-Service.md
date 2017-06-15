![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Service

## Example

```swift
import EasyRest

class SystemService : Service<SystemRoute> {
    
    override var base: String {return RestConfig.kServerEndPoint}
    override var interceptors: [Interceptor]? {return [DefaultInterceptor()]}
    
    func getValues(_ onSuccess: @escaping (_ result: Response<SystemValues>?) -> Void, onError: @escaping (RestError?) -> Void, always: @escaping () -> Void) {
        try! call(.getValues, type: SystemValues.self, onSuccess: onSuccess, onError: onError, always: always)
    }
}

```
