### Scenario overview

Please see the [Single page application scenario](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-overview) to understand the scenarios in which MSAL.js can be used and the basics required for integration of MSAL.js.


### Prerequisite: App registration

Before using MSAL.js, register your application in [Azure portal](https://portal.azure.com/) to get your `Client Id` (aka `App Id`). You need to have an [Azure AD tenant set up](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-create-new-tenant) already for doing this. After that, you can follow the steps to register a SPA on the [app registration steps](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-app-registration).

### Installation

Please refer to [Installation](MSAL-Installation).

### Initialization of MSAL

Please follow [initializing client applications using MSAL.js](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-initializing-client-applications) to learn how to instantiate and configure the MSAL authentication context in a JavaScript application.

Learn more about [sign-in audience types](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-supported-account-types) and [validation differences between them](https://docs.microsoft.com/en-us/azure/active-directory/develop/supported-accounts-validation).

### Sign-in users, acquire tokens and call Web APIs

Please read about the patterns to [sign-in with MSAL.js](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-sign-in), [acquire tokens to call web APIs](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-acquire-token) and [call web APIs with tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-call-api).

### Follow samples
To see MSAL.js in action, please refer to [Samples](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Samples).
