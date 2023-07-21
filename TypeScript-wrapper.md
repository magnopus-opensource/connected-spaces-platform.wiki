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