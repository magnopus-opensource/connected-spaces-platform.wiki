Connected Spaces Platform needs to be initialised before making any calls to other parts of its API. For this, you will need a valid CSP tenant. If you don't already have one, you'll need to [apply for one](https://www.magnopus.com/csp/for-developers#tenant-id).

```c++
#include "CSP/CSPFoundation.h"

/* 
 * The first parameter passed to Initialise is the CHS services root URL.
 * "ogs-ostage" is the environment, and is currently the only environment publicly available for clients.
 * The last parameter is your tenant ID.
 */
csp::CSPFoundation::Initialise("https://ogs-ostage.magnoboard.com", "<your tenant>");
```

After initialising, you should then set the user agent information that will be used for all requests made by CSP.

```c++
csp::ClientUserAgent userAgent;
userAgent.CSPVersion        = csp::CSPFoundation::GetVersion();
userAgent.ClientOS          = "<your current OS identifier>";
userAgent.ClientSKU         = "<an identifier for your project>";
userAgent.ClientVersion     = "<your project version identifier>";
userAgent.ClientEnvironment = "<your project environment>";

csp::CSPFoundation::SetClientUserAgentInfo(userAgent);
```

<br><br><br>

<div align="left">

[<kbd> <br><sup>Previous</sup><br><br>〈 Tutorials - C++ <br> </kbd>](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Tutorials-%E2%80%90-CPlusPlus)

</div>

<div align="right">

[<kbd> <br><sup>Next</sup><br><br> Tutorials - C++ - Authenticating ⟩<br> </kbd>](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Tutorials-%E2%80%90-CPlusPlus-%E2%80%90-Authenticating)

</div>