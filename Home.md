The Microsoft Authentication Library of JavaScript (MSAL.JS) is a token based authentication library for Single Page Applications. MSAL.JS enables you to acquire tokens from [Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/) to authenticate users and access Microsoft APIs such as [Microsoft Graph](https://developer.microsoft.com/en-us/graph) or any API registered with Azure AD. MSAL.JS authenticate users with work or school accounts in Azure AD(AAD), Microsoft personal accounts (MSA) and accounts with social identity providers like Facebook, Google, Micosoft Accounts, etc. through [Azure AD B2C](https://docs.microsoft.com/en-us/azure/active-directory-b2c/active-directory-b2c-overview#identity-providers) service. 

* [Getting started with MSAL.js](#getting-started-with-msaljs)
* [Supported OAuth 2.0 Grant Types](#supported-oauth-20-grant-types)
* [Advanced topics](#advanced-topics)
* [Roadmap](#roadmap)
* [Release](#releases)


## Getting started with MSAL.js 
1. [Understand Single Page Application scenarios](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-overview)
1. [Register your app with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)
1. [Initialize your application](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-initializing-client-applications)
1. [Acquire tokens to access Web APIs](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-acquire-token)
1. Review [vanillaJS](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-v2-javascript) and [Angular](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-v2-angular) quickstart guides.


## Supported OAuth 2.0 Grant Types
To sign-in users and acquire access tokens:

- [MSAL.js v1.x](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-core) implements OAuth 2.0 [Implicit Grant Flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-implicit-grant-flow).
- [MSAL.js v2.x](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-browser) implements OAuth 2.0 [Authorization Code Flow with PKCE](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow).


## Roadmap

* [Click here](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/roadmap.md) to view the roadmap.


## Releases

* [Click here](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases) to view release.