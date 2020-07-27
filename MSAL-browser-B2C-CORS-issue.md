There is a known issue with the Azure AD B2C endpoint and the functionality necessary to use the authorization code flow with the `msal-browser` package (MSAL.js 2.0).

This GitHub issue contains further details: https://github.com/AzureAD/microsoft-authentication-library-for-js/issues/1795

A fix for the issue is currently being prioritized, please bear with us. We anticipate a resolution by the end of August. 

In the meantime, while we work on the fix and any temporary workarounds, please continue to use the [**implicit flow** and **Web** platform type with B2C applications](https://docs.microsoft.com/azure/active-directory-b2c/tutorial-register-applications).