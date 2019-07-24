The MSAL.JS library for JavaScript is a token based authentication library for Single Page Applications. MSAL.JS enables you to acquire token from [Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/) to authenticate users and access Microsoft APIs such as [Microsoft Graph](https://developer.microsoft.com/en-us/graph) or any API registered with Azure AD. MSAL.JS authenticate users with work or school accounts in Azure AD(AAD), Microsoft personal accounts (MSA) and accounts with social identity providers like Facebook, Google, Micosoft Accounts, etc. through [Azure AD B2C](https://docs.microsoft.com/en-us/azure/active-directory-b2c/active-directory-b2c-overview#identity-providers).service. 

* [Getting started with MSAL.js ](#getting-started-with-msaljs)
* [Implicit grant](#implicit-flow)
* [Advanced topics](#advanced-topics)
* [Roadmap](#roadmap)
* [Release](#release)
* [Samples](#samples)
* [FAQ](#faq)


## Getting started with MSAL.js 
1. Understand [Single Page Application scenarios](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-overview)
1. Pre-requisite: you need to [Register your app with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)
1. Acquiring Tokens to [access Web APIs](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-acquire-token )


## Implicit Flow
To sign-in users and acquire an access token, MSAL.JS follows [Implicit Grant](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-implicit-grant-flow) Oauth flow.

## Advanced topics
* How to enable [logging](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-logging#logging-in-msaljs)
* How to implement [error handling](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-handling-exceptions#javascript-errors)
* Implement [Single Sign On](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-sso) in your Single Page Application



## Roadmap
Timeline | Status | Release | Main features
------ | ------| ------- | ---------
Jul-Sep 2019 | In Progress| MSAL.js 1.2.0 | Add support for telemetry, conditional access and sovereign clouds. 
Jul-Sep 2019 | In Progress| MSAL.js 1.3.X| Authentication support for nested iframes 
Jul-Sep 2019 | In Progress| MSAL.js 1.3.X| Integration / Unit testing improvements 
Jul 23 2019 | Released| [MSAL.js 1.1.1](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/MSAL-JS-1.1.X)| Introduced ID token claims, `forceRefresh` to skip cache
Oct-Dec 2019 | Planning |  MSAL Angular 1.0.0 | Brining MSAL-Angular up to date with msal core 1.0.0 and ready to GA. Improvements and feature enhancements for MSAL Angular wrapper based on preview feedback. Please refer to list of [known issues and requests](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues?q=is%3Aopen+is%3Aissue+label%3Aangular). 
TBD | Not Started | MSAL.js B2C Enhancements |  Enhancements to usage of MSAL.js with Azure AD B2C. Please refer to list of [known issues and requests](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues?q=is%3Aopen+is%3Aissue+label%3AB2C).
TBD | Not Started | MSAL Node.js Preview | Preview version of a server side authentication library for node.js.  Support of Oauth2 auth-code and device-code flow.
TBD | Not Started | MSAL React Preview | Preview version of a client side library for adding authentication to React applications.

## Releases

*Expect us to detail our major and minor releases moving forward, while leaving out our patch releases.  Patch release notes can be found in our change log.*

Date | Release | Announcement | Main features
------| ------- | ---------| ---------
July 23rd 2019 | MSAL.js 1.1.0 | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v1.1.0) | Add forceRefresh to skip cache, add claims to IdToken type, refactoring, fix bugs including esmodule compat with base64
May 3rd 2019  | MSAL.js 1.0.0  | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v1.0.0) | <li> API changes to support Configuration, Request, Response and Error object models to provide more control and access to parameters during token requests. Read [MSAL.js 1.0.0 with API changes released](MSAL.js-1.0.0-api-release) for details on usage.
January 4th 2019  | MSAL.js 0.2.4  | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v0.2.4) | <li> Support single sign on by removing default prompt parameter. See [prompt behavior](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-prompt-behavior) for details. <br> <li> Support shared cache format to allow migration from ADAL.js to MSAL.js without sign in prompts. Read [more here](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-sso).
September 11th 2018 | MSAL.js 0.2.3 | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v0.2.3) | <li> Fix for redirect flow issues on IE and Edge browsers. Read [more here](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Known-issues-on-IE-and-Edge-Browser). <br><li> Support single sign on when not logged in with MSAL.js. Read [SSO with MSAL.js](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-sso).
September 10th 2018 | MSAL Angular 0.1.2 | [Readme](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angular) | Preview version of wrapper library for Angular (4.3 to 5) framework.
August 14th 2018 | MSAL AngularJS 0.1.1 | [Readme](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angularjs) | Preview version of wrapper library for AngularJS framework.
Previous releases | MSAL.js 0.1.0 - 0.2.2 | [Releases](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases) | |

## Samples

* [MSAL JS quickstart sample (calling MS Graph API)](https://github.com/Azure-Samples/active-directory-javascript-graphapi-v2 )

* [MSAL JS sample calling a web API](https://github.com/Azure-Samples/active-directory-javascript-singlepageapp-dotnet-webapi-v2 )

* [MSAL JS sample for B2C](https://github.com/Azure-Samples/active-directory-b2c-javascript-msal-singlepageapp )

* [MSAL Angular 4.3+ sample](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angular/samples/MSALAngularDemoApp )

* [MSAL AngularJS (1.7) sample](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angularjs/samples/MsalAngularjsDemoApp )

## [FAQ](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/FAQs)
* Learn about [ADAL v/s MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/FAQs#q1-adal-vs-msal)
* How to [renew tokens in MSAL.JS](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/FAQs#q3-how-to-renew-tokens-with-msaljs)?