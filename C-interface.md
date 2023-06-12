_TODO: Add intro section. The goal of the intro should be to help the reader understand if this is the right page for what they're seeking. So for this, we should be talking about what the C wrapper is, how it is created and maintained, and how it relates to other parts of the wrapper generator pipeline._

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
* All functions in the C interface should be marked with `OLY_C_API` instead of `OLY_API`. This is to accommodate Emscripten's requirements for exported functions in the WASM binary.

## Classes
* All public fields and functions should be wrapped.
  * Fields are wrapped with a getter function and a setter function.
* Private constructors/destructors should not be wrapped.

## Template classes
* Every template instance needs to be wrapped.
* Template instances should be treated like regular classes.

## Return types
### Primitives

* By-value return types should be kept as-is.
  ```c++
  // C++
  namespace oly {
      OLY_API int32_t GetPrimitiveByValue();
  }

  // C
  OLY_C_API int32_t oly_GetPrimitiveByValue() {
      return oly::GetPrimitiveByValue();
  }
  ```

* Non-const pointer return types should be kept as-is.
  ```c++
  // C++
  namespace oly {
      OLY_API int32_t* GetPrimitiveByPointer();
  }

  // C
  OLY_C_API int32_t* oly_GetPrimitiveByPointer() {
      return oly::GetPrimitiveByPointer();
  }
  ```

* Const pointer return types should be returned by value.
  ```c++
  // C++
  namespace oly {
      OLY_API const int32_t* GetPrimitiveByConstPointer();
  }

  // C
  OLY_C_API int32_t oly_GetPrimitiveByConstPointer() {
      return *oly::GetPrimitiveByConstPointer();
  }
  ```

* Non-const reference return types should be returned as a pointer.
  ```c++
  // C++
  namespace oly {
      OLY_API int32_t& GetPrimitiveByReference();
  }

  // C
  OLY_C_API int32_t* oly_GetPrimitiveByReference() {
      return &oly::GetPrimitiveByReference();
  }
  ```

* Const reference return types should be returned by value.
  ```c++
  // C++
  namespace oly {
      OLY_API const int32_t& GetPrimitiveByConstReference();
  }

  // C
  OLY_C_API int32_t oly_GetPrimitiveByConstReference() {
      return oly::GetPrimitiveByConstReference();
  }
  ```

### Classes
* Classes are always returned as `NativePointer`.
* A copy should be made on the heap for classes returned by value, and `NativePointer.OwnsOwnData` should be `true`.
  ```c++
  // C++
  namespace oly {
      class ExampleClass;

      OLY_API ExampleClass GetClassByValue();
  }

  // C
  OLY_C_API NativePointer oly_GetClassByValue() {
      return NativePointer {
          OLY_NEW oly::ExampleClass(oly::GetClassByValue()),
          true
      };
  }
  ```

* Non-const pointers should be returned with `NativePointer.OwnsOwnData` set to `false`.
  ```c++
  // C++
  namespace oly {
      class ExampleClass;

      OLY_API ExampleClass* GetClassByPointer();
  }

  // C
  OLY_C_API NativePointer oly_GetClassByPointer() {
      return NativePointer {
          oly::GetClassByPointer(),
          false
      };
  }
  ```

* A copy should be made on the heap for classes returned by const pointer, and `NativePointer.OwnsOwnData` should be `true`.
  ```c++
  // C++
  namespace oly {
      class ExampleClass;

      OLY_API const ExampleClass* GetClassByConstPointer();
  }

  // C
  OLY_C_API NativePointer oly_GetClassByConstPointer() {
      return NativePointer {
          OLY_NEW oly::ExampleClass(*oly::GetClassByConstPointer()),
          true
      };
  }
  ```

* Non-const references should be returned by pointer with `NativePointer.OwnsOwnData` set to `false`.
  ```c++
  // C++
  namespace oly {
      class ExampleClass;

      OLY_API ExampleClass& GetClassByReference();
  }

  // C
  OLY_C_API NativePointer oly_GetClassByReference() {
      return NativePointer {
          &oly::GetClassByReference(),
          false
      };
  }
  ```

* A copy should be made on the heap for classes returned by const reference, and `NativePointer.OwnsOwnData` should be `true`.
  ```c++
  // C++
  namespace oly {
      class OLY_API ExampleClass {};

      OLY_API const ExampleClass& GetClassByConstReference();
  }

  // C
  OLY_C_API NativePointer oly_GetClassByConstReference() {
      return NativePointer {
          OLY_NEW oly::ExampleClass(oly::GetClassByConstReference()),
          true
      };
  }
  ```

### `oly_common::String`
* For Strings returned by value or by const-reference, a copy of the underlying C-string should be made on the heap and returned. The caller is responsible for freeing the memory allocated during the copy.
  ```c++
  // C++
  namespace oly {
      OLY_API oly_common::String GetStringByValue();
      OLY_API const oly_common::String& GetStringByConstReference();
  }

  // C
  OLY_C_API char* oly_GetStringByValue() {
      auto Value = oly::GetStringByValue();
      auto Buf = (char*)oly_memory::DllAlloc(Value.Length() + 1);
      std::memcpy(Buf, Value.c_str(), Value.Length());
      Buf[Value.Length()] = '\0';

      return Buf;
  }

  OLY_C_API NativePointer oly_GetStringByConstReference() {
      const auto& Value = oly::GetStringByConstReference();
      auto Buf = (char*)oly_memory::DllAlloc(Value.Length() + 1);
      std::memcpy(Buf, Value.c_str(), Value.Length());
      Buf[Value.Length()] = '\0';

      return Buf;
  }
  ```

* Returning Strings by pointer or non-const reference is not supported.

## Parameter types
### Primitives

* By-value parameter types should be kept as-is.
  ```c++
  // C++
  namespace oly {
      OLY_API void SetPrimitiveByValue(int32_t Value);
  }

  // C
  OLY_C_API void oly_SetPrimitiveByValue(int32_t Value) {
      oly::SetPrimitiveByValue(Value);
  }
  ```

* Non-const reference parameter types marked with `OLY_OUT` should be passed by pointer.
  ```c++
  // C++
  namespace oly {
      OLY_API void GetPrimitiveByOut(OLY_OUT int32_t& OutValue);
  }

  // C
  OLY_C_API void oly_GetPrimitiveByOut(int32_t* OutValue) {
      oly::GetPrimitiveByOut(&OutValue);
  }
  ```

* Non-const reference parameter types marked with `OLY_IN_OUT` should be passed by pointer.
  ```c++
  // C++
  namespace oly {
      OLY_API void SetPrimitiveByInGetByOut(OLY_IN_OUT int32_t& InOutValue);
  }

  // C
  OLY_C_API void SetPrimitiveByInGetByOut(int32_t* InOutValue) {
      oly::SetPrimitiveByInGetByOut(&InOutValue);
  }
  ```

* Pointer primitive types, const reference primitive types, and non-const primitive reference types not marked with `OLY_OUT` or `OLY_IN_OUT` are not supported as parameters.