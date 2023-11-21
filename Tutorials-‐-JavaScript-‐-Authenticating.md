Authentication is done using the `UserSystem` singleton. System singleton instances are managed by the static `SystemsManager` class. The code snippet below shows how to retrieve the singleton instance for `UserSystem`.

```javascript
import { Services, Systems } from 'connected-spaces-platform.web';

const systemManager = Systems.SystemsManager.get();
const userSystem = systemManager.getUserSystem();
```

You can then proceed to log in using an account or as a guest user. Most endpoints in CSP are asynchronous and should be awaited.

```javascript
function onLogin(result) {
  const resCode = result.getResultCode();

  // If the request fails, ResultCode will be set to EResultCode.Failed
  if (resCode == Services.EResultCode.Failed) {
    // ResultBase.FailureReason will be set if the request failed and should
    // be used to determine the cause of the failure.
    const reason = result.getFailureReason();

    switch (reason) {
      case Systems.ELoginStateFailureReason.EmailNotConfirmed:
        console.log('User email not verified! Please follow the link in the verification email sent to you after registering an account.');
        break;
      case Systems.ELoginStateFailureReason.AgeNotVerified:
        console.log('User has not confirmed they are over 18! Either you are too young or should re-enter your DoB on the sign in page.');
        break;
      case Systems.ELoginStateFailureReason.Unknown:
        // If FailureReason is unknown, check the HTTP response code.
        // If it is 403, the provided account credentials were incorrect.
        console.log('Request failed with HTTP response code ', result.GetHttpResultCode());
        break;
    }
  }
}

// Log in using a registered account
// The 4th parameter is a boolean indicating whether the user has verified their age or not,
// and can be null to use the value supplied during a previous call to login() or createUser()
const result = await userSystem.login('<username - leave empty>', '<account email>', '<account password>', true);
onLogin(result);
result.delete();

// Log in using a guest account
// The 1st parameter is the same boolean as above
const result = await userSystem.loginAsGuest(true);
onLogin(result);
result.delete();
```

<br><br><br>

<div align="left">

[<kbd> <br><sup>Previous</sup><br><br>〈 Tutorials - JavaScript - Initialising <br> </kbd>](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Tutorials-%E2%80%90-JavaScript-%E2%80%90-Initialising)

</div>