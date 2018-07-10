MSAL provides following public APIs for login and acquiring token:-

**Login API**

1)` loginRedirect(scopes?: Array<string>, extraQueryParameters?: string) ` - Initiate the login process by redirecting the user to the STS authorization endpoint.

**scopes** - Permissions you want to include in the access token.

**extraQueryParameters** - Key-value pairs to pass to the authentication server during the interactive authentication flow.


`2)loginPopup(scopes: Array<string>, extraQueryParameters?: string)` - Initiate the login process by opening a popup window.

**scopes** - Permissions you want to include in the access token.

**extraQueryParameters** - Key-value pairs to pass to the authentication server during the interactive authentication flow.

**Acquire Token APIs**

3)`acquireTokenRedirect(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): void` - Used to obtain an access_token by redirecting the user to the authorization endpoint.

**scopes** (optional)- Permissions you want included in the access token. Not all scopes are  guaranteed to be included in the access token. Scopes like "openid" and "profile" are sent with every request. To renew idToken, clientId should be passed as the only scope in the scopes array.

**authority** (optional)- A URL indicating a directory that MSAL can use to obtain tokens. 
- In Azure AD, it is of the form https://{instance}/&lt;tenant&gt;, where &lt;tenant&gt; is the directory host (e.g. https://login.microsoftonline.com) and &lt;tenant&gt; is a identifier within the directory itself (e.g. a domain associated to the tenant, such as contoso.onmicrosoft.com, or the GUID representing the TenantID property of the directory)
- In Azure B2C, it is of the form https://{instance}/tfp/&lt;tenant&gt;/<policyName>
- Default value is: "https://login.microsoftonline.com/common"

**user** (optional) - The user for which the scopes are requested.The default user is the logged in user.

**extraQueryParameters** (optional) - Key-value pairs to pass to the STS during the  authentication flow.
   

4) `acquireTokenPopup(scopes: Array<string>, authority?: string, user?: User, extraQueryParameters?: string): Promise<string> `

5)acquireTokenSilent()
6)getUser()
