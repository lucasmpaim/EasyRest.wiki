![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Interceptor

Inspired by ```Retrofit``` of Android, the request interceptors is very useful, either to treat data, or to create new types of logs.

Therefore, there are no reasons why this architecture does not exist on iOS, because this the EasyRest have a Interceptor.

## Example

```swift
import Foundation
import Genome
import Alamofire

open class CurlInterceptor: Interceptor {
    
    required public init() {}
    
    open func requestInterceptor<T: NodeInitializable>(_ api: API<T>) {}
    
    open func responseInterceptor<T: NodeInitializable>(_ api: API<T>, response: DataResponse<Any>) {
        switch response.result {
        case .success:
            if let curl = api.curl {
                api.logger?.info(curl)
            }
        case .failure:
            if let curl = api.curl {
                api.logger?.error(curl)
            }
        }
    }
    
}
```

## How to add a Interceptor to Service

You need to override the ```interceptors``` field of a service.

```swift
override var interceptors: [Interceptor]? {return [CurlInterceptor()]}
```

By default all requests have a ```LoggerInterceptor``` and ```CurlInterceptor```, is not possible to remove them, the variable only add a more interceptors.

