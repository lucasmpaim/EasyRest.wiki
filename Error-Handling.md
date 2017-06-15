![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Error handling

## Example

```swift

output.showLoading()
worker.doLogin(request.email, password: request.password, onSuccess: {
    self.output.onSucess()
}, onError: { error in
    let errorDetail = error!.decodeError()
    self.output.showErrorMessage(errorDetail.title, message: errorDetail.message)
}, always: {
    self.output.hideLoading()
})

extension RestError {
    
    func decodeError() -> (title: String, message: String) {
        
        switch cause {
        case .noNetwork:
            return ("MyApplication", "Verify your internet connection")
        case .badRequest, .unauthorized:
            return serverError()
        default:
            break
        }
        
        return ("MyApplication", "Ops...An error has occurred")
    }
    
    func serverError() -> (title: String, message: String) {
        
        do {
            if let node = try rawResponseData?.makeNode() {
                let instance = try ServerError(node: node)
                return ("MyApplication", instance.error ?? "Ops...An error has occurred")
            }
            return ("MyApplication", "")
        } catch let error {
            print(error)
        }
        
        return ("MyApplication", "Ops...An error has occurred")
    }
}
```