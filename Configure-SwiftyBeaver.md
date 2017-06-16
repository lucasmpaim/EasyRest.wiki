 ![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)
# Configure SwiftyBeaver

First you need to add the following to your ```Podfile```

```Ruby
pod 'EasyRest/LoggerBeaver', :git => 'https://github.com/lucasmpaim/EasyRest.git'
```
The next step is tell to EasyRest what Logger class you prefer use, you can set it globally like this:

```swift
EasyRest.sharedInstance.globalLogClass = LoggerBeaver.self
```
Or override a Service variable:

```swift
override var loggerClass: Loggable.Type {return Logger.self}
```

You can configure the SwiftyBeaver for application, the proprieties supported is:

```swift
LoggerBeaver.logInIDE = true
LoggerBeaver.logToFile = false
LoggerBeaver.logToCloud = false
LoggerBeaver.appId = nil
LoggerBeaver.appSecret = nil
LoggerBeaver.encryptationKey = nil
LoggerBeaver.swiftyBeaverFormat = "$C$DHH:mm:ss$d $T $N.$F():$l $L: $M$c"
LoggerBeaver.log = SwiftyBeaver.self // Access to SwiftyBeaver log
```
