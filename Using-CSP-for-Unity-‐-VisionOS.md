In general, when using CSP for Unity, for any target platform, you can follow the guidance on [this page](https://github.com/magnopus-opensource/connected-spaces-platform/wiki/Using-CSP-For-Unity). That said, there are a few interesting specifics when it comes to building for VisionOS.

## CSP, VisionOS Target Architecture and Unity
The Vision Pro runs on Apple silicion and does not allow for applications built on Intel architectures to run on it. As a result, CSP binaries available in published packages are all built explicitly for Apple silicon.

This means that the Unity CSP application developer must also be using a version of Unity Editor for Apple silicon.
