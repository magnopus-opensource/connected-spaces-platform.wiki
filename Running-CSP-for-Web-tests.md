## Prerequisites
* Node.js
* Python 3.x
* Requests Python module (`pip install requests`)
* Selenium Python module (`pip install --user selenium`)

## Initial Set-Up
CD to `Tests/Web/html` and run `npm install`. This will install the com.magnopus.olympus.foundation.web package.

## Running Tests
Run `Tests/Web/main.py`. This can be done manually, or from VSCode using the below `launch.json` (save it to `<connected_spaces_platform_repo>/Tests/Web/.vscode/`):

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Workspace",
            "type": "python",
            "request": "launch",
            "program": "main.py",
            "console": "integratedTerminal",
            "args": [
                //"-t=TestSuiteName",
                //"-t=TestSuiteName.TestName"
            ]
        }
    ]
}
```

Individual tests can be selected to run by passing the test name to the script with the `-t` flag. Test names are in the form `TestSuiteName.TestName`. Entire test suites can also be run by passing the test suite name with the `-t` flag. Multiple `-t` flags can be passed, with each one adding another test or test suite to be run. For example, to run all UserSystem tests and the CreateSpace test, you can pass `-t=UserSystemTests -t=SpaceSystemTests.CreateSpaceTest` to main.py.

## Running Tests on a Local Build of Foundation
After you have run the commands in [Build Foundation on Web locally](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Building-Foundation-for-Web-locally), you can replace the files in `Tests/Web/html/node_modules/@magnopus/com.magnopus.olympus.foundation.web/` with the WASM wrapper Foundation files in `Tools/WrapperGenerator/Output/TypeScript`. <br>
**In addition** you will have to copy the WASM binaries to the corresponding Tests Release/Debug folder. <br>
For instance: if you've built the debug Foundation version you will have to copy all the files from `Library/Binaries/wasm/Debug` into `Tests/Web/html/node_modules/@magnopus/com.magnopus.olympus.foundation.web/Debug`.<br>

**NOTE**: If you'll be testing next locally, 
* Make sure to restart the local HTTP server
* Make sure to trigger an "Empty cache and and hard refresh" (In Chrome, right click on the Refresh button and select the option) after copying newly built wrapper or binary files.

## Debugging Tests from Chrome
If you would like to manually run tests from your browser instead of them being run by the python script, pass the argument `--serve-only` to `main.py`. This will instruct the script to only start a local web server and not run a headless Chrome instance to run tests. <br>
From your local Chrome browser you can then navigate to  
* `http://localhost:8080/index.html` to run **all** the available tests.
* `http://localhost:8080/index.html?test=UserSystemTests` to run **only** a suite of tests, in this case all the tests inside UserSystemTests file
* `http://localhost:8080/index.html?test=SpaceSystemTests.CreateSpaceTest` to run **only** a particular test, in this case the CreateSpaceTest one.<br>
**Note** You can combine multiple `test=` params in your URL to even run an entire test suite as long as a particular one
<br>
* Breakpoints must be made in chrome not vscode
<br>
<br>
_NOTE: In order to get debugging symbols, you need to modify `Tests/Web/html/index.js` and pass `true` to the call to `Olympus.ready()` (line 4 as of the time of this writing). This will force the tests to load the debug build of Foundation._

## Troubleshooting
* If you get this runtime error when running the tests
![image (3)](https://user-images.githubusercontent.com/99487384/189096921-37511622-d3ff-431f-a1af-41bc622d5b51.png)
It means you're missed the step from the Prerequisites section about installing the Requests Python module.