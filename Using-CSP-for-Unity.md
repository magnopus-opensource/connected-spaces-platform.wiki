Here, we cover the basics required to install the CSP package in your own Unity project. CSP packages are hosted on [npmjs](https://www.npmjs.com/package/connected-spaces-platform.unity.core) and this page will show you how to reference those packages from the Unity Package Manager.

## Package Installation Steps

1. Navigate to your project's `Project Settings`.
2. Select the `Package Manager` option.
3. Add a new Scoped Registry with the following details:

> **Name** `npmjs`  
> **URL** [https://registry.npmjs.org](https://registry.npmjs.org)  
> **Scope(s)** `connected-spaces-platform`  

4. Save the new scoped registry.

![image](https://github.com/magnopus-opensource/connected-spaces-platform/assets/99482500/94c91c68-3e27-4ff3-9f8f-b77b64a15415)

5. Navigate to the Package Manager window via `Window->Package Manager`
6. From the Packages dropdown, select the `My Registries` option.

![image](https://github.com/magnopus-opensource/connected-spaces-platform/assets/99482500/e06f2e2a-92ce-41ac-a484-84f6e6ca343c)

7. From the `Other` category, selected the `connected-spaces-platform.unity.core` package.
8. Select `Install` to add the latest version of the package to your project.

![image](https://github.com/magnopus-opensource/connected-spaces-platform/assets/99482500/205d0053-f419-416a-8cb6-e3ba20def5a0)

