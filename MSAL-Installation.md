## Installation via NPM

**(https://www.npmjs.com/package/msal)**

`npm install msal`

or

`npm install @azure/msal`

### Via Latest Microsoft CDN Version

<!-- Latest compiled and minified JavaScript -->

        <script type="text/javascript" src="https://alcdn.msauth.net/lib/1.1.3/js/msal.js" integrity="sha384-3cT22wEPS/umVHpe5hGwbRF8PLObcSXaaFncKfbzutTBzn/aEMQ6aIlxaa6J2TG1" crossorigin="anonymous"></script>
        <script type="text/javascript" src="https://alcdn.msauth.net/lib/1.1.3/js/msal.min.js" integrity="sha384-kYijiCrNWywvKX1VI7259ktIf0ebXhlDeVD2dBEX+GeVbmY1GEboq3dsDDvYuDP/" crossorigin="anonymous"></script>


#### Note: 
- [Subresource Integrity (SRI)](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) hashes are optional fields in the MSAL library.
- All hashes are unique to the version of MSAL. You can find the previous hashes on the [MSAL Wiki page]().
- We recommend including the SRI Hash with all script tags when using `msal.js` or `msal.min.js`. When providing the SRI Hash, you **must** also provide the `crossorigin="anonymous"` field in the same tag.
- Find all CDN URLs and SRI hashes for all the MSAL.js releases [here](https://github.com/AzureAD/microsoft-authentication-library-for-js/wiki/MSAL-JS-CDN-URL-and-SRI-Hash)
### CDN Resilience:

If you would like to utilize resilient import from Microsoft's CDN, you can include the following tags as below in your code:

    <script type="text/javascript" src="https://alcdn.msauth.net/lib/{version}/js/msal.js" integrity="sha{alg}-{checksum}" crossorigin="anonymous"></script>

     
### IE support
Internet Explorer does not have native Promise support, and so you will need to include a polyfill for promises such as bluebird. 

    <!-- IE support: add promises polyfill before msal.js  -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/bluebird/3.3.4/bluebird.min.js" class="pre"></script>
    <script src="https://secure.aadcdn.microsoftonline-p.com/lib/1.0.0/js/msal.min.js"></script>

### Importing in ES6

You can import the Msal module in ES6 using the following syntax:

`import * as Msal from 'msal'; `
