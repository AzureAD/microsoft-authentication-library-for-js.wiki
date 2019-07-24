# MSAL JS 1.1.1 released

We are excited to announce MSAL JS 1.1.1 release, an incremental update to MSAL JS library making it even more easier to integrate with. We also fixed a regression in this release, introduced in 1.1.0. You should only use MSAL JS 1.1.1. 

- [ID Token Claims](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/MSAL-JS-1.1.0-released/_edit#id-token-claims)
- [Token Cache: Use forceRefresh to skip cache](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/MSAL-JS-1.1.0-released/_edit#token-cache-use-forcerefresh-to-skip-cache)
- [Bug Fixes](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/MSAL-JS-1.1.0-released/_edit#bug-fixes)
- [Regression Fix](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/MSAL-JS-1.1.0-released/_edit#regression-fix)
- [Other Updates](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/MSAL-JS-1.1.0-released/_edit#other-updates)
## ID Token Claims
In this release we have added a more developer friendly parameter called 'idTokenClaims' in place of 'idToken' in the 'Account' class. For backward compatibility until 1.1.0 both the parameters are supported, since both the parameters are same. 

You can access the claims populated inside the IdToken using ‘idTokenClaims’ parameter. ‘idTokenClaims’ is introduced in the ‘AuthResponse’ to map the claims within a request-response cycle. This parameter is also added in the ‘Account’ object. 

**Important** 
* As stated above, the ‘idToken’ parameter in ‘Account’ will be soon deprecated. Therefore, developers are encouraged to read the claims from Account.idTokenClaims
* Current support for ‘idToken’ as an object in the ‘AuthResponse’ will be deprecated in the next major release. It will be replaced by  idToken:string which will be the raw idToken.



```javascript
// Account Class
export class Account {
accountIdentifier: string;
    homeAccountIdentifier: string;
    userName: string;
    name: string;
    // will be deprecated soon
    idToken: StringDict;
    idTokenClaims: StringDict;
    sid: string;
    environment: string;
}
```
## Token Cache: Use `forceRefresh` to skip cache
If you would like to skip a cached token and go to the server, please pass in the boolean forceRefresh into the AuthenticationParameters object used to make a login / token request.

**WARNING:** `forceRefresh` should not be used by default, because of the performance impact on your application. Relying on the cache will give your users a better experience. Skipping cache should only be used in scenarios where you know the current cached data does not have up to date information. Example: Admin tool to add roles to a user that needs to get a new token with updated roles.

```javascript
    // Request type
    export type AuthenticationParameters = {
        scopes?: Array<string>;
        extraScopesToConsent?: Array<string>;
        prompt?: string;
        extraQueryParameters?: StringDict;
        claimsRequest?: string;
        authority?: string;
        state?: string;
        correlationId?: string;
        account?: Account;
        sid?: string;
        loginHint?: string;
        forceRefresh?: boolean;
     };
```

## Bug Fixes
 *  MSAL JS throws a server error for the below usecases with this fix:
       *  When the user chooses not to grant consent; The Popup has an option to “Return to the application without granting consent”. 
       *  The user clicks “Back” when the multi-account selection tile appears in acquireTokenPopup();

 * Updating the comments in Configuration.ts to show the correct parameters [(#780)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/780)

 * MSAL.js sends log messages when removing sid and login_hint from extraQueryParameters [(#781)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/781)

 * Fixed bug where expiresIn was not calculating correctly. [(#799)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/799)

 * Fixed issue where errors did not display for failed redirect login attempts in the React sample. [(#820)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/820)

 * Fixed `npm audit` security warnings [(#828)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/828)

 * Updated references to `cloud.microsoft.com` since domain no longer works properly [(#830)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/830)

* AcquireToken APIs throw empty request errors when given null or empty request objects[(#831)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/831)

 * We moved from tslint to eslint for linting configuration. The tslint project has been deprecated in favor of typescript-eslint.  Learn more [here](https://github.com/typescript-eslint/typescript-eslint#what-about-tslint). [(#849)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/849)


 * Removed dependency on base64-js package due to incompatability with ES modules, removed unused encoding functions [(#826)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/826)

 * Refactoring [(#792)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/792)

## Regression Fix
We had a regression in this release where developers couldn't set a custom `cacheLocation`. The 'cacheLocation` parameter was changed to an enum which wasn't exported. We have fixed this issue in [MSAL JS 1.1.1](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v1.1.1), therefore you should use that only. 

## Other Updates
 * Fixed issues with [Angular](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angular/samples/MSALAngularDemoApp)and [Angular JS](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angularjs/samples/MsalAngularjsDemoApp) samples. [(#813)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/813)




