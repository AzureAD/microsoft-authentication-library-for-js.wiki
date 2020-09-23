There are two known issues with the Azure AD B2C endpoint and the functionality necessary to use the authorization code flow with the `msal-browser` package (MSAL.js 2.0).

These GitHub issue contain further details:

- [OPEN] [#1999: offline_access required to get a refresh token in B2C scenarios](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues/1999)
- _[RESOLVED] [#1795: B2C Token endpoint CORS](https://github.com/AzureAD/microsoft-authentication-library-for-js/issues/1795)_

Fixes are currently being prioritized, please bear with us. Due to potential issues with deployment and other unforeseen occurrences that can impact resolution of the issues, ETAs will not be provided.

Please **follow the above issues** to keep informed about progress. 

In the meantime, while we work on the fix and any temporary workarounds, please continue to use the [**implicit flow** and **Web** platform type with B2C applications](https://docs.microsoft.com/azure/active-directory-b2c/tutorial-register-applications).