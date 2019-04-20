# MSAL.js 1.0.0-preview with API changes released

We are excited to announce the preview release of API changes in the [core MSAL JavaScript](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-core) library! Based on feedback we received from all of you on the usability of the library, we made improvements and changes to the API surface. These changes are intended to improve the API in the following ways:

* Make the API more modular, extensible and intuitive
* Improve the consistency of the interface with MSAL SDKs on other platforms

This public preview will be a major version bump and contains breaking changes in the API.

Here is an overview of the changes in version **1.0.0-preview** and the code changes required to update your app from MSAL.js v0.2.4 to MSAL.js v1.0.0-preview.

### Install MSAL.js 1.0.0-preview

You can download and install MSAL.js 1.0.0-preview from NPM as follows:

**NPM:**

`npm install --save msal@1.0.0-preview`

### Configuration of MSAL.js

In MSAL.js 1.0.0-preview, we introduce a **Configuration object** that provides a grouping of configurable options available for creating an instance of MSAL.js.

* The UserAgentApplication constructor takes a configuration object during initialization.
Instead of passing the configuration as separate parameters, you can now pass a single config object.

* For authentication methods with redirect flows (`loginRedirect` and `acquireTokenRedirect`), you will need to  explicitly register success and error callbacks through `handleRedirectCallbacks()` method. This is needed since redirect flows do not return promises as the popup methods do.

#### Example usage:

**Before (<=0.2.4)**

```javascript
const myMSALObj = new UserAgentApplication(
                    applicationConfig.clientID,
                    applicationConfig.authority,
                    acquireTokenRedirectCallBack,
                    {
                      storeAuthStateInCookie: true,
                      cacheLocation: "localStorage",
                      redirectUri: "https://myapp.com"
                    }
                  );

```

**Using new API (>= 1.0.0-preview)**
```javascript
    // Configuration object constructed
    const config = {
        auth: {
            clientId: “abcd-ef12-gh34-ikkl-ashdjhlhsdg”,
            redirectUri: "https://myapp.com",
        },
        cache: {
            cacheLocation: "localStorage",
            storeAuthStateInCookie: true
        }
    }

    // create UserAgentApplication instance
    const myMSALObj = new UserAgentApplication(config);

    // register redirect call backs for Success and Error
    myMSALObj.handleRedirectCallbacks(
        acquireTokenRedirectCallBack, acquireTokenErrorRedirectCallBack
    );
```

#### Configuration Options

Below is the total set of configurable options that are supported currently in the config object.  

```javascript
    type storage = "localStorage" | "sessionStorage";

    // Protocol Support
    export type AuthOptions = {
        clientId: string;
        authority?: string;
        validateAuthority?: boolean;
        redirectUri?: string | (() => string);
        postLogoutRedirectUri?: string | (() => string);
        state?: string;
        navigateToLoginRequestUrl?: boolean;
    };

    // Cache Support
    export type CacheOptions = {
        cacheLocation?: CacheLocation;
        storeAuthStateInCookie?: boolean;
    };

    // Library support
    export type SystemOptions = {
        logger?: Logger;
        loadFrameTimeout?: number;
        tokenRenewalOffsetSeconds?: number;
    };

    // Developer App Environment Support
    export type FrameworkOptions = {
        isAngular?: boolean;
        unprotectedResources?: Array<string>;
        protectedResourceMap?: Map<string, Array<string>>;
    };

    // Configuration Object
    export type Configuration = {
        auth: AuthOptions,
        cache?: CacheOptions,
        system?: SystemOptions,
        framework?: FrameworkOptions
    };
```
### Signing in and getting tokens with MSAL.js

Before, the MSAL.js library was taking multiple request parameters in the login and acquireToken APIs which resulted in long list of parameters, many of which were optional and causing a confusing experience for setting the right parameters.  

* MSAL.js 1.0.0-preview provides a **Request object** with a clean interface and typed parameters to help you create authentication requests with the required settings. Now you can pass one parameter- the request object, to the login and acquireToken calls.
   
* Additionally, the Request object also surfaces optional attributes (that were previously nested under extraQueryParameters) needed in certain advanced scenarios, such as prompt.

```javascript
        export type QPDict = {[key: string]: string};

        // Request type
	export type AuthenticationParameters = {
        scopes?: Array<string>;
        extraScopesToConsent?: Array<string>;
        prompt?: string;
        extraQueryParameters?: QPDict;
        claimsRequest?: null;
        authority?: string;
        correlationId?: string;
        account?: Account;
        sid?: string;
        loginHint?: string;
    };
```


Before MSAL.js returned the token or error in callbacks based on the success or failure of a request.  

* To make it easier to handle application flow outcomes in code, we have introduced a **Response object** in MSAL.js 1.0.0-preview. It encapsulates the tokens returned in the success callbacks of login and acquireToken methods as well as aggregated consented scopes and additional useful attributes of the token such as token expiration, authenticated account, etc.
Below are the **response attributes** available in the response object:

    ```javascript
    	export type AuthResponse = {
    		uniqueId: string;
    		tenantId: string;
    		tokenType: string;
    		idToken: IdToken;
    		accessToken: string;
    		scopes: Array<string>;
    		expiresOn: Date;
    		account: Account;
    		accountState: string;
        };
    ```

