## Code style
Foundation closely follows coding standards outlined in the [Epic C++ Coding Standard](https://docs.unrealengine.com/5.2/en-US/epic-cplusplus-coding-standard-for-unreal-engine/).

All variable, field, parameter, class, and function names should be UpperCamelCase. We include a .clang-format file to help with code formatting which is run on a pre-commit hook.

Foundation makes use of Macros to add additional functionality to the public interface when it is processed by the wrapper generator. Because of this, it's important to understand the correct usage of these Macros so Foundation works correctly when being used with other languages.

* Use `OLY_API` to mark your class or free function for export. This allows it to be accessed across the DLL boundary and be made visible by the wrapper generator.
  ```c++
  OLY_API void DoSomething();

  class OLY_API MyClass { }
  ```
* Functions or fields that should not be wrapped should be marked with `OLY_NO_EXPORT`.
  ```c++
  // This function will still be exported in the DLL, but not wrapped by the wrapper generator.
  OLY_API OLY_NO_EXPORT void DoSomethingFromUnreal();
  ```

* Entire files can also be ignored by placing `OLY_NO_EXPORT` at the top of the file after the header includes.
* Blocks of code that should be ignored by the wrapper generator (in the case of syntax not being supported yet) should be surrounded by `OLY_START_IGNORE` and `OLY_END_IGNORE`

  ```c++
  class OLY_API MyClass
  {
    OLY_START_IGNORE
    // Friend template class declarations are not yet parsed correctly by the wrapper generator.
    friend class oly::MyTemplateClass<int>;
    OLY_END_IGNORE
  }
  ```

* Reference-type parameters intended to store an output of a function should be marked with `OLY_OUT`.
  ```c++
  OLY_API void GetSomeIntValue(OLY_OUT int& OutValue)
  {
    OutValue = 5;
  }
  ```
* Reference-type parameters intended to both provide an initial value and store an output of a function should be marked with `OLY_IN_OUT`.
  ```c++
  OLY_API void ReadSomeBytes(OLY_IN_OUT int& Count) 
  {
    // Reads at most Count bytes from the socket and stores the number of read bytes in Count
    Count = socket.read(buffer, Count);
  }
  ```
* Functions that take a callback should always have the callback as the last parameter.

* Functions that take a callback that is intended to only be called once when the requested action has been completed should be marked with `OLY_ASYNC_RESULT`.
  ```c++
    // Log out of the current account asynchronously.
    OLY_API OLY_ASYNC_RESULT void LogOut(LogOutCallback Callback);
  ```
* If the callback should also be called with progress updates for the requested action (as is the case with file downloads), it should instead use `OLY_ASYNC_RESULT_WITH_PROGRESS`.

* Functions that take a callback that is intended to be called whenever an event occurs should be marked with `OLY_EVENT`.

  ```c++
    // Allow the user to set a callback to be notified when the client is disconnected.
    OLY_API OLY_EVENT void SetDisconnectCallback(DisconnectCallback Callback);
  ```

* Classes that are meant to be used as interfaces should be marked with `OLY_INTERFACE`

  ```c++
  class OLY_API OLY_INTERFACE IMyInterfaceClass 
  {
    public:
      virtual void DoSomething() = 0;
  }
  ```

* _**NOTE: Interface classes must only contain pure virtual functions and must also contain a virtual default destructor.**_
* Classes that should never be disposed by the wrapper should be marked with `OLY_NO_DISPOSE`. This is useful for classes where only a single instance will ever be created and is owned by another class (as is the case for all of the *System classes and SystemsManager). Interfaces should also use the "I" prefix.

```c++
  class OLY_API OLY_NO_DISPOSE ClassWithSingleInstanceOwnedByManager { }
```