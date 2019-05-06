Welcome to the Microsoft Authentication Library For JavaScript wiki!

The MSAL library for JavaScript enables browser-based client-side Single Page Applications to authenticate users with work or school accounts in Azure Active Directory (AAD), personal Microsoft accounts (MSA) through Azure AD service as well as accounts in social identity providers like Facebook, Google, Micosoft Accounts, etc. through Azure AD B2C service. It also enables your app to get tokens to access Microsoft APIs such as [Microsoft Graph](https://developer.microsoft.com/en-us/graph) and any API registered with Azure AD.

The identity management services that the library interacts with are Microsoft [Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/) and Microsoft [Azure AD B2C](https://docs.microsoft.com/en-us/azure/active-directory-b2c/active-directory-b2c-overview#identity-providers).

## Overview

1. **Pre-requisite**: Before using MSAL JS you will have to [Register your app with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app).

1. Learn about the [scenario](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-overview) where MSAL.js is used and the basic steps to integrate MSAL.js in [MSAL Basics](MSAL-basics).

1. Refer [FAQS](FAQs) for common issues and known bugs.

1. Follow the **Advanced Topics** for building robust enterprise ready applications.

1. Track announcements of new features, releases and upcoming changes in MSAL JS under **News** and the [Roadmap](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases) below.

## Roadmap

Status | Release | Main features
------| ------- | ---------
In Progress | MSAL.js 1.0.0 |  Improvements and fixes to the core MSAL.js library to target GA release.
*(Upcoming)* | *MSAL Angular TBD* | Improvements and feature enhancements for MSAL Angular wrapper based on preview feedback. Please refer to list of [known issues and requests](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues?q=is%3Aopen+is%3Aissue+label%3Aangular).
*(Upcoming)* | MSAL.js version TBD |  Enhancements to usage of MSAL.js with Azure AD B2C. Please refer to list of [known issues and requests](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues?q=is%3Aopen+is%3Aissue+label%3AB2C).


## Releases

Date | Release | Announcement | Main features
------| ------- | ---------| ---------
May 3rd 2019  | MSAL.js 1.0.0  | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v1.0.0) | <li> API changes to support Configuration, Request, Response and Error object models to provide more control and access to parameters during token requests. Read [MSAL.js 1.0.0 with API changes released](MSAL.js-1.0.0-api-release) for details on usage.
January 4th 2019  | MSAL.js 0.2.4  | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v0.2.4) | <li> Support single sign on by removing default prompt parameter. See [prompt behavior](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-prompt-behavior) for details. <br> <li> Support shared cache format to allow migration from ADAL.js to MSAL.js without sign in prompts. Read [more here](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-sso).
September 11th 2018 | MSAL.js 0.2.3 | [Release notes](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases/tag/v0.2.3) | <li> Fix for redirect flow issues on IE and Edge browsers. Read [more here](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Known-issues-on-IE-and-Edge-Browser). <br><li> Support single sign on when not logged in with MSAL.js. Read [SSO with MSAL.js](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-sso).
September 10th 2018 | MSAL Angular 0.1.2 | [Readme](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angular) | Preview version of wrapper library for Angular (4.3 to 5) framework.
August 14th 2018 | MSAL AngularJS 0.1.1 | [Readme](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angularjs) | Preview version of wrapper library for AngularJS framework.
Previous releases | MSAL.js 0.1.0 - 0.2.2 | [Releases](https://github.com/AzureAD/microsoft-authentication-library-for-js/releases) | |