#### Example usage:

**Before (<= 0.2.4)**

```javascript
let graphScopes = ["user.read", "mail.send"];

myMSALObj.loginPopup(graphScopes).then(function (idToken) {
    //Login Success
    myMSALObj.acquireTokenSilent(graphScopes).then(function (accessToken) {
        //AcquireTokenSilent Success
        }
    }).catch(function (error) {
    //handle error
});
```

**Using new API (>= 1.0.0-preview)**

```javascript
let loginRequest = {
    scopes: ["user.read", "user.write"],
    prompt: “select_account”,
}

let accessTokenRequest = {
    scopes: ["user.read", "user.write"]
}

myMSALObj.loginPopup(loginRequest).then(function (loginResponse) {               
    myMSALObj.acquireTokenSilent(accessTokenRequest).then(function (accessTokenResponse) {
        const token = accessTokenResponse.accessToken
    }
).catch(function (error) {  
        //handle error
});
```

### Accounts instead of User

The MSAL SDKs have supported the notion of authenticating multiple user accounts. To align with this model, MSAL.js 1.0.0-preview replaces the User object with **Account object**. The object will surface the information about the authenticated user account.

```javascript
// Account Class
export class Account {

    accountIdentifier: string;
    homeAccountIdentifier: string;
    userName: string;
    name: string;
    idToken: Object;
    sid: string;
    environment: string;
}
```

#### Example usage:

**Before (<= 0.2.4)**
```javascript
//after user account is authenticated by calling login methods
const user = myMSALObj.getUser();
console.log(user.displayableId);
console.log(user.userIdentifier);
```

**Using new API (>= 1.0.0-preview)**

```javascript
//after user account is authenticated by calling login methods
const account = myMSALObj.getAccount();
console.log(account.userName);
console.log(account.accountIdentifier);    
```

### Error Handling in MSAL.js

To make error handling simpler and more flexible, MSAL.js 1.0.0-preview introduces **Error objects** that abstract and classify the different types of errors and provide an interface for specific details of the errors such as error messages to handle them appropriately.

**Error object**

```javascript                                
export class AuthError extends Error {
    // This is a short code describing the error
    errorCode: string;
    // This is a descriptive string of the error,
    // and may also contain the mitigation strategy
    errorMessage: string;
    // Name of the error class
    this.name = "AuthError";
}
```                
By extending the error class, you have access to the following properties:
* **AuthError.message:** This is the same as errorMessage.
* **AuthError.stack:** Stack trace for thrown errors. Allows tracing to origin point of error.

**Error Types**

The following error types are available:

* *AuthError:* Base error class for the MSAL.js library, also used for unexpected errors.

* *ClientAuthError:* Error class which denotes an issue with Client Authentication. Most errors that come from the library will be ClientAuthErrors. These may be errors such as calling login when login is in progress, users cancelling login, etc.

* *ClientConfigurationError:* Error class extending ClientAuthError thrown before requests are made when the given user config parameters is malformed or missing.

* *ServerError:* Error class to represent the error strings sent by the authentication server. These may be errors such as invalid request formats or parameters, or any other errors that prevent the server from authenticating or authorizing the user.

* *InteractionRequiredAuthError:* Error class extending ServerError to represent server errors which require an interactive call. This is thrown by `acquireTokenSilent` if the user is required to interact with the server to provide credentials or consent for authentication/authorization. Error codes include "interaction_required", "login_required", "consent_required".


For simpler error handling in authentication flows with redirect methods (loginRedirect, acquireTokenRedirect), MSAL.js 1.0.0-preview allows you to register the success and failure callbacks to be called after the redirect. As shown in configuration, you will need to explicitly register these callbacks through `handleRedirectCallbacks()` method.

The popup methods (loginPopup, acquireTokenPopup) return promises, so you can use the promise pattern (.then and .catch) to handle them.

#### Example usage:

**Before (<= 0.2.4)**

```javascript
// Request for Access Token
myMSALObj.acquireTokenSilent(applicationConfig.graphScopes).then(function (accessToken) {
    // call API
}).catch(function (error) {
    // call acquireTokenPopup in case of acquireTokenSilent failure
    // due to consent or interaction required
    if (error.indexOf("consent_required") !== -1 ||
        error.indexOf("interaction_required") !== -1 ||
        error.indexOf("login_required") !== -1) {
        myMSALObj.acquireTokenPopup(applicationConfig.graphScopes).then(
            function (accessToken) {
                // call API
            }).catch( function (error) {
                console.log(error);
            });
    }
});
```

**Using new API (>= 1.0.0-preview)**

```javascript
// Request for Access Token
myMSALObj.acquireTokenSilent(accessTokenRequest).then(function (accessTokenResponse) {
    // call API
}).catch( function (error) {
    // call acquireTokenPopup in case of acquireTokenSilent failure
    // due to consent or interaction required
    if (error.InteractionRequiredAuthError) {
        myMSALObj.acquireTokenPopup(accessTokenRequest).then(
            function (accessTokenResponse) {
                // call API
            }).catch(function (error) {
                console.log(error);
            });
    }
});
```
