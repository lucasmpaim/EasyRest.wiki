![](https://github.com/lucasmpaim/EasyRest/blob/master/Images/logo.png)

# Logger

The EasyRest use a simple Logger system, in the Xcode 7 version, uses a XCodeColors Plugin to colorize the log's, but due to Apple's decision to finalize plug-in support for Xcode, we have adopted the use of SwiftBehavier.

> "Apple has decided to rid the Xcode world of plugins and instead has introduced Xcode extensions.
> As of right now, only source code extensions are currently supported. This only allows you to modify the source code of an existing file when running your extension. This does not allow us to modify anything with respect to the Xcode console. "

## AppCode

If you use the AppCode IDE instance of Xcode, you can colorize the log's installing the **Grep Console** and enabling the **ANSI colors** in the console.

You have to say that you are using for the EasyRest, we recommend that you put the follow code in your ```didFinishLaunchingWithOptions``` method.

```swift
Logger.isAppCode = true
```

## Configuring the Log's

The EasyRest gives you the max of control of the log's system.

### Log Level

You can modify the log level that best fits your need, the log level is unique for the service.
The levels supported is:

```swift
enum LogLevel {
    case none
    case info
    case warning
    case error
    case verbose //default
}
```
The ```.verbose``` mode show all the log's, and the ```.none``` mode disable all the log's.

For configure the Log level for your service, you need to override the ```loggerLevel``` propriety, like this:

```swift
override var loggerLevel: Logger.LogLevel { return .none }
```

### Configure SwiftyBeaver

You can configure the SwiftyBeaver for application, the proprieties supported is:

```swift
Logger.logInIDE = true
Logger.logToFile = false
Logger.logToCloud = false
Logger.appId = nil
Logger.appSecret = nil
Logger.encryptationKey = nil
Logger.swiftyBeaverFormat = "$C$DHH:mm:ss$d $T $N.$F():$l $L: $M$c"
Logger.log = SwiftyBeaver.self // Access to SwiftyBeaver log
```

#### Observation
If you enable the AppCode the SwiftyBeaver is not used.