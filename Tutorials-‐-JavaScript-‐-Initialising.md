Connected Spaces Platform needs to be initialised before making any calls to other parts of its API. For this, you will need a valid CSP tenant. If you don't already have one, you'll need to [apply for one](https://www.magnopus.com/csp/for-developers#tenant-id).

```javascript
import { ready, CSPFoundation } from 'connected-spaces-platform.web';

// We first need to load the CSP WASM module by calling `ready`
await ready();

/* 
 * The first parameter passed to Initialise is the CHS services root URL.
 * "ogs-ostage" is the environment, and is currently the only environment publicly available for clients.
 * The last parameter is your tenant ID.
 */
CSPFoundation.initialise('https://ogs-ostage.magnoboard.com', '<your tenant>');
```

After initialising, you should then set the user agent information that will be used for all requests made by CSP.

```javascript
import { ClientUserAgent } from 'connected-spaces-platform.web';

const userAgent = ClientUserAgent.create();
userAgent.cSPVersion        = CSPFoundation.getVersion();
userAgent.clientOS          = '<your current OS identifier>';
userAgent.clientSKU         = '<an identifier for your project>';
userAgent.clientVersion     = '<your project version identifier>';
userAgent.clientEnvironment = '<your project environment>';

CSPFoundation.setClientUserAgentInfo(userAgent);
userAgent.delete();
```

<br><br><br>

<div align="left">

[<kbd> <br><sup>Previous</sup><br><br>〈 Tutorials - JavaScript <br> </kbd>](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Tutorials-%E2%80%90-JavaScript)

</div>

<div align="right">

[<kbd> <br><sup>Next</sup><br><br> Tutorials - JavaScript - Authenticating ⟩<br> </kbd>](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Tutorials-%E2%80%90-JavaScript-%E2%80%90-Authenticating)

</div>