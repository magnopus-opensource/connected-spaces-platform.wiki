***
Table of Contents
- [General rules](#general-rules)
- [Classes](#classes)
- [Template classes](#template-classes)
- [Return types](#return-types)
  * [Primitives](#primitives)
  * [Classes](#classes-1)
  * [`csp::common::String`](#csp::commonstring)
- [Parameter types](#parameter-types)
  * [Primitives](#primitives-1)
***

## General rules
* The root namespace of the TypeScript wrapper should be `Csp`.

## Classes
* All public fields and functions should be wrapped.
* Fields are wrapped with a getter function and a setter function.
* Private constructors/destructors should not be wrapped.

## Return types
### Primitives

* Primitive C types should be translated to the equivalent Typescript type.
  * `int8_t` -> `sbyte`
  * `uint8_t` -> `byte`
  * `short`, `signed short`, `short int`, `signed short int`, `int16_t` -> `number`
  * `unsigned short`, `unsigned short int`, `uint16_t` -> `number`
  * `int`, `signed int`, `long`, `signed long`, `long int`, `signed long int`, `int32_t` -> `number` or `bigint`
  * `unsigned int`, `unsigned long`, `unsigned long int`, `uint32_t` -> `number`
  * `long long`, `signed long long`, `long long int`, `signed long long number`, `int64_t` -> `number`
  * `unsigned long long`, `unsigned long long int`, `uint64_t` -> `number`
  * `float` -> `number`
  * `double` -> `number`
  * `char*` -> `string`

* The P/Invoke signature for any C wrapper functions returning primitive pointers should use IntPtr to represent the pointer.

By-value return types should be kept as-is.
* By-value return types should be kept as-is.
  ```c++
  // C++
  namespace csp {
    CSP_API int32_t GetPrimitiveByValue();
  }
  ```
  ``` Typescript
  // TypeScript
  export class Global {
    GetPrimitiveByValue() {
      return Module.ccall("csp_Global_GetPrimitiveByValue_uint32_t", "number", [], []);
    }
  }
  ```
  * Const pointer or reference return types should be passed by value.
  ```c++
  // C++
  namespace csp {
    CSP_API const int32_t* GetPrimitiveByConstPointer();
  }
  ```
  ``` Typescript
  // Typescript
    export class Global {
      getAssetSystem() {
            var _ret = Module._malloc(8);
            Module.ccall("csp_Global_GetPrimitiveByValue_uint32_tP", "number", [], [_ret]);
            var _nPtr = new number(getNativePointer(_ret));
            Module._free(_ret);
            return _nPtr;
        }
  }
  ```
### Classes
* Classes are always returned from the C interface as `NativePointer`.
``` c++
// C++
  namespace csp {
    CSP_API MyClass& GetClassByReference();
  }
  ```
  ``` Typescript
  // Typescript
  export namespace Csp {
    export class Global {
      getClassByReference() {
          var _ret = Module._malloc(8);
          Module.ccall("csp_Global_GetClassByReference_MyClassP", "void", [], [_ret]);
          var _nPtr = new MyClass(getNativePointer(_ret));
          Module._free(_ret);
          return _nPtr;
        }
      }
    }
  ```

### `csp::common::String`
* `csp::common::String` is converted to and from native pointers using `stringToBuffer` and `UTF8ToString`
  ```c++
  // C++
  namespace csp {
    CSP_API csp::common::String GetStringByValue();
  }
  ```
  ```c#
  // TypeScript
  export namespace csp {
    getStringByValue(): string {
      return Module.ccall(
        "csp_Global_GetStringByValueC_StringRC",
        "string",
        [],
        [this.pointer],
      );
    }
    }

  ```

## Parameter types
* Parameter names should be converted from `UpperCamelCase` to `lowerCamelCase`.

### Primitives

* By-value parameter types should be kept as-is.
  ```c++
  // C++
  namespace csp {
    CSP_API void SetPrimitiveByValue(int32_t Value);
  }
  ```
  ```TypeScript
  // TypeScript
  export namespace csp {
      setPrimitiveByValue(value: "number"){
        return Module.ccall(
          "csp_Global_SetPrimitiveByValue_int32_tRC",
          "void",
          ["number"],
          [this.pointer],
        );
      }
      }
  ```