# Setting Up Test Account Credentials

_Tests require account credentials to be passed to them and no longer use a hard-coded account._

## File Location

If you want to run tests locally, you will need to create a `test_account_creds.txt` file in the following locations:

> connected-spaces-platform\Tests\Binaries\x64\DebugDLL-CSharp

> connected-spaces-platform\Tests\Binaries\x64\DebugDLL

## File Format

`test_account_creds.txt` should contain the following information:

``` 
<main test account email> <main test account password> 
<alt test account email> <alt test account password> 
```

> :warning: **Both accounts need to have been verified** (by clicking the email verification link sent upon account creation).

## Test Account Requirements

* The main and alt test accounts must be different accounts. (Ensuring that both are registered and authenticated by the email you are sent post account creation! This applies to alias accounts also!)
* The main account must have at least the `internal-service` user role in order for all tests to pass.