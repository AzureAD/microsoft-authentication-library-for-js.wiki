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
Timeline | Status | Release | Main features
| ------- | ------- | ------- | ---------
Dec 2019 | Complete | MSAL.js 1.2.X| (Production release) Authentication support for nested iframes, conditional access and sovereign clouds(specific to first party customers only). Checkout the latest [MSAL.js 1.2.1](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v1.2.1).
Apr 2020 | In Progress | MSAL.js 1.3.X| ssoSilent API / Integration / Unit testing improvements. Checkout the latest [MSAL.js 1.3.0](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v1.3.0).
May 2020 | Complete | MSAL Angular 1.0.0| Bringing MSAL-Angular up to date with msal-core 1.0.0 and ready to GA. Improvements and feature enhancements for MSAL Angular wrapper based on preview feedback. Please refer to list of [known issues and requests](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues?q=is%3Aopen+is%3Aissue+label%3Aangular). 
July 2020 | Complete |  MSAL.js 2.0.0 | Supporting [Authorization Code Flow with PKCE](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow) for Single Page Applications.
Oct 2020 | Complete | MSAL.js B2C Enhancements |  Enhancements to usage of MSAL.js with Azure AD B2C. Please refer to list of [known issues and requests](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues?q=is%3Aopen+is%3Aissue+label%3AB2C).
TBD | In Progress | MSAL Node.js Preview | Preview version of a server side authentication library for node.js.  Support of Oauth2 auth-code and device-code flow.
TBD | Not Started | MSAL React Preview | Preview version of a client side library for adding authentication to React applications.


## Releases

* See [here](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases)