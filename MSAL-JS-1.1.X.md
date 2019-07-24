# MSAL JS 1.1.1 released

We are excited to announce MSAL JS 1.1.1 release, an incremental update to MSAL JS library with two minor features: forceRefresh and idTokenClaims.

**Note:** We also fixed a regression in this release, introduced in 1.1.0. You should only use MSAL JS 1.1.1.

- [ID Token Claims](#id-token-claims)
- [Token Cache: Use forceRefresh to skip cache](#token-cache-use-forcerefresh-to-skip-cache)
- [Bug Fixes](#bug-fixes)
- [Regression Fix](#regression-fix)
- [Other Updates](#other-updates)
## ID Token Claims
In this release we added 'idTokenClaims' as a part of the 'Response' sent to the developer after the token acquisition, this would facilitate the developers to access the claims in a given idToken without opening up the token. The 'Account' class parameter 'idToken' is replaced by 'idTokenClaims' for nomenclature clarity. Existing parameter 'idToken' is still retained for backward compatibility until the next major release. 

‘idTokenClaims’ is introduced in the ‘AuthResponse’ to map the claims within a request-response cycle. 

**Important** 
* As stated above, the ‘idToken’ parameter in ‘Account’ will be soon deprecated. Therefore, developers are encouraged to read the claims from Account.idTokenClaims
* Current support for ‘idToken’ as an object in the ‘AuthResponse’ will be deprecated in the next major release. It will be replaced by idToken: string which will be the raw idToken.


```javascript
// AuthResponse type
export type AuthResponse = {
    uniqueId: string;
    tenantId: string;
    tokenType: string;
    idToken: IdToken;
    idTokenClaims: StringDict;
    accessToken: string;
    scopes: Array<string>;
    expiresOn: Date;
    account: Account;
    accountState: string;
};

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

**WARNING:** `forceRefresh` should not be used by default, because of the performance impact on your application. Relying on the cache will give your users a better experience. Skipping cache should only be used in scenarios where you know the currently cached data does not have up to date information.
Example: Admin tool to add roles to a user that needs to get a new token with updated roles.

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
 *  MSAL JS throws a server error for the below use cases with this fix: [(#811)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/811)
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
We had a regression in MSAL.js 1.1.0 where developers couldn't set a custom `cacheLocation`. The 'cacheLocation` parameter was changed to an enum which wasn't exported. We have fixed this issue in [MSAL JS 1.1.1](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v1.1.1), therefore you should use that only. 

## Other Updates
 * Fixed issues with [Angular](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angular/samples/MSALAngularDemoApp) and [Angular JS](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angularjs/samples/MsalAngularjsDemoApp) samples. [(#813)](https://github.com/AzureAD/microsoft-authentication-library-for-js/pull/813)




