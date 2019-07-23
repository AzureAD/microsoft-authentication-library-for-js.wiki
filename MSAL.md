# MSAL JS 1.1.0 released

We are excited to announce MSAL JS 1.1.0 release, an incremental update making it even more easier to integrate with MSAL JS

- [ID Token](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/_new#id-token)
- [Token Cache: Use forceRefresh to skip cache](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/_new#bug-fixes)
- [Bug Fixes](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/_new#bug-fixes)

## ID Token
We are now providing an option to the developers to access the claims populated in the IdToken with the parameter ‘idTokenClaims’ introduced in the ‘AuthResponse’. This parameter is also added in the ‘Account’ object.

User object with Account object. The object will surface the information about the authenticated user account.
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
## Use `forceRefresh` to skip cache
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
  * MSAL.js now throws a ServerError when the user chooses not to grant consent or clicks back in multi-account selection

 * Updating the comments in Configuration.ts to show the correct parameters (#780)

 * MSAL.js sends log messages when removing sid and login_hint from extraQueryParameters (#781)

 * Fixed bug where expiresIn was not calculating correctly (#799)

 * Fixed issue where errors did not display for failed redirect login attempts in the React sample. (#820)
 * Fixed `npm audit` security warnings (#828)
 * Updated references to `cloud.microsoft.com` since domain no longer works properly (#830)
 * AcquireToken APIs throw empty request errors when given null or empty request objects (#831)

 * Switched from tslint to eslint for linting configuration (#849)
Example? 

 * Removed dependency on base64-js package due to incompatability with ES modules, removed unused encoding functions (#826)
 * Refactoring (#792)
 
* Other Updates
 * Fixed issues with Angular and Angular-JS samples (#813)
Link to the sample


