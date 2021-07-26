## Problem statement
MSAL requires developers to implement their own logic for persisting the token cache on `Node`. Providing a secure location is a difficult problem, especially one that can be accessed through Node APIs on both Windows, Mac and Linux.

## Goals
* Provide a robust, secure and configurable token cache persistence implementation across Windows, Mac and Linux for public client applications (rich clients, CLI applications etc.)
* Token cache storage can be accessed by multiple processes concurrently.

## Non Goals
* This implementation is not suitable for web app / web api scenarios, where storing the cache should be done in memory, Redis, Sql Server etc. Have a look at the [web samples](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/samples/msal-node-samples) for server-side implementations.

## Code
### Installing the @azure/msal-node-extensions NPM package
Add the @azure/msal-node-extensions NPM package to your project by running the commands below
```bash
npm i @azure/msal-node-extensions --save
```

## Configuring the token cache
Here is a code snippet on how to configure the token cache.

```js

const { 
    DataProtectionScope,
    Environment,
    PersistenceCreator,
    PersistenceCachePlugin,
} = require("@azure/msal-node-extensions");

// You can use the helper functions provided through the Environment class to construct your cache path
// The helper functions provide consistent implementations across Windows, Mac and Linux.
const cachePath = path.join(Environment.getUserRootDirectory(), "./cache.json");

const persistenceConfiguration = {
    cachePath,
    dataProtectionScope: DataProtectionScope.CurrentUser,
    serviceName: "<SERVICE-NAME>",
    accountName: "<ACCOUNT-NAME>",
    usePlaintextFileOnLinux: false,
}

// The PersistenceCreator obfuscates a lot of the complexity by doing the following actions for you :-
// 1. Detects the environment the application is running on and initializes the right persistence instance for the environment.
// 2. Performs persistence validation for you.
// 3. Performs any fallbacks if necessary.
PersistenceCreator
.createPersistence(persistenceConfiguration)
.then(async (persistence) => {
    const publicClientConfig = {
        auth: {
            clientId: "<CLIENT-ID>",
            authority: "<AUTHORITY>",
        },

        // This hooks up the cross-platform cache into MSAL
        cache: {
            cachePlugin: new PersistenceCachePlugin(persistence)
        }
    };

    const pca = new msal.PublicClientApplication(publicClientConfig);
    
    // Use the public client application as required...
});
```

All the arguments for the persistence configuration are explained below:
| Field Name | Description | Required For |
| ---------- | ----------- | ------------ |
| cachePath  | This is the path to the lock file the library uses to synchronize the reads and the writes | Windows, Mac and Linux |
| dataProtectionScope | Specifies the scope of the data protection on Windows either the current user or the local machine. | Windows |
| serviceName | This specifies the service name to be used on Mac and/or Linux | Mac and Linux |
| accountName | This specifies the account name to be used on Mac and/or Linux | Mac and Linux |
| usePlaintextFileOnLinux | This is a flag to default to plain text on linux if libsecret fails. Defaults to `false` | Linux |

## Sample
Have a look at a [simple auth-code app](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/extensions/samples/msal-node-extensions) using this token cache. We use this for testing on Windows, Mac and Linux.

## Security Boundary
On Windows and Linux, the token cache is scoped to the user session, i.e. all applications running on behalf of the user can access the cache. Mac offers a more restricted scope, ensuring that only the application that created the cache can access it, and prompting the user if others apps want access.

## Encryption and storage
### Windows
[DPAPI](https://docs.microsoft.com/en-us/dotnet/standard/security/how-to-use-data-protection) is used to encrypt the token cache. The encrypted data is stored in a file in LocalAppData folder.

### Mac
The token cache is stored in the Mac KeyChain, which encrypts it on behalf of the user and the application itself.

### Linux
The token cache is stored in the a wallet such as Gnome Keyring or KWallet using [LibSecret](https://wiki.gnome.org/Projects/Libsecret). Its contents can be visualized using tools such as Gnome Seahorse.

![linux token cache](https://user-images.githubusercontent.com/12273384/71182372-e3fcda00-226d-11ea-9410-a150476ca879.png)

### Linux Fallback
KeyRings does not work in headless mode (e.g. when connected over SSH or when running Linux in a container) due to a dependency on X11. To overcome this, a fallback to a plaintext file can be configured. See this example for how to [configure it](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/extensions/samples/msal-node-extensions).

## Other language implementations
Similar functionality exists in Java and Python libraries:

- https://github.com/AzureAD/microsoft-authentication-extensions-for-python
- https://github.com/AzureAD/microsoft-authentication-extensions-for-java (private repo for the moment)
- https://github.com/AzureAD/microsoft-authentication-extensions-for-dotnet

## Architecture
For an architectural overview see [cache architecture diagram](https://github.com/AzureAD/microsoft-authentication-library-for-js/blob/dev/extensions/docs/diagrams/png/msal-node-extensions-persistence-cache-plugin.png)

Cross process synchronisation is done using file locks, since this is the only mechanism available on all platforms.