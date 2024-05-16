In general, when using CSP for Unity, for any target platform, you can follow the guidance on [this page](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Using-CSP-For-Unity). That said, there are a few interesting specifics when it comes to building for VisionOS.

## CSP, VisionOS Target Architecture and Unity
The Vision Pro runs on Apple silicion and does not allow for applications built on Intel architectures to run on it. As a result, CSP binaries available in published packages are all built explicitly for Apple silicon.

This means that the Unity CSP application developer must also be using a version of Unity Editor for Apple silicon.

## Building for Simulator versus Device
In order to produce a VisionOS application with Unity, the developer must first create the Unity project, then invoke a build within Unity editor. This produces an XCode project, from which the developer can compile and package their VisionOS application.

Unity offers two build paths when it comes to VisionOS; building using the simulator SDK and building for physical devices.

Whilst CSP is expected to work out-of-the-box when included in a Unity project being built for the simulator SDK, there is a known issue when building for physical devices.

### Building For VisionOS Devices - Workaround

When the developer reaches the XCode project phase of the build pipeline, and initiates a build, they may encounter a number of CSP-related linker errors at build-time. This is caused by an earlier phase of the build, where code that the compiler determines to be unused is stripped. Interestingly, this does not happen for other platforms when using CSP for Unity, nor for the VisionOS simulator target.

The issue can be worked around by explicitly telling the compiler _not_ to strip certain symbols matching a given pattern. You can do this by:
1. Navigating to the Build Settings of your generated XCode project
2. Finding the section titled Other Linker Flags
3. For each general category of symbols that have been stripped, adding an additional linker flag of the form `-Wl, -exported_symbol,_MySymbolPatternToMatch*`

![image](https://github.com/magnopus-opensource/connected-spaces-platform/assets/99482500/c8bb4fd4-52a3-4a09-855c-de209f411895)

As an example, one class of symbols that the compiler strips for VisionOS device targets is the CSP array symbols. We definitely want those!
These can be resolved by adding the linker flag `-WI,-exported_symbol,_csp_common_Array_*`.


