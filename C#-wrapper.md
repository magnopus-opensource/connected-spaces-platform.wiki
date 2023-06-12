_TODO: Add intro section explaining what the C# wrapper is, how it is generated and maintained, briefly how it relates to other parts of the wrapper pipeline. Remember the goal is to help the reader understand if they've found the right page, given their goal to find a particular piece of information._

***
Table of Contents
- [General rules](#general-rules)
- [Classes](#classes)
- [Template classes](#template-classes)
- [Return types](#return-types)
  * [Primitives](#primitives)
  * [Classes](#classes-1)
  * [`oly_common::String`](#oly_commonstring)
- [Parameter types](#parameter-types)
  * [Primitives](#primitives-1)
***

## General rules
* The root namespace of the C# wrapper should be `Olympus.Foundation`.

## Classes
* All classes without a base type should inherit from `NativeClassWrapper`.
  * The exception to this is classes marked with `OLY_INTERFACE`, which should have no base type.
* All classes marked with `OLY_INTERFACE` should be wrapped as C# interfaces.

## Template classes
* Template classes should be wrapped as C# generic classes.

## Return types
### Primitives

* Primitive C types should be translated to the equivalent C# type.
  * `int8_t` -> `sbyte`
  * `uint8_t` -> `byte`
  * `short`, `signed short`, `short int`, `signed short int`, `int16_t` -> `short`
  * `unsigned short`, `unsigned short int`, `uint16_t` -> `ushort`
  * `int`, `signed int`, `long`, `signed long`, `long int`, `signed long int`, `int32_t` -> `int`
  * `unsigned int`, `unsigned long`, `unsigned long int`, `uint32_t` -> `uint`
  * `long long`, `signed long long`, `long long int`, `signed long long int`, `int64_t` -> `long`
  * `unsigned long long`, `unsigned long long int`, `uint64_t` -> `ulong`
  * `float` -> `float`
  * `double` -> `double`

* The P/Invoke signature for any C wrapper functions returning primitive pointers should use IntPtr to represent the pointer.

* By-value return types should be kept as-is.
  ```c++
  // C++
  namespace oly {
    OLY_API int32_t GetPrimitiveByValue();
  }
  ```
  ``` c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern int oly_GetPrimitiveByValue();

      public int GetPrimitiveByValue() {
        return oly_GetPrimitiveByValue();
      }
    }
  }
  ```

* Non-const pointer and reference return types should be returned as `Ref<T>`.
  ```c++
  // C++
  namespace oly {
    OLY_API int32_t& GetPrimitiveByReference();
  }
  ```
  ``` c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern IntPtr oly_GetPrimitiveByReference();

      public Ref<int> GetPrimitiveByReference() {
        return new Ref<int>(oly_GetPrimitiveByReference());
      }
    }
  }
  ```

* Const pointer or reference return types should be passed by value.
  ```c++
  // C++
  namespace oly {
    OLY_API const int32_t* GetPrimitiveByConstPointer();
  }
  ```
  ``` c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern int oly_GetPrimitiveByConstPointer();

      public int GetPrimitiveByConstPointer() {
        return oly_GetPrimitiveByConstPointer();
      }
    }
  }
  ```

### Classes

* Classes are always returned from the C interface as `NativePointer`.
* The returned pointer should be passed to the class' `internal` constructor.
  ```c++
  // C++
  namespace oly {
    OLY_API oly::MyClass& GetClassByReference();
  }
  ```
  ```c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern NativePointer oly_GetClassByReference();

      public Olympus.Foundation.MyClass GetClassByReference() {
        return new Olympus.Foundation.MyClass(oly_GetClassByReference());
      }
    }
  }
  ```

### `oly_common::String`

* String returns should be converted to a C# string using `WrapperHelper.NativeUTF8ToString()`. The pointer returned from the C interface should then freed with `Foundation.Free()`.
  ```c++
  // C++
  namespace oly {
    OLY_API oly_common::String GetStringByValue();
  }
  ```
  ```c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern IntPtr oly_GetStringByValue();

      public string GetStringByValue() {
        var result = oly_GetStringByValue();

        var stringResult = WrapperHelper.NativeUTF8ToString(result);
        Foundation.Free(result);

        return stringResult;
      }
    }
  }
  ```

## Parameter types
* Parameter names should be converted from `UpperCamelCase` to `lowerCamelCase`.

### Primitives

* By-value parameter types should be kept as-is.
  ```c++
  // C++
  namespace oly {
    OLY_API void SetPrimitiveByValue(int32_t Value);
  }
  ```
  ```c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern void oly_SetPrimitiveByValue(int value);

      public void SetPrimitiveByValue(int value) {
        oly_SetPrimitiveByValue(value);
      }
    }
  }
  ```

* Non-const reference parameter types marked with `OLY_OUT` should be passed as out parameters.
  ```c++
  // C++
  namespace oly {
    OLY_API void GetPrimitiveByOut(OLY_OUT int32_t& OutValue);
  }
  ```
  ```c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern void oly_GetPrimitiveByOut(out int outValue);

      public void GetPrimitiveByOut(out int outValue) {
        oly_SetPrimitiveByValue(out outValue);
      }
    }
  }
  ```

* Non-const reference parameter types marked with `OLY_IN_OUT` should be passed as ref parameters.
  ```c++
  // C++
  namespace oly {
    OLY_API void SetPrimitiveByInGetByOut(OLY_IN_OUT int32_t& InOutValue);
  }
  ```
  ```c#
  // C#
  namespace Olympus.Foundation {
    public static class Foundation {
      [DllImport("OlympusFoundation.dll")]
      static extern void oly_SetPrimitiveByInGetByOut(ref int inOutValue);

      public void SetPrimitiveByInGetByOut(ref int inOutValue) {
        oly_SetPrimitiveByInGetByOut(ref inOutValue);
      }
    }
  }
  ```