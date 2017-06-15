![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Authenticated Service

## Example

```swift
class DefaultOAuth2Service: OAuth2Service<DefaultOAuth2Authenticator> {
    
    override var base: String {return RestConfig.kServerEndPoint + "api/v1/oauth"}
    override var interceptors: [Interceptor]? {return [DefaultInterceptor()]}
    
    func loginWithPassword(_ email: String, password: String, onSuccess: @escaping () -> Void, onError: @escaping  (RestError?) -> Void, always: @escaping () -> Void) {
        
        try! call(.loginWithPassword(username: email, password: password), type: Token.self, onSuccess: { response in
            self.getAuthenticator().saveToken(response!.body!)
            onSuccess()
        }, onError: onError, always: always)
    }
    
    func refreshToken(_ token: String, onSuccess: @escaping () -> Void, onError: @escaping (RestError?) -> Void, always: @escaping () -> Void) {
        try! call(.refreshToken(token: token), type: Token.self, onSuccess: { response in
            self.getAuthenticator().saveToken(response!.body!)
            onSuccess()
        }, onError: onError, always: always)
    }
    
    func loginWithFacebook(_ token: String, onSuccess: @escaping () -> Void, onError: @escaping (RestError?) -> Void, always: @escaping () -> Void) {
        try! call(.convertToken(token: token, backend: "facebook"), type: Token.self, onSuccess: { response in
            self.getAuthenticator().saveToken(response!.body!)
            onSuccess()
        }, onError: onError, always: always)
    }
    
}

class UserService : AuthenticableService<DefaultOAuth2Authenticator, UserRoute> {
    
    override var base: String {return RestConfig.kServerEndPoint}
    override var interceptors: [Interceptor]? {return [DefaultInterceptor()]}
    
    func me(_ onSuccess: @escaping (_ result: Response<User>?) -> Void, onError: @escaping (RestError?) -> Void, always: @escaping () -> Void) {
        try! call(.me, type: User.self, onSuccess: { response in
            Band.rememberMe(response!.body!)
            onSuccess(response)
        }, onError: onError, always: always)
    }
    
    func register(_ user: User, onSuccess: @escaping (_ result: Response<User>?) -> Void, onError: @escaping (RestError?) -> Void, always: @escaping () -> Void) {
        try! call(.register(user: user), type: User.self, onSuccess: onSuccess, onError: onError, always: always)
    }
    
    
    func recoveryPassword(_ email: String, onSuccess: @escaping (_ result: Response<StringStatus>?) -> Void, onError: @escaping (RestError?) -> Void, always: @escaping () -> Void) {
        try! call(.recoveryPassword(email: email), type: StringStatus.self, onSuccess: onSuccess, onError: onError, always: always)
    }
}

```
