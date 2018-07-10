Welcome to the microsoft-authentication-library-for-js wiki!

The MSAL library preview for JavaScript enables your app to authorize enterprise users using Microsoft Azure Active Directory (AAD), Microsoft account users (MSA), users using social identity providers like Facebook, Google, LinkedIn etc. and get access to Microsoft Cloud OR Microsoft Graph.

The identity management services that the library interacts with are Microsoft Azure Active Directory, Microsoft Azure B2C and Microsoft Accounts.


**ADAL vs MSAL**

MSAL.js works with the AzureAD V2 endpoint, whereas ADAL.js works with the AzureAD V1 endpoint. The V1 endpoint supports work accounts, but not personal accounts. The V2.0 endpoint is the unification of Microsoft personal accounts and work accounts into a single authentication system. Finally, with msal.js you can also get authentications for Azure AD B2C.


**Key improvements V1 versus V2 endpoint**

**1)Scope instead of resource parameter for interop.**

v1: resource=https://graph.microsoft.com

v2: scope = https://graph.microsoft.com/User.Read

**2) Dynamic instead of static consent for incremental consent.**
when you build your application using azure AD v1 and when you register your applications, you needed to say in that moment what kind of permissions that application is going to request and when the user signed in for the first time, they need to see the full set of permissions that the application was requesting and it had to be all or nothing at that moment .   In azure AD v2 endpoints, you can send the scope that you want at the time you want them, we call it a dynamic consent. So if at the beginning you just want the user to sign in to your application and you don’t need any kind of access you can do so. If later you need the ability to read the calendar of the user, you can do so at that time. We call this particular scenario incremental consent.


# Frequent Asked Questions

[Using-msal.js-with-Internet-Explorer](Using-msal.js-with-Internet-Explorer)

