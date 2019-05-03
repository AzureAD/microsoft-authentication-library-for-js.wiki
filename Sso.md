## Single sign on

Single Sign-On(SSO) enables a user to enter their credentials once to sign in and establish a session which can be reused across multiple applications without requiring to authenticate again. This provides a seamless experience to the user and reduces the repeated prompts for credentials.

Azure AD provides SSO capabilities to applications by setting a session cookie when the user authenticates the first time. The MSAL.js library allows applications to leverage this in a few ways.

### SSO for an app between browser tabs

When your application is open in multiple tabs and you first sign in the user on one tab, the user is also signed in on the other tabs without being prompted. MSAL.js caches the ID token for the user in the browser localStorage and will sign the user into the application on the other open tabs.

By default, MSAL.js uses sessionStorage which does not allow the session to be shared between tabs. In order to get SSO between tabs, make sure to set the cacheLocation in MSAL.js to localStorage as shown below.

```js

var userAgentApplication = new Msal.UserAgentApplication(clientId, authority, tokenReceivedCallBack, { cacheLocation: 'localStorage'});

```

### SSO between apps

Azure AD sets the session cookie for a user when they authenticate. MSAL.js relies on this session cookie to provide SSO for the user between different applications. MSAL.js also caches the id_tokens and access_tokens of the user in the browser storage for each application domain. As a result, the SSO behavior varies for different cases:  

#### Applications on the same domain

When applications are hosted on the same domain, the user can sign into an app once and then get authenticated to the other apps without a prompt. MSAL.js leverages the tokens cached for the user on the domain to provide SSO.

#### Applications on different domain

When applications are hosted on different domains, the tokens cached on domain A cannot be accessed by MSAL.js in domain B.

This means that when users signed in on domain A navigate to an application on domain B, they will be redirected or prompted with the AAD page. Since Azure AD still has the user session cookie, it will only prompt the user to select the account and user will not have to re-enter the credentials. If the same user has multiple user accounts in session with Azure AD, the user will have a chance to pick the relevant account to login with.

#### Automatically select account on Azure AD

In certain cases, the application has access to the user's context and wants to avoid the AAD account selection prompt.  This can be done a few different ways:

**Using Session ID (SID)**

Session ID is an [optional claim](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-optional-claims) that can be configured for the ID tokens. This claim allows the application to identify the user’s Azure AD session independent of the user’s account name or username. You can pass the SID as `extraQueryParameters` in the MSAL.js config. This will allow Azure AD to bypass the account selection.  SID is bound to the session cookie and will not cross browser contexts.

> Note:
SID can be used only with silent authentication requests i.e acquireTokenSilent call in MSAL.js.
You can find the steps to configure optional claims in your application manifest [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-optional-claims#configuring-optional-claims).

**Using Login Hint**

If you do not have SID claim configured or need to bypass the account selection prompt on interactive auth calls, you can do so by providing a `login_hint` and optionally a `domain_hint` as `extraQueryParameters` in the MSAL.js interactive methods (loginPopup, loginRedirect, acquireTokenPopup and acquireTokenRedirect). For example:

```js

userAgentApplication.loginRedirect(scopes, "&login_hint=<preferred_username>&domain_hint=organizations");

```

You can get the values for login_hint and domain_hint by reading the claims returned in the ID token for the user.

* **login_hint** should be set to the `preferred_username` claim in the ID token.

* **domain_hint** is only required to be passed when using the /common endpoint. The domain hint is determined by tenant ID(tid).  If the `tid` claim in the ID token is `9188040d-6c67-4c5b-b112-36a304b66dad` it is consumers. Otherwise, it is organizations.

Read this [document](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-implicit-grant-flow) for more information on the values for login_hint and domain_hint.

> Note:
> SID is mutually exclusive from login_hint and domain_hint. You cannot pass a combination of SID with login_hint and/or domain_hint at the same time. This will result in errors from the Azure AD server.

#### SSO to an app without MSAL.js login

By design, MSAL.js requires that the login method is called to establish a user context before getting tokens for APIs. Since login methods are interactive, the user gets the above account selection experience when navigating between apps.

There are certain cases in which applications have access to the authenticated user's context through another application and want to leverage SSO to acquire tokens without first logging in through MSAL.js.

An example is: A user is signed into a web application which hosts another JS application running as an add-on or plugin.

The SSO experience in this scenario can be achieved as follows:

Set the `sid` if available (or `login_hint` and optionally `domain_hint`) as `extraQueryParameters` in the MSAL.js `acquireTokenSilent` call as follows:

```js

userAgentApplication.acquireTokenSilent(scopes, "&login_hint=<preferred_username>&domain_hint=organizations");

```

#### SSO when updating from ADAL.js to MSAL.js

MSAL.js v0.2.4 brings feature parity with ADAL.js for Azure AD authentication scenarios. To make the migration from ADAL.js to MSAL.js easy and to not force your users to sign-in again, we take advantage of user’s session in ADAL.js cache, and seamlessly log in the user in MSAL.js.  

To take advantage of the single sign-on (SSO) behavior when updating from ADAL.js, you will need to ensure the libraries are using localStorage for caching tokens. Set the `cacheLocation` to `localStorage` in both the MSAL.js and ADAL.js configuration at initialization as follows:


```js

// In ADAL.js
window.config = {
   clientId: 'g075edef-0efa-453b-997b-de1337c29185',
   cacheLocation: ‘localStorage’
};

var authContext = new AuthenticationContext(config);


// In MSAL.js
var userAgentApplication = new Msal.UserAgentApplication(clientId, authority, tokenReceivedCallBack, {cacheLocation: 'localStorage'});
```

Once this is configured, MSAL.js will be able to read the cached state of the authenticated user in ADAL.js and use that to provide SSO in MSAL.js.
