MSAL provides following public APIs for login and acquiring token:-

###  Login API

1)`loginRedirect(scopes?: Array<string>, extraQueryParameters?: string) ` - Initiate the login process by redirecting the user to the STS authorization endpoint.

2)`loginPopup(scopes: Array<string>, extraQueryParameters?: string)` - Initiate the login process by opening a popup window.

**scopes** (optional) - Permissions you want to include in the access token.

**extraQueryParameters** (optional) - Key-value pairs to pass to the authentication server during the interactive authentication flow. Few examples of extraQueryParameter:-
a)One of the example of extraQueryParameter is forcing locale. MKT is the parameter name and which takes the LanguageCode-CountryCode format (e.g.: en-US, fr-CA). User can pass the locale as an extraQueryParameter like this.

`userAgentApplication.loginPopup(applicationConfig.graphScopes, "mkt=fr-CA")`

b)login_hint : You can use this parameter to pre-fill the username and email address field of the sign-in page for the user, if you know the username ahead of time. Often, apps use this parameter during reauthentication, after already extracting the username from an earlier sign-in by using the preferred_username claim.

3)`getUser(): User` - Returns the signed in user (received from a user object created at the time of login) or null.

4)`logout()` - When the logout method is called, the library clears the application cache in the browser storage and sends a logout request to the Azure AD instance's logout endpoint.

The default behavior is to redirect the user to window.location.href after logout. If a postLogoutRedirectUri value is set at the config time, the user will be redirected to that URI.

### Acquire Token APIs

4)`acquireTokenRedirect(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): void` - Used to obtain an access_token by redirecting the user to the authorization endpoint.
   
5)`acquireTokenPopup(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): Promise<string> ` - Used to acquire an access token for a new user using interactive authentication via a popup Window.

6)`acquireTokenSilent(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): Promise<string> ` -  Used to get the token from cache. MSAL will return the cached token if it is not expired Or it will send a request to the STS to obtain an access_token using a hidden iframe. To renew idToken, clientId should be passed as the only scope in the scopes array.

**scopes** (optional)- Permissions you want included in the access token. Not all scopes are  guaranteed to be included in the access token. Scopes like "openid" and "profile" are sent with every request. To renew idToken, clientId should be passed as the only scope in the scopes array.

**authority** (optional)- A URL indicating a directory that MSAL can use to obtain tokens. 
- In Azure AD, it is of the form https://{instance}/&lt;tenant&gt;, where &lt;tenant&gt; is the directory host (e.g. https://login.microsoftonline.com) and &lt;tenant&gt; is a identifier within the directory itself (e.g. a domain associated to the tenant, such as contoso.onmicrosoft.com, or the GUID representing the TenantID property of the directory)
- In Azure B2C, it is of the form https://{instance}/tfp/&lt;tenant&gt;/<policyName>
- Default value is: "https://login.microsoftonline.com/common"

**user** (optional) - The user for which the scopes are requested.The default user is the logged in user.

**extraQueryParameters** (optional) - Key-value pairs to pass to the STS during the  authentication flow.

If you are using MSAL to get access_tokens without using MSAL to signIn(id_token), you can pass the login_hint and domain_hint as the extraQueryParameters. login_hint can be found in the id_token you got during your sign in process. Look for upn or preferred_username there. For domain_hint, if it's a AAD account, you need to pass organizations and if it's a MSA account(consumer's account like live.com , hotmail.com etc) you will pass consumers.
 
  
