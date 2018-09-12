MSAL provides the following public APIs for login and acquiring tokens:

###  Login APIs

`loginRedirect(scopes?: Array<string>, extraQueryParameters?: string)` - Initiate the login process by redirecting the user to the STS authorization endpoint.

`loginPopup(scopes: Array<string>, extraQueryParameters?: string)` -  Initiate the login process by opening a popup window.

* **scopes** (optional) - Permissions you want to request consent for at the time of login.

* **extraQueryParameters** (optional) - Key-value pairs to pass to the authentication server during the interactive authentication flow. Few examples of extraQueryParameter:

    a) One example of the extraQueryParameter is forcing locale. MKT is the parameter name and which takes the LanguageCode-CountryCode format (e.g.: en-US, fr-CA). User can pass the locale as an extraQueryParameter like this.

    `userAgentApplication.loginPopup(applicationConfig.graphScopes, "mkt=fr-CA")`

    b) login_hint : You can use this parameter to pre-fill the username and email address field of the sign-in page for the user, if you know the username ahead of time. Often, apps use this parameter during reauthentication, after already extracting the username from an earlier sign-in by using the preferred_username claim.

`getUser()` - Returns the signed in user (received from a user object created at the time of login) or null.

`logout()` - When the logout method is called, the library clears the application cache in the browser storage and sends a logout request to the Azure AD instance's logout endpoint.
The default behavior is to redirect the user to window.location.href after logout. If a `postLogoutRedirectUri` value is set at the config time, the user will be redirected to that URI.

### Acquire Token APIs

`acquireTokenRedirect(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): void` - Used to obtain an access token using interactive authentication by redirecting the user to the authorization endpoint.

`acquireTokenPopup(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): Promise<string> ` - Used to acquire an access token for a user using interactive authentication via a popup Window.

`acquireTokenSilent(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): Promise<string> ` -  Used to get the token from cache. MSAL will return the cached token if it is not expired Or it will send a request to the STS to obtain an access token using a hidden iframe. To renew an idToken, the clientId should be passed as the only scope in the scopes array.

* **scopes** (optional)- Permissions you want included in the access token. Not all scopes are guaranteed to be included in the access token. Scopes like "openid" and "profile" are sent with every request. To renew idToken, clientId should be passed as the only scope in the scopes array. Refer this [FAQ](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/FAQs#q1-adal-vs-msal) for more details on scopes.

* **authority** (optional)- A URL indicating a directory that MSAL can use to obtain tokens.
    - In Azure AD, it is of the form https://&lt;instance&gt;/&lt;tenant&gt;, where &lt;instance&gt; is the directory host (e.g. https://login.microsoftonline.com) and &lt;tenant&gt; is a identifier within the directory itself (e.g. a domain associated to the tenant, such as contoso.onmicrosoft.com, or the GUID representing the TenantID property of the directory)
    - In Azure B2C, it is of the form https://&lt;instance&gt;/tfp/&lt;tenant&gt;/&lt;policyName&gt;
    - Default value is: "https://login.microsoftonline.com/common"

* **user** (optional) - The user for which the scopes are requested.The default user is the logged in user.

**extraQueryParameters** (optional) - Key-value pairs to pass to the STS during the  authentication flow.

If you are using MSAL to get access tokens without using MSAL to sign in(id_token), you can pass the login_hint and domain_hint as the extraQueryParameters and then call the acquireTokenSilent method. login_hint can be found in the id_token you got during your sign in process. Look for upn or preferred_username there. For domain_hint, if it's an AAD account, you need to pass "organizations" and if it's an MSA account(consumer accounts like live.com , hotmail.com, etc) you need to pass consumers.
