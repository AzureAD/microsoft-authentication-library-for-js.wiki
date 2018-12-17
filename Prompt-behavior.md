## Prompt behavior in interactive calls

Until recently, MSAL.js had been setting a prompt parameter to *select_account* in the interactive requests (loginRedirect, loginPopup, acquireTokenRedirect and acquireTokenPopup) to Azure AD service. This enforced the authentication flow in Azure AD to display an account selection screen to users and allowed them to select an account if there were multiple sessions with Azure AD.
However, this caused a prompt even in cases where there was only a single user session.


### Update to interactive call behavior in MSAL.js v0.2.4

Starting with MSAL.js v0.2.4, the library no longer sends a prompt parameter during the interactive requests and thereby does not enforce a prompt behavior. As a result, users will not see an account selection experience if there is only a single authenticated session with Azure AD. Only if there are multiple accounts in session, the Azure AD interface will by default prompt users to select an account before proceeding to sign them in.

Based on your application scenario, you can control the prompt behavior for the interactive calls by passing the prompt parameter as an `extraQueryParameter` in the methods. For example, if you want to invoke the account selection experience:

```js

userAgentApplication.acquireTokenRedirect(scopes, null, null, "&prompt=select_account");
```

The following prompt values can be passed when authenticating with Azure AD:

**login:** This will force the user to enter credentials on the auth request

**select_account:** This will provide the user with an account selection experience listing all the accounts in session

**consent:** This will invoke the OAuth consent dialogue which allows users to grant permissions to the app.

**none:** This will ensure that the user does not see any interactive prompt. It is recommended NOT to pass this value for interactive methods in MSAL.js as it can have unexpected behaviors. Instead, please use the `acquireTokenSilent` method to achieve silent calls.
