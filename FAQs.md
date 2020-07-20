# Table of Contents

***
### Compatibility

1. [What browsers are supported by MSAL.js?](#what-browsers-are-supported-by-msaljs)
1. [I am moving from ADAL.js to MSAL.js. What should I know?](#i-am-moving-from-adaljs-to-msaljs-what-should-i-know)
1. [I am moving from MSAL.js 1.x to MSAL.js to 2.x. What should I know?](#i-am-moving-from-msaljs-1x-to-msaljs-to-2x-what-should-i-know)
1. [I am moving from MSAL-Angular 0.x to MSAL-Angular 1.x. What should I know?](#i-am-moving-from-msal-angular-0x-to-msal-angular-1x-what-should-i-know)

### Authentication

1. [I don't understand the redirect flow. How does the `handleRedirectCallback` function works?](#i-dont-understand-the-redirect-flow-how-does-the-handleredirectcallback-function-works)
1. [How can I support authentication with personal Microsoft accounts only?](#how-can-i-support-authentication-with-personal-microsoft-accounts-only)

### Single Sign-On

1. [How to get single sign-on in my application with MSAL.js?](#how-to-get-single-sign-on-in-my-application-with-msaljs)
1. [How can my application recognize a user after sign-in? How do I correlate users between applications?](#how-can-my-application-recognize-a-user-after-sign-in-how-do-i-correlate-users-between-applications)

### Configuration
1. [How do I pass custom state parameter value in MSAL.js authentication request? For example: When you want to pass the page the user is on or custom info to your `redirect_uri`](#how-do-i-pass-custom-state-parameter-value-in-msaljs-authentication-request-for-example-when-you-want-to-pass-the-page-the-user-is-on-or-custom-info-to-your-redirect_uri)
1. [What is the difference between `sessionStorage` and `localStorage`?](#what-is-the-difference-between-sessionstorage-and-localstorage)
1. [What are the possible configuration options?](#what-are-the-possible-configuration-options)
1. [Where is the `authority` string on Azure AD Portal?](#where-is-the-authority-domain-string-on-azure-ad-portal)

### Tokens

1. [How do I acquire an access token? How do I use it?](#how-do-i-acquire-an-access-token-how-do-i-use-it)
1. [How do I renew tokens with MSAL.js?](#how-do-i-renew-tokens-with-msaljs)
1. [How can I acquire tokens faster?](#how-can-i-acquire-tokens-faster)
1. [How to avoid page reloads when acquiring and renewing tokens silently?](#how-to-avoid-page-reloads-when-acquiring-and-renewing-tokens-silently)
1. [How do I prevent MSAL from going into infinite loop when renewing token and creates nested iframes?](#how-do-i-prevent-msal-from-going-into-infinite-loop-when-renewing-token-and-creates-nested-iframes)
1. [In the samples, I see scopes passed in `loginRequest` and `tokenRequest` objects. What is the difference between passing scopes during login vs. passing scopes during token acquisition?](#in-the-samples-i-see-scopes-passed-in-loginrequest-and-tokenrequest-objects-what-is-the-difference-between-passing-scopes-during-login-vs-passing-scopes-during-token-acquisition)
1. [I'm seeing scopes `openid`, `profile`, `email`, `offline_access` in my tokens, even though I haven't requested them. What are they?](#im-seeing-scopes-openid-profile-email-offline_access-and-userread-in-my-tokens-even-though-i-havent-requested-them-what-are-they)
1. [How long do tokens last? How long are they valid for?](#how-long-do-tokens-last-how-long-are-they-valid-for)

### Scopes & Resources

1. [My application has multiple resources it needs to access to. How should I handle scopes for access tokens?](#my-application-has-multiple-resources-it-needs-to-access-to-how-should-i-handle-scopes-for-access-tokens)

### Tenancy & Audience

1. [What do I need to make my app multi-tenant?](#what-do-i-need-to-make-my-app-multi-tenant)
1. [How do I provide admin consent for an app that has no user-interaction capability, like a web API?](#how-do-i-provide-admin-consent-for-an-app-that-has-no-user-interaction-capability-like-a-web-api)
1. [What are the differences between supported audiences and account types?](#what-are-the-differences-between-supported-audiences-and-account-types)

### B2C 

1. [My B2C application has more than one user-flow/policy. How do I work with multiple policies in MSAL.js?](#my-b2c-application-has-more-than-one-user-flowpolicy-how-do-i-work-with-multiple-policies-in-msaljs)
1. [How can I implement password reset user flow in my B2C application with MSAL.js?](#how-can-i-implement-password-reset-user-flow-in-my-b2c-application-with-msaljs)

### Errors

1. [I get this error "Refused to display ... in a frame because it set 'X-Frame-Options' to 'DENY'"](#i-get-this-error-refused-to-display--in-a-frame-because-it-set-x-frame-options-to-deny)
1. [I get this error "AADSTS50058: A silent sign-in request was sent but no user is signed in"](#i-get-this-error-aadsts50058-a-silent-sign-in-request-was-sent-but-no-user-is-signed-in)
1. [I get this error "Access to fetch at [url] has been blocked by CORS policy"](#i-get-this-error-access-to-fetch-at-url-has-been-blocked-by-cors-policy)
1. [I'm using one of your samples on Internet Explorer and I get the error "SignIn() is not defined"](#im-using-one-of-your-samples-on-internet-explorer-and-i-get-the-error-signin-is-not-defined)

***

## What browsers are supported by MSAL.js?

MSAL.js has been tested with the following browsers:

IE 11, Edge, Chrome, Firefox and Safari

Keep these steps in mind when [using MSAL.js with IE](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Using-msal.js-with-Internet-Explorer).

There are certain known issues and mitigations documented for Safari, IE and Edge. Please check out:
* [Known issues on IE and Edge](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Known-issues-on-IE-and-Edge-Browser)
* [Known issue on Safari](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/Known-issue-on-Safari)


## I am moving from ADAL.js to MSAL.js. What should I know?

MSAL.js integrates with the Azure AD v2.0 endpoint, whereas ADAL.js integrates with the Azure AD v1.0 endpoint. The v1.0 endpoint supports work and school accounts, but not personal Microsoft accounts. The v2.0 endpoint combines work, school and personal Microsoft accounts into a single authentication system. Additionally, with MSAL.js you can also achieve authentication for Azure AD B2C.

**Key differences in authentication with v1.0 versus v2.0 endpoint**

* **Scope instead of resource parameter in authentication requests**

    Azure AD v2.0 protocol uses scopes instead of resource in the requests. In other words, when your application needs to request tokens with permissions for a resource such as MS Graph, the difference in values passed to the library methods is as follows:

    v1.0: resource = `https://graph.microsoft.com`

    v2.0: scope = `https://graph.microsoft.com/User.Read`

You can request scopes for any resource API using URI of the API in this format: appidURI/scope
For example: https://mytenant.onmicrosoft.com/myapi/api.read

> Note: For the MS Graph API, a scope value `User.Read` maps to https://graph.microsoft.com/User.Read and can be used interchangeably.

* **Dynamic scopes for incremental consent.**

    When building applications using Azure AD v1.0, you needed to register the full set of permissions (static scopes) required by the application for the user to consent to at the time of login.  In Azure AD v2.0, you can use the scope parameter to request the permissions at the time you want them. These are called **dynamic scopes**. This allows the user to provide incremental consent to scopes. So if at the beginning you just want the user to sign in to your application and you don’t need any kind of access, you can do so. If later you need the ability to read the calendar of the user, you can then request the calendar scope in the `acquireToken*` methods and get the user's consent.

    For example:

    ```JavaScript
    const tokenRequest = {
          scopes: ["User.Read", "Calendar.Read"],
    }

    myMsalObj.acquireTokenPopup(tokenRequest );
    ```

* **Scopes for V1.0 APIs**

    When getting tokens for V1.0 APIs using MSAL.js, you can request all the static scopes registered on the API by appending `.default` to the App ID URI of the API as scope.

    For example:

    ```javaScript

    const tokenRequest = {
          scopes: [ appidURI + "/.default"],
    }

    acquireTokenPopup(tokenRequest);
    ```

* **Token versions**

    You can acquire both v1.0 and v2.0 tokens and use V1.0 tokens against the V1.0 APIs with MSAL.js.

Refer to [Azure AD v1.0 and v2.0 comparison](https://docs.microsoft.com/azure/active-directory/develop/active-directory-v2-compare) for more details.

## How do I renew tokens with MSAL.js?

MSAL.js provides the `acquireTokenSilent` method which handles token renewal by making silent token requests without prompting the user. The method first looks for a valid cached token in the browser storage. If it does not find one, the library makes the silent request to Azure AD and if there is an active user session (determined by a cookie set in browser on the Azure AD domain), a fresh token is returned. The library does not automatically invoke the `acquireTokenSilent` method. It is recommended that you call `acquireTokenSilent` in your app before making an API call to get the valid token.

In certain cases, the `acquireTokenSilent` method's attempt to get the token silently fails. Some examples of this are when there is an expired user session with Azure AD or a password change by the user, etc. which requires user interaction. When the `acquireTokenSilent` fails, you need to call one of the interactive acquire token methods.(`acquireTokenPopup` or `acquireTokenRedirect`).

The tokens returned by Azure AD have a default lifetime of 1 hour. However, as long as the user is active on your application and a valid Azure AD session exists in the browser, the `acquireTokenSilent` method can be used to renew tokens. The Azure AD session is valid for 24 hours and can be extended by the user by choosing "Keep me signed in" option on the sign-in screen. For more details, read the [token and session lifetimes](https://docs.microsoft.com/azure/active-directory/develop/active-directory-configurable-token-lifetimes) document.

## How to get single sign-on in my application with MSAL.js?

Please read the documentation on [Single Sign-On](https://docs.microsoft.com/azure/active-directory/develop/msal-js-sso) to learn about different scenarios in which MSAL.js enables single sign-on.

## How to avoid page reloads when acquiring and renewing tokens silently?

MSAL.js uses hidden iframes to acquire and renew tokens silently in the background. Azure AD returns the token back to the registered `redirect_uri` specified in the token request. Since the response is a 302, it results in the HTML corresponding to the `redirect_uri` getting loaded in the iframe. Usually (by default) the app's `redirect_uri` is the root page and this causes it to reload.

In other cases, if navigating to the app's root page requires authentication, it might lead to **nested iframes** or **XFRAME DENY error**.

Since, MSAL.js cannot dismiss the 302 issued by Azure AD and is required to process the returned token, it cannot prevent the `redirect_uri` from getting loaded in the iframe.

To avoid the entire app reloading again or other errors caused due to this, please follow these workarounds:

* **Specify a different html for the iframe:**

    Set `redirect_uri` property on config to a simple page, that does not require authentication. You have to make sure that it matches with the `redirect_uri` registered in Azure portal. This will not affect user's login experience as MSAL saves the start page when user begins the login process and redirects back to the exact location after login is completed.

* **Conditional initialization in your main app file:**

    If your app is structured such that there is one central JavaScript file that defines the app's initialization, routing and other stuff, you can conditionally load your app modules based on whether the app is loading in an iframe or not. For example:

    *In AngularJS: app.js*
    ```js

    // Check that the window is an iframe and not popup
    if (window !== window.parent && !window.opener) {
    angular.module('todoApp', ['ui.router', 'MsalAngular'])
        .config(['$httpProvider', 'msalAuthenticationServiceProvider','$locationProvider', function ($httpProvider, msalProvider,$locationProvider) {
            msalProvider.init(
                // msal configuration
            );

            $locationProvider.html5Mode(false).hashPrefix('');
        }]);
    }
    else {
        angular.module('todoApp', ['ui.router', 'MsalAngular'])
            .config(['$stateProvider', '$httpProvider', 'msalAuthenticationServiceProvider', '$locationProvider', function ($stateProvider, $httpProvider, msalProvider, $locationProvider) {
                $stateProvider.state("Home", {
                    url: '/Home',
                    controller: "homeCtrl",
                    templateUrl: "/App/Views/Home.html",
                }).state("TodoList", {
                    url: '/TodoList',
                    controller: "todoListCtrl",
                    templateUrl: "/App/Views/TodoList.html",
                    requireLogin: true
                })

                $locationProvider.html5Mode(false).hashPrefix('');

                msalProvider.init(
                    // msal configuration
                );
            }]);
    }
    ```

    *In Angular: app.module.ts*

    ```js
    // Imports...
    @NgModule({
      declarations: [
        AppComponent,
        MsalComponent,
        MainMenuComponent,
        AccountMenuComponent,
        OsNavComponent
      ],
      imports: [
        BrowserModule,
        AppRoutingModule,
        HttpClientModule,
        ServiceWorkerModule.register('ngsw-worker.js', { enabled: environment.production }),
        MsalModule.forRoot(environment.MsalConfig),
        SuiModule,
        PagesModule
      ],
      providers: [
        HttpServiceHelper,
        {provide: HTTP_INTERCEPTORS, useClass: MsalInterceptor, multi: true},
        AuthService
      ],
      entryComponents: [
        AppComponent,
        MsalComponent
      ]
    })
    export class AppModule {
      constructor() {
        console.log('APP Module Constructor!');
      }

      ngDoBootstrap(ref: ApplicationRef) {
        if (window !== window.parent && !window.opener)
        {
          console.log("Bootstrap: MSAL");
          ref.bootstrap(MsalComponent);
        }
        else
        {
        //this.router.resetConfig(RouterModule);
          console.log("Bootstrap: App");
          ref.bootstrap(AppComponent);
        }
      }
    }
    ```
    *MsalComponent:*

    ```js
    import { Component} from '@angular/core';
    import { MsalService } from '@azure/msal-angular';

    // This component is used only to avoid Angular reload
    // when doing acquireTokenSilent()

    @Component({
      selector: 'app-root',
      template: '',
    })
    export class MsalComponent {
      constructor(private Msal: MsalService) {
      }
    }
    ```

## I get this error "Refused to display ... in a frame because it set 'X-Frame-Options' to 'DENY'"

The root cause for this is same as [this question](#how-to-avoid-page-reloads-when-acquiring-and-renewing-tokens-silently). Please try one of the solutions suggested in the answer.

## How do I prevent MSAL from going into infinite loop when renewing token and creates nested iframes?

The root cause for this is same as [this question](#how-to-avoid-page-reloads-when-acquiring-and-renewing-tokens-silently). Please try one of the solutions suggested in the answer.

## I get this error "AADSTS50058: A silent sign-in request was sent but no user is signed in"

**Cause**: This error can occur when MSAL.js sends a silent request (`acquireTokenSilent`) to Azure AD to get a new `access_token` or `id_token` but there is no valid authentication cookie representing a user session sent along with the request. As a result, Azure AD cannot identify the user and returns the above error. One of the following might be the reason for the cookie not being present:

* **Cookie Expired**: If the authentication cookie set by Azure AD in the browser when user logged in is expired or deleted. Usually, the cookie is valid until browsing session is valid which means closing the browser or leaving the browser idle for extended time can delete/expire the cookie.  

**Solution:** User needs to check the "Keep Me Signed In" checkbox on the sign-in screen if the authentication session should be persisted for longer period of time. Otherwise, application needs to log back the user in to create a new session.

* **Using IE/Edge**: The silent token acquisition in MSAL.js happens using hidden iframe. IE/Edge have security zones that prevent sending cookies in an iframe if the iframe's and main app's domains are in different security zones. This means if your app's domain and Azure AD authority url are in different security zones, browser will not send the Azure AD cookie in the iframe request.
  
**Solution:** Both app and Azure AD `authority` url need to be added in the same security zone in the browser settings.

* **3rd Party Cookies Blocked**: If the 3rd party cookies are blocked by the browser, then cookies will not be sent along in the token request. 
 
**Solution:** User (or admin) needs to allow the 3rd party cookies for MSAL.JS silent request to work as expected.

## How do I pass custom state parameter value in MSAL.js authentication request? For example: When you want to pass the page the user is on or custom info to your `redirect_uri`.

The state parameter as defined by OAuth 2.0 is a value included in the request that will also be returned in the token response typically used for preventing **cross-site request forgery** attacks. By default, MSAL.js passes a randomly generated unique `state` value for this purpose in the authentication requests.

This parameter can also be used to encode information of the app's state before redirect. You can pass the user's state in the app, such as the page or view they were on as input to this parameter.

The MSAL.js library allows you to pass your custom state as `state` parameter in the Request object.

```javascript
// Request type
export type AuthenticationParameters = {
    scopes?: Array<string>;
    extraScopesToConsent?: Array<string>;
    prompt?: string;
    extraQueryParameters?: QPDict;
    claimsRequest?: string;
    authority?: string;
    state?: string;
    correlationId?: string;
    account?: Account;
    sid?: string;
    loginHint?: string;
};
```

For example:

```javascript
let loginRequest = {
    scopes: ["user.read", "user.write"],
    state: “page_url”
}

myMSALObj.loginPopup(loginRequest);
```

The passed in state is appended to the unique `GUID` set by MSAL.js when sending the request. When the response is returned, MSAL.js checks for a state match and then returns the custom passed in state in the Response object as `accountState`.

```javascript
export type AuthResponse = {
    uniqueId: string;
    tenantId: string;
    tokenType: string;
    idToken: IdToken;
    accessToken: string;
    scopes: Array<string>;
    expiresOn: Date;
    account: Account;
    accountState: string;
};
```

## I don't understand the redirect flow. How does the `handleRedirectCallback` function works?

The redirect flow can be confusing, as redirecting away from the page means you are creating a whole new instance of the application when you return. This means that calling a redirect method cannot return anything. Rather what happens is, the page is redirected away, you do your sign-in and you are redirected back to your application with the response in the url hash.

Before MSAL.js v1.3 In order to process this hash and cache it, the developer needed to call `handleRedirectCallback()` which kicks off the processing and then calls the user defined function that was passed. However, if `navigateToRequestUrl` property in MSAL configuration parameters was set to **true**, another redirect would be kicked off while processing the hash, meaning that the user-defined function was run on a previous instance of the application, the results of which has now been lost. If you find this is happening to you, try setting `navigateToRequestUrl` to **false**. The downside of doing this is that you need to have every page (that might acquire a token) registered in the app portal as a `redirect_uri`.

In version 1.3.0 we made some changes to this behavior. Now processing of the hash is done on initialization of msal and it is done on the final page after all redirects are complete. Calling `handleRedirectCallback()` now just reaches into MSAL to return the result/error that occurred while processing the hash to the function you defined. In the `handleRedirectCallback` you should do the same things you would have done in the `.then` clause of your popup promise if a result was returned. If an error was returned execute your `.catch` logic. 

Please review one of our samples ([for instance](https://github.com/Azure-Samples/ms-identity-javascript-v2)) to see the redirect flow in action.

## My application has multiple resources it needs to access to. How should I handle scopes for access tokens?

Access tokens are issued per resource (e.g. https://graph.microsoft.com). As such, you cannot use an access token issued for MS Graph API on your custom web API.

During login calls (`loginPopup`, `loginRedirect` etc.), you can provide scopes that span multiple resources, however, when requesting a token (by calling `acquireTokenSilent` for instance), you need to make separate calls for each set of scopes per resource.

For example:

```JavaScript
    const graphToken = await msalInstance.acquireTokenSilent({ 
         scopes: [ "user.read" ] 
    });

    const customApiToken = await msalInstance.acquireTokenSilent({ 
         scopes: ["api://<myCustomApiClientId>/My.Scope"] 
    });
```

## How can my application recognize a user after sign-in? How do I correlate users between applications?

There are two claims in `id_token` that might be useful in this regard: `oid`and `sub` (for a full list of claims, [see](https://docs.microsoft.com/azure/active-directory/develop/id-tokens#payload-claims)).

* `oid`

> The immutable identifier for an object in the Microsoft identity system, in this case, a user account. This ID uniquely identifies the user across applications - two different applications signing in the same user will receive the same value in the oid claim. The Microsoft Graph will return this ID as the id property for a given user account. Because the `oid` allows multiple apps to correlate users, the `profile` scope is required to receive this claim. Note that if a single user exists in multiple tenants, the user will contain a different object ID in each tenant - they're considered different accounts, even though the user logs into each account with the same credentials. The `oid` claim is a **GUID** and cannot be reused.

* `sub`

> The principal about which the token asserts information, such as the user of an app. This value is immutable and cannot be reassigned or reused. The subject is a pairwise identifier - it is unique to a particular application ID. If a single user signs into two different apps using two different client IDs, those apps will receive two different values for the `sub` claim. This may or may not be wanted depending on your architecture and privacy requirements.

You can review our sample [here](https://github.com/Azure-Samples/ms-identity-javascript-react-spa-dotnetcore-webapi-obo) to see the `oid` claim in action. 

## My B2C application has more than one user-flow/policy. How do I work with multiple policies in MSAL.js?

Unfortunately, MSAL.js does not support multiple B2C policies _out-of-the-box_ at this moment. Nevertheless, you can still utilize the library to workaround this limitation. For instance, review our sample [here](https://github.com/Azure-Samples/active-directory-b2c-javascript-msal-singlepageapp) to see how to implement **sign-up/sign-in** and **password reset** user flows.


## I get this error "Access to fetch at [url] has been blocked by CORS policy"

This error occurs with MSAL.js v2.x and is due to improper configuration during **App Registration** on **Azure Portal**. In particular, you should not have both `Web` and `Single-page application` added as a platform under the **Authentication** blade in your App Registration.

## How can I implement password reset user flow in my B2C application with MSAL.js?

Please review our sample [here](https://github.com/Azure-Samples/active-directory-b2c-javascript-msal-singlepageapp) to see how to implement the **password reset** user flow.


## I'm using one of your samples on Internet Explorer and I get the error "SignIn() is not defined"

Our samples use [ES6](http://www.ecma-international.org/ecma-262/6.0/) conventions, in particular **promises**, **arrow functions** and **template literals**. As such, they will **not** work on Internet Explorer out-of-the-box. For **promises**, you need to add a polyfill, i.e.:

```html
<head>
   <!-- adding pollyfil for promises on IE11  -->
      <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/js-polyfills/0.1.42/polyfill.min.js"> 
   </script>
</head>
```

For **arrow functions** and **template literals**, you need to transpile them to old JavaScript. You can use [this tool](https://babeljs.io/repl) to help with the process.

## In the samples, I see scopes passed in `loginRequest` and `tokenRequest` objects. What is the difference between passing scopes during login vs. passing scopes during token acquisition?

The difference is about at which stage the user will be asked for consent.

Consider this:

```JavaScript
const loginRequest = {
  scopes: ["User.Read"]
};

const tokenRequest = {
  scopes: ["Mail.Read"]
};

msalInstance.loginPopup(loginRequest);
// ...

msalInstance.acquireTokenSilent(tokenRequest);
// ...
```

In the above code snippet, the user will consent to `User.Read` scope once s/he authenticates. Later, if s/he requests an `access_token` for `User.Read`, s/he will not be asked for consent again (in other words, s/he can acquire a token **silently**). On the other hand, the user did not consented to `Mail.Read` at the authentication stage. As such, s/he will be asked for consent when s/he requests an `access_token` for that scope. 

See the documentation on [Permissions and Consent](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent) for a longer treatment of this subject

## I'm seeing scopes `openid`, `profile`, `email`, `offline_access` and `User.Read` in my tokens, even though I haven't requested them. What are they?

The first four (`openid`, `profile`, `email` and `offline_access`) are called **default scopes**. They are added to Azure AD as part of Azure AD - OAuth 2.0/OpenID Connect compliance. They are **not** part of any particular API. You can read more about them [here](https://openid.net/specs/openid-connect-core-1_0.html). 

The scope `User.Read`, on the other hand, is an MS Graph API scope. It is also added by default to every app registration. However if your application is not calling MS Graph API, you can simply ignore it.

## What is the difference between `sessionStorage` and `localStorage`?

We offer two methods of storage for Msal, `localStorage` and `sessionStorage`.  Our recommendation is to use `sessionStorage` because it is more secure in storing tokens that are acquired by your users, but `localStorage` will give you Single Sign On accross tabs and user sessions.  We encourage you to explore the options and make the best decision for your application.

## What are the possible configuration options?

For MSAL.js 2.x, please review [this document](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-browser/docs/configuration.md).

## I am moving from MSAL.js 1.x to MSAL.js to 2.x. What should I know?

Please refer to our migration guide [here](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-browser/docs/v1-migration.md).

## How do I acquire an access token? How do I use it?

Please refer to token guide [here](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-browser/docs/acquire-token.md). 

## I am moving from MSAL-Angular 0.x to MSAL-Angular 1.x. What should I know?
Please refer to our migration guide [here](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-angular/docs/0.x-1.x-upgrade-guide.md).

## What do I need to make my app multi-tenant?

Please see the [MSAL.js Multi-tenant Application sample](https://github.com/Azure-Samples/ms-identity-javascript-angular-spa-aspnet-webapi-multitenant).

## How do I provide admin consent for an app that has no user-interaction capability, like a web API?

The solution for this is to allow the user (in this case, an admin-user) to consent to web API at the same time they consent to the front-end application i.e. give a _combined consent_. `/.default` scope can be used to this effect, allowing you to consent to many different scopes at one step. 

> **The .default scope**: This is a built-in scope for every application that refers to the static list of permissions configured on the application registration. Basically, it bundles all the permissions in one scope. The `/.default` scope can be used in any OAuth 2.0 flow, but is necessary when using the v2.0 `/adminconsent` endpoint to request application permissions.

The remaining problem is to configure the web API know that the consent comes from a recognized front-end application, as opposed to some foreign application? For this, you can use the `KnownClientApplications` feature.

> **KnownClientApplications**: an attribute in application manifest. It is used for bundling consent if you have a solution that contains two (or more) parts: a client app and a custom web API. If you enter the appID (clientID) of the client app into this array, the user will only have to consent only once to the client app. Azure AD will know that consenting to the client means implicitly consenting to the web API. It will automatically provision service principals for both the client and web API at the same time. Both the client and the web API app must be registered in the same tenant.

To use it, find the KnownClientApplications in your application manifest (on Azure Portal/App Registration), and add the Application (client) ID of the client application `KnownClientApplications: ["your-client-id-for-client-application"]`. Once you do that, your web API will be able to correctly identify your front-end and the combined consent will be successfully carried out.

## How can I support authentication with personal Microsoft accounts only?

Simply set your `authority` in your MSAL app configuration to **consumers** tenant e.g. https://login.microsoftonline.com/consumers.

## Where is the `authority` domain string on Azure AD Portal?

The `authority` string that you need to supplant to MSAL app configuration is not explicitly listed among the **Endpoint** links on `Azure Portal/AzureAD/App Registration/Overview` page. It is simply the domain part of a `/token` or `/authorize` endpoint, followed by the tenant name or ID e.g. `https://login.microsoftonline.com/common`.

## What are the differences between supported audiences and account types?

Please see the documentation on [Tenancy in Azure Active Directory](https://docs.microsoft.com/azure/active-directory/develop/single-and-multi-tenant-apps#who-can-sign-in-to-your-app)

## How can I acquire tokens faster?

Please refer to our performance guide [here](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/lib/msal-core/docs/performance.md)

## How long do tokens last? How long are they valid for?

Token lifetimes are 1 hour and the session lifetime is 24 hours. This means that if no requests have been made in 24 hours, you will need to login again before requesting a new token. Refreshing the page will not trigger this on it's own, you will likely receive an I`nteractionRequiredError` the next time you try to call an `acquireToken` method and need to call `loginRedirect` or `loginPopup`.