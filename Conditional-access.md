## Handling Conditional access

When getting tokens silently (using acquireTokenSilent), your application may receive errors when a [conditional access claims challenge](https://docs.microsoft.com/en-us/azure/active-directory/develop/conditional-access-dev-guide#scenario-single-page-app-spa-using-adaljs) such as MFA policy is required by an API you are trying to access.

The pattern to handle this error is to make an interactive acquireToken call in MSAL.js such as acquireTokenPopup or acquireTokenRedirect as shown below:

```js
this.acquireTokenSilent(applicationConfig.graphScopes).then(function (accessToken) {
    updateUI();
}, function (error) {
    console.log(error);
    this.acquireTokenPopup(applicationConfig.graphScopes).then(function (accessToken) {
        updateUI();
    }, function (error) {
        console.log(error);
    });
});

```

This prompts the user and gives them the opportunity to satisfy the required CA policy.

In certain cases when calling an API requiring Conditional Access, you can receive a claims challenge in the error from the API. In this case, you can pass the claims as extraQueryParameters in the acquireToken call so that the user is prompted to satisfy the appropriate policy as follows:

```js
acquireTokenPopup(applicationConfig.graphScopes, null, null, "&claims=" + claims);
```
