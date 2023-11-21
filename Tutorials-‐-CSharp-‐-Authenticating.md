Authentication is done using the `UserSystem` singleton. System singleton instances are managed by the static `SystemsManager` class. The code snippet below shows how to retrieve the singleton instance for `UserSystem`.

```c#
using Csp;
using Csp.Services;
using Csp.Systems;

SystemsManager systemManager = SystemsManager.Get();
UserSystem userSystem = systemManager.GetUserSystem();
```

You can then proceed to log in using an account or as a guest user. Most endpoints in CSP are asynchronous and you will need to pass a callback to them. This callback will be called once for each progress update, and once more when the request has completed.

```c#
void OnLogin(LoginStateResult result) {
  EResultCode resCode = result.GetResultCode();

  // If the request fails, ResultCode will be set to EResultCode.Failed
  if (resCode == EResultCode.Failed) {
    // ResultBase.FailureReason will be set if the request failed and should
    // be used to determine the cause of the failure.
    var reason = (ELoginStateFailureReason)result.GetFailureReason();

    switch (reason) {
      case ELoginStateFailureReason.EmailNotConfirmed:
        Console.WriteLine("User email not verified! Please follow the link in the verification email sent to you after registering an account.");
        break;
      case ELoginStateFailureReason.AgeNotVerified:
        Console.WriteLine("User has not confirmed they are over 18! Either you are too young or should re-enter your DoB on the sign in page.");
        break;
      case ELoginStateFailureReason.Unknown:
        // If FailureReason is unknown, check the HTTP response code. If it is 403, the provided account credentials were incorrect.
        Console.WriteLine($"Request failed with HTTP response code {result.GetHttpResultCode()}");
        break;
    }
  }
}

// Log in using a registered account
// The 4th parameter is a boolean indicating whether the user has verified their age or not, and can be null to use the value supplied during a previous call to Login() or CreateUser()
using LoginStateResult result = await userSystem.Login("<username - leave empty>", "<account email>", "<account password>", true);
OnLogin(result);

// Log in using a guest account
// The 1st parameter is the same boolean as above
using LoginStateResult result = await userSystem.LoginAsGuest(true);
OnLogin(result);
```

<br><br><br>

<div align="left">

[<kbd> <br><sup>Previous</sup><br><br>〈 Tutorials - C++ - Initialising <br> </kbd>](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Tutorials-%E2%80%90-CPlusPlus-%E2%80%90-Initialising)

</div>