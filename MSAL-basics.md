### Scenario overview

Please see the [Single page application scenario](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-overview) to understand the scenarios in which MSAL.js can be used and the basics required for integration of MSAL.js.


### Prerequisite: App registration

Before using MSAL JS, register your application in [Azure portal](https://portal.azure.com/) to get your client_id. As part of the registration, you will also need to add the Web platform, enable the Implicit flow, and add the redirectURI to your application. You can follow the steps to register a SPA on the [app registration steps](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-app-registration).

### Installation

Please refer [Installation](MSAL-Installation).

### Initialization of MSAL

Please follow [initializing client applications using MSAL.js](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-js-initializing-client-applications) to learn how to instantiate and configure the MSAL authentication context in in a JavaScript application.

### Calling Login and acquire token APIS

Please read about the patterns to [login with MSAL.js](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-sign-in) and [acquire tokens to call APIs](https://docs.microsoft.com/en-us/azure/active-directory/develop/scenario-spa-acquire-token).

For all the public APIs available in MSAL.js, please refer the [MSAL.js reference ](https://htmlpreview.github.io/?https://raw.githubusercontent.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-core/docs/classes/_useragentapplication_.useragentapplication.html)
