![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

## Upload Service

```swift
import Foundation
import EasyRest
import UIKit


class UploadService : Service<UploadRoute> {

    override var base: String {return RestConfig.kServerEndPoint}
    override var interceptors: [Interceptor]? {return [DefaultInterceptor()]}

    func photoUpload(_ photo: UIImage,
                     type: UploadType,
                     onProgress: @escaping (_ progress: Float) -> Void,
                     onSuccess: @escaping (_ result: Url?) -> Void,
                     onError: @escaping (RestError?) -> Void,
                     always: @escaping () -> Void) {
        try! self.upload(.photoUpload(photo: photo, type: type),
                type: Url.self,
                onProgress: onProgress,
                onSuccess: { response in onSuccess(response?.body) },
                onError: onError,
                always: always)
    }

}
```