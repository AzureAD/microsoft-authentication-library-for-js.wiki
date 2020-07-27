There is a known issue with the B2C endpoint and the functionality necessary to use the authorization code flow with the msal-browser package/msal.js 2.0.

Issue with more details: https://github.com/AzureAD/microsoft-authentication-library-for-js/issues/1795

This fix is currently being prioritized, please bear with us and we anticipate a resolution by the end of August. 

In the meantime while we work on this fix and any temporary workarounds, please continue to use the implicit flow with B2C applications 