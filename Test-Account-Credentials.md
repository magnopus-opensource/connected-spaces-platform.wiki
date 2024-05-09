# Default Functional Tests

## File Location

If you want to run tests locally, you will need to create a `test_account_creds.txt` file in the following locations:

C++
- connected-spaces-platform\Tests\Binaries\x64\DebugDLL

WASM
 - connected-spaces-platform\Tests\Web\html\assets

## File Format

`test_account_creds.txt` should contain the following information:

``` 
<main test account email> <main test account password> 
<alt test account email> <alt test account password> 
```

> :warning: **All accounts need to have been verified** (by clicking the email verification link sent upon account creation).

## Test Account Requirements

* In each instance, the main and alt test accounts must be different accounts. (Ensuring that both are registered and authenticated by the email you are sent post-account-creation. This applies to alias accounts also.)


# Organization Functional Tests

## File Location

If you want to run Organization System tests locally, you will need to create a `organization_test_account_creds.txt` file in the following locations:

C++
- connected-spaces-platform\Tests\Binaries\x64\DebugDLL

WASM
 - connected-spaces-platform\Tests\Web\html\assets

## File Format

`organization_test_account_creds.txt` should contain the following information:

``` 
OrgAdminLoginEmail <Organization admin test account email> 
OrgAdminLoginPassword <Organization admin test account password> 
```

> :warning: **All accounts need to have been verified** (by clicking the email verification link sent upon account creation).

## Organization Test Account Requirements

* The organization account **must** belong to an OKO_TESTS Organization and have **both** the `member` and `admin` roles.
* Note: the email address is preceeded with the **OrgAdminLoginEmail** keyword.
* Note: the password is on a new line and preceeded with the **OrgAdminLoginPassword** keyword.