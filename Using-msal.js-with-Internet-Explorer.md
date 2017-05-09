msal.js is generated so that it can run in Internet Explorer.

## Authoring an application which will run in Internet Explorer
if you intend to use msal.js in applications that can run in Internet Explorer, you will need to add a reference to a premise polyfill before referencing the msal.js script. 

This is msal.js because Internet Explorer does not support JavaScript promises natively.


## Debugging an application which will run in Internet Explorer
### This works in production
If you deploy your application to production (for instance in Azure Web apps), this will work normally, provided the end user has accepted popups. We tested it with Internet Explorer 11.

### To run locally in IE, temporarily disable the "protected mode" .
However, if you, as a developer, want to debug locally your application running in Internet Explorer (for instance as http://localhost:1234), you need to be aware of the following: 
- Internet Explorer has a security mechanism named "Protected mode" which will prevent msal.js to work correctly. Among the symptom, the page can for instance be redirected to http://localhost:1234/null.
- to run and debug your application locally, you'll need to disable the "protected mode". For this, go to Settings (the gear icon) | Internet Options | Security, click on the Internet zone, and uncheck "Enable Protected Mode (requires restarting Internet Explorer)". Internet Explorer will complain that your computer is no longer protected. Acknowledge
  - restart Internet explorer 
  - Run and debug your application

When you are done, restaure Internet explorer security settings by going to Settings | Internet Options | Security | Reset all zones to default level
