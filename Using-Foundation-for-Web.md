1. Grab and install the latest version of the com.magnopus.olympus.foundation.web NPM package from [GitHub](https://github.com/orgs/magnopus-opensource/packages?repo_name=csp-foundation).
2. Import the Foundation for Web module:
    - `import * as Olympus from './node_modules/@magnopus-opensource/csp-foundation/olympus.foundation.js';`
3. Await `Olympus.ready()`, passing `true` to load the Debug build of Foundation, and `false` or no value to load the Release build:
    - `await Olympus.ready(true);`
4. If needed, custom paths for the WASM files are supported. e.g.
    - `var options = new FoundationOptions();`
    - `options.wrapperUrl = "./Debug/OlympusFoundation_WASM.js";`
    - `options.wasmUrl = "./OlympusFoundation_WASM.wasm";`
    - `options.workerUrl = "./OlympusFoundation_WASM.worker.js";`
    - `await Olympus.ready(options);`
5. That's all! You can now start calling Foundation functions:
    - `console.log(Olympus.OlympusFoundation.getVersion());`

NOTE: You can also store the return value from the `ready()` promise and use it to access Emscripten functions directly:
  * `var Module = await Olympus.ready(); var buf = Module._malloc(32);`
