You can enable logging in MSAL.js by passing a logger object when creating a UserAgentApplication instance as follows:

```
var logger = new Msal.Logger(loggerCallback, { level: Msal.LogLevel.Verbose, correlationId: '1234' });

var clientApplication = new Msal.UserAgentApplication(clientID, authority, authCallback, { logger: logger });

function loggerCallback(logLevel, message, piiLoggingEnabled) {
   console.log(message);
}
```

- **logger** is a Callback instance that can be provided by the developer to consume and publish logs in a custom manner.
Implement the `loggerCallback` method depending on how you want to redirect logs.


- **level (Optional)**: Configurable log level. The supported log levels are: Error, Warning, Info, Verbose. Default value is Info.

- **piiLoggingEnabled (Optional)**: PII stands for Personal Identifiable Information. This flag is to enable/disable logging of PII data. PII logs are never written to default outputs like Console, Logcat or NSLog. Default is set to false.

- **correlationId (Optional)**: Set this to a unique identifier used to map the request with the response for debugging purposes. Defaults to RFC4122 version 4 guid (128 bits).

By default, MSAL does not capture or log any PII. The library allows app developers to turn this on by configuring the `piiLoggingEnabled` flag on the log context. By turning on PII, the app takes responsibility for safely handling highly-sensitive data and complying with any regulatory requirements.

```
//PII or OII logging disabled. Default Logger does not capture any PII or OII

var logger = new Msal.Logger(loggerCallback, { level: Msal.LogLevel.Verbose, piiLoggingEnabled: false });

//PII or OII logging enabled

var logger = new Msal.Logger(loggerCallback, { level: Msal.LogLevel.Verbose, piiLoggingEnabled: true });
```
