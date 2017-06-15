# Authenticator

## Example

```swift
import Foundation
import EasyRest


class DefaultOAuth2Interceptor : AuthenticatorInterceptor {
    
    required init() {}
    
    var token: HasToken {
        return BandOAuth2Authenticator()
    }
    
    func requestInterceptor<T: NodeInitializable>(_ api: API<T>) {
        if api.path.url!.absoluteString.range(of: DefaultOAuth2Authenticator().getTokenEndPoint()) != nil {
            api.queryParams!["client_id"] = (token as! DefaultOAuth2Authenticator).clientId
            api.queryParams!["client_secret"] = (token as! DefaultOAuth2Authenticator).clientSecret
        }
        
        if let token = token.getToken() {
            api.headers["Authorization"] = token
        }
    }
    
    func responseInterceptor<T: NodeInitializable>(_ api: API<T>, response: DataResponse<Any>) {
        
    }
    
}


class DefaultOAuth2Authenticator : OAuth2, HasToken {
    
    typealias tokenType = Token
    var token: tokenType?
    required init() { }
    
    var interceptor: AuthenticatorInterceptor = DefaultOAuth2Interceptor()
    
    func getRefreshToken() -> String? {
        return MyApplication.instance.getToken()?.refreshToken // Load token from NSUserDefaults
    }
    
    func getExpireDate() -> Date? {
        return nil
    }
    
    func getTokenEndPoint() -> String {
        return RestConfig.kServerEndPoint + "api/v1/oauth/"
    }
    
    var clientId: String {
        return RestConfig.kOAuthClientId
    }
    
    var clientSecret: String {
        return RestConfig.kOAuthClientSecret
    }
    
    func getToken() -> String? {
        guard let token = MyApplication.instance.getToken()?.accessToken else {return nil} // Load token from NSUserDefaults
        return "Bearer \(token)"
    }
    
    func validToken() -> Bool {
        return true //TODO: Verify if token is expired
    }
    
    func saveToken(_ obj: tokenType) {
        MyApplication.instance.saveToken(obj) // Save token to NSUserDefaults
    }
    
}
```
