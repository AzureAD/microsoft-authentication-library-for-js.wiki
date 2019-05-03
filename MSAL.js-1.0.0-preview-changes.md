# Changes in the upcoming release of MSAL.js 1.0.0-preview  

We are excited to share our plans for the [core MSAL JavaScript](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-core) library! Based on feedback we received from all of you on the usability of the library, we are making improvements and changes to the API surface in the upcoming final public preview release. These changes are intended to improve the API in the following ways:

* Make the API more modular, extensible and intuitive
* Improve the consistency of the interface with MSAL SDKs on other platforms

This public preview will be a major version bump and will contain breaking changes in the API. You will be required to update your application’s usage of MSAL.js when you decide to move from version 0.2.4 to version 1.0.0-preview.  

Here is an overview of the upcoming changes that you can expect in version **1.0.0-preview**. Please note the object and parameter names used here are for demonstration purpose and are not final. 

We would like to hear your feedback and comments on these changes through this GitHub issue: [Request for comment: Upcoming API changes in MSAL.js 1.0.0-preview](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues/599).

### Configuration of MSAL.js gets more intuitive

In MSAL.js 1.0.0-preview, we are introducing a **Configuration object** that provides a grouping of configurable options available for creating an instance of MSAL.js. These configurable options come with default values set.  

* The UserAgentApplication constructor can take a configuration object during initialization.

    Example usage:

    ```js
    // Configuration object constructed
    const config:Configuration = {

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
    ```


* Alternatively, UserAgentApplication can also build the configuration object from a JSON config file.   

    Example usage:

    ```js
    //Configuration object constructed from data in a JSON config file
    const config = UserAgentApplication.fromJson(data);

    // create UserAgentApplication instance
    const myMSALObj = new UserAgentApplication(config);
    ```

### Signing in and getting tokens with MSAL.js gets simpler  

The current MSAL.js library accepts multiple request parameters in the login and acquireToken APIs. This has resulted in a long list of parameters many of which are optional, resulting in a confusing experience for setting the right parameters.  

* MSAL.js 1.0.0-preview provides a **Request object** with a clean interface and typed parameters to help you create authentication requests with the required settings. Now you can pass one parameter to the login and acquireToken calls.

* Additionally, the Request object also surfaces optional parameters needed in certain advanced scenarios such as prompt that were nested under extraQueryParameters previously.

The current MSAL.js returns a token or error in callbacks based on the success or failure of a request.  

* To make it easier to handle application flow outcomes in code, we have introduced the **Response object** in MSAL.js 1.0.0-preview. It encapsulates the token being returned in the success callbacks when calling login and acquireToken methods as well as additional useful information such as token expiration, authenticated account, etc.

Example usage:

```js

// login  
var loginRequest: Request = {
    scopes: ["user.read", "user.write"],
    prompt: “select_account”,
}

var accessTokenRequest: Request = {
    scopes: ["user.read", "user.write"]
}

const getToken = myMSALObj.loginPopup(loginRequest).then(function (response) {               
    return myMSALObj.acquireTokenSilent(accessTokenRequest).then(function (response) {
    const token = response.accessToken
    return token;
  }

}).catch(function (error) {  
   //handle error
})
```

### Accounts instead of User

The MSAL SDKs have supported the notion of authenticating multiple user accounts. To align with this model, MSAL.js 1.0.0-preview will be replacing the User object with **Account object**. The object will surface the information about the authenticated user account.   

Example usage:

```js
//after user account is authenticated by calling login methods
const account: Account = myMSALObj.getAccount();
console.log(account.userName);  
```



### Error Handling in MSAL.js gets more flexible  


To make error handling simpler and more flexible, MSAL.js 1.0.0-preview introduces **Error objects** that abstract the different types of errors and provide an interface to get specific details of the errors to handle them appropriately.

Example usage:

```js
//Error handling in promises returned by Popup flow
myMSALObj.loginPopup(loginRequest).then(function(response) {
    var idtoken = response.idToken;
}).catch(function(error) {
    if (error.name === "ClientConfigurationError") {
        // Error with configuration, please check your parameters.

    } else if (error.name === "ClientAuthError") {
        // authentication could not be completed due to protocol error or browser error

    } else if (error.name === "ServerError") {
        // server may be temporarily unavailable, or the request is invalid. Please check error returned and retry.

    } else {
        // Unexpected error
    }
});
```


For simpler error handling in authentication flows with redirect methods (loginRedirect, acquireTokenRedirect), MSAL.js 1.0.0-preview allows you to register the callbacks to be called after the redirect on success or failure.  

Example usage:

```js
//Error handling in callbacks after a Redirect flow

function redirectResponseCallback(response) {
    var idToken = response.idToken;
}


function redirectErrorCallback(error) {
    if (error.name === "ClientConfigurationError") {
        // Error with configuration, please check your parameters.

    } else if (error.name === "ClientAuthError") {
        // authentication could not be completed due to protocol error or browser error

    } else if (error.name === "ServerError") {
        // server may be temporarily unavailable, or the request is invalid. Please check error returned and retry.

    } else {
        // Unexpected error
    }
}

myMSALObj.setRedirectCallbacks(redirectResponseCallback, redirectErrorCallback);

myMSALObj.loginRedirect(authRequest);
```
