## Q1. ADAL vs MSAL

MSAL.js integrates with the Azure AD v2.0 endpoint, whereas ADAL.js integrates with the Azure AD v1.0 endpoint. The v1.0 endpoint supports work accounts, but not personal accounts. The v2.0 endpoint is the unification of Microsoft personal accounts and work accounts into a single authentication system. Additionally, with MSAL.js you can also get authentications for Azure AD B2C.

**Key differences in authentication with v1.0 versus v2.0 endpoint**

* **Scope instead of resource parameter in authentication requests**

    Azure AD v2.0 protocol uses scopes instead of resource in the requests. In other words, when your application needs to request tokens with permissions for a resource such as MS Graph, the difference in values passed to the library methods is as follows:

    v1.0: resource=https://graph.microsoft.com

    v2.0: scope = https://graph.microsoft.com/User.Read

* **Dynamic scopes for incremental consent.**

    When building applications using Azure AD v1.0, you needed to register the full set of permissions(static scopes) required by the application for the user to consent to at the time of login.  In Azure AD v2.0, you can use the scope parameter to request the permissions at the time you want them. These are called dynamic scopes. This allows the user to provide incremental consent to scopes. So if at the beginning you just want the user to sign in to your application and you don’t need any kind of access, you can do so. If later you need the ability to read the calendar of the user, you can then request the calendar scope in the acquireToken methods and get the user's consent.
    For example:
    ```js
    var scopes = ["https://graph.microsoft.com/User.Read", "https://graph.microsoft.com/Calendar.Read"];
    acquireTokenPopup(scopes);
    ```

* **Scopes for V1.0 APIs**

    When getting tokens for V1.0 APIs using MSAL.js, you can request all the static scopes registered on the API by appending `.default` to the App ID URI of the API as scope.
    For example:
    ```js
    var scopes = [ resourceURI + "/.default"];
    acquireTokenPopup(scopes);
    ```


Refer [Azure AD v1.0 and v2.0 comparison](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-compare) for more details.

## Q2. MSAL with Internet Explorer
Refer [Using-msal.js-with-Internet-Explorer](Using-msal.js-with-Internet-Explorer)

## Q3. How to renew tokens with MSAL.js

MSAL.js provides the `acquireTokenSilent` method which handles token renewal by making silent token requests without prompting user. The method first looks for a valid cached token in the browser storage. If it does not find one, the library makes the silent request to AAD and if there is an active user session a fresh token is returned. Therefore, in your app you should call `acquireTokenSilent` before making an API call to get the valid token.

Certain events such as an expired user session with AAD or a password change, etc. will require user interaction and cause the silent request to fail. In this case, you will need to call one of the interactive acquire token methods.(acquireTokenPopup or acquireTokenRedirect).

## Q4. What browsers is MSAL.js supported on?

MSAL.js has been tested with the following browsers:

IE 11, Edge, Chrome, Firefox and Safari

Keep these steps in mind when [using MSAL.js with IE](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Using-msal.js-with-Internet-Explorer).
There are certain known issues and mitigations documented for Safari, IE and Edge. Please check out:
* [Known issues on IE and Edge](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Known-issues-on-IE-and-Edge-Browser)
* [Known issue on Safari](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Known-issue-on-Safari)
