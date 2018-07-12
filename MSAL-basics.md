### Prerequisites

Before using MSAL JS, register your application in Azure AD v2.0 on the portal https://apps.dev.microsoft.com/ to get your client_id. You will also need to add the Web platform, check the "Implicit Flow" checkbox, and add the redirectURI to your application.


### Installation

Please refer [Installation](MSAL-Installation)

### Initialization of MSAL
You can use MSAL JS as follows in a plain JavaScript/Typescript application.
Initialize MSAL authentication context by instantiating UserAgentApplication. The minimum required config to initialize MSAL is Client_ID.

`var userAgentApplication = new Msal.UserAgentApplication(<Your application's clientID>, <authority url>, <tokenReceivedCallBack>, { logger: logger, cacheLocation: 'localStorage'}); `
	
### Configuration options
You can pass your config option to UserAgentApplication's constructor. The config options are defined below:-

**1)clientID(Mandatory):** The clientID of your application, you should get this from the application registration portal.

**2)authority(Optional):** A URL indicating a directory that MSAL can use to obtain tokens.
In Azure AD, it is of the form https://<instance>/<tenant>, where <instance> is the directory host (e.g. https://login.microsoftonline.com) and <tenant> is a identifier within the directory itself (e.g. a domain associated to the tenant, such as contoso.onmicrosoft.com, or the GUID representing the TenantID property of the directory)
In Azure B2C, it is of the form https://<instance>/tfp/<tenantId>/<policyName>/
Default value is: "https://login.microsoftonline.com/common"

**3) tokenReceivedCallBack** : The function that will get the call back once this API is completed (either successfully or with a failure)

**4) Optional object which has more config options:-**
 
**4.1)validateAuthority(Optional)** :Validate the issuer of tokens. Default is true.

**4.2)cacheLocation(Optional)**: Sets browser storage to either 'localStorage' or sessionStorage'. Defaults is 'sessionStorage'.

**4.3)redirectUri(Optional):** The redirect URI of your app, where authentication responses can be sent and received by your app. It must exactly match one of the redirect URIs you registered in the portal, except that it must be URL encoded. Defaults to window.location.href.

**4.4)postLogoutRedirectUri(Optional):** Redirects the user to postLogoutRedirectUri after logout. Defaults is 'redirectUri'.

**4.5)logger(Optional):** Callback instance that can be provided by the developer to consume and publish logs in a custom manner. Callback method must follow this signature. loggerCallback(logLevel, message, piiEnabled) { }

**level(Optional):** Configurable log level. Default value is Info.

**piiLoggingEnabled(Optional):** PII stands for Personal Identifiable Information. By default, MSAL does not capture or log any PII. By turning on PII, the app takes responsibility for safely handling highly-sensitive data and complying with any regulatory requirements. This Flag is to enable/disable logging of PII data. PII logs are never written to default outputs like Console, Logcat or NSLog. Default is set to false

**4.6)loadFrameTimeout(Optional):** The number of milliseconds of inactivity before a token renewal response from AAD should be considered timed out. Default is 6 seconds.

**4.7)navigateToLoginRequestUrl(Optional):** Ability to turn off default navigation to start page after login. Default is true. This is used only for redirect flows.

**4.8)anonymousEndpoints(Optional):** Array of URI's which are unprotected Resources. Msal will not attach a token to outgoing requests that have these uri. Defaults to 'null'.

**4.9) endPoints(Optional)**: This is a map of protected resources. Mapping of resources to scopes {"https://graph.microsoft.com/v1.0/me", ["user.read", "mail.send"]}. Used internally by the MSAL for automatically attaching tokens in webApi calls. This is required only for CORS calls.

### Calling Login and acquire token APIS
Please refer [Public APIs](Public-APIs)

