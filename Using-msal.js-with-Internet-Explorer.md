msal.js is generated for [JavaScript ES5](https://fr.wikipedia.org/wiki/ECMAScript#ECMAScript_Edition_5_.28ES5.29) so that it can run in Internet Explorer. There are, however a few things to know.

## Authoring an application which will run in Internet Explorer
if you intend to use msal.js in applications that can run in Internet Explorer, you will need to add a reference to a premise polyfill before referencing the msal.js script. 
```JavaScript
 <script src="https://cdnjs.cloudflare.com/ajax/libs/bluebird/3.3.4/bluebird.min.js" class="pre"></script> 
```
This is because Internet Explorer does not support JavaScript promises natively.

## Debugging an application which will run in Internet Explorer
### This just works in production
If you deploy your application to production (for instance in [Azure Web apps](https://docs.microsoft.com/en-us/azure/app-service-web/)), this will normally work fine, provided the end user has accepted popups. We tested it with Internet Explorer 11.

### To run locally in IE, temporarily disable the "protected mode" .
However, if you, as a developer, want to debug locally your application running in Internet Explorer (let's assume in the next paragraph that you want to run your application as http://localhost:1234), you need to be aware of the following: 
- Internet Explorer has a security mechanism named "Protected mode" which will prevent msal.js to work correctly. Among the symptoms, after you sign-in, the page can be redirected to http://localhost:1234/null.

- to run and debug your application locally, you'll need to disable this "protected mode". For this:
  - go to Internet Explorer Settings (the gear icon) 
  - then choose Internet Options | Security, click on the Internet zone, and **uncheck "Enable Protected Mode** (requires restarting Internet Explorer)". Internet Explorer will complain that your computer is no longer protected. Acknowledge
  - restart Internet explorer 
  - Run and debug your application

When you are done, restaure Internet explorer security settings by going to IE Settings | Internet Options | Security | **Reset all zones to default level**
