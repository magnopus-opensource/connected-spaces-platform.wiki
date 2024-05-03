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
<no org account email> <no org account password> 
<alt no org account email> <alt no org account password> 
<org member account email> <org member account password> 
<alt org member account email> <alt org member account password> 
<org admin account email> <org admin account password> 
<alt org admin account email> <alt org admin account password> 
```

> :warning: **All accounts need to have been verified** (by clicking the email verification link sent upon account creation).

## Test Account Requirements

* In each instance, the main and alt test accounts must be different accounts. (Ensuring that both are registered and authenticated by the email you are sent post-account-creation. This applies to alias accounts also.)
* The two accounts `main test account email` and `alt test account email` do not need to belong to an Organization.
* The two accounts `no org account email` and `alt no org account email` **must not** belong to an Organization.
* The two accounts `org member account email` and `alt org member account email` **must** belong to an Organization and have **only** the `member` role.
* The two accounts `org admin account email` and `alt org admin account email` **must** belong to an Organization and have **both** the `member` and `admin` roles.