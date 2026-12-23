**Monkeymoto.SafeFunctionPointers.Generator** may produce the following diagnostics when building your project.

Rule ID   | Category | Severity | Notes
----------|----------|----------|--------------------
MMSFP1000 | Usage    | Error    | [MMSFP1000_RequiresUnsafe](#MMSFP1000_RequiresUnsafe)
MMSFP1001 | Usage    | Error    | [MMSFP1001_NoFileLocalTypes](#MMSFP1001_NoFileLocalTypes)
MMSFP1002 | Usage    | Error    | [MMSFP1002_MustBePartial](#MMSFP1002_MustBePartial)
MMSFP1003 | Usage    | Error    | [MMSFP1003_MustNotHaveAnyFields](#MMSFP1003_MustNotHaveAnyFields)
MMSFP1004 | Usage    | Error    | [MMSFP1004_MustBeGenericIfNotAction](#MMSFP1004_MustBeGenericIfNotAction)
MMSFP1005 | Usage    | Error    | [MMSFP1005_CallConvManagedMustBeSingleCallConv](#MMSFP1005_CallConvManagedMustBeSingleCallConv)
MMSFP1006 | Usage    | Error    | [MMSFP1006_OnlyOneUnmanagedCallConv](#MMSFP1006_OnlyOneUnmanagedCallConv)
MMSFP1007 | Usage    | Warning  | [MMSFP1007_UnknownCallConv](#MMSFP1007_UnknownCallConv)

### MMSFP1000_RequiresUnsafe
**Title:** MMSFP1000: Function pointers require `/unsafe` compilation flag

**Description:** Function pointers require `/unsafe` compilation flag

Use of this source generator requires your assembly to be compiled with the [`/unsafe`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/language#allowunsafeblocks) compiler switch (`<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` tag in your project file). While the wrapper classes generated are designed to work *without* `unsafe` code, the assembly using this generator needs `unsafe` to be able to wrap the function pointers. You can then expose those types to *other* assemblies without requiring `/unsafe`.

### MMSFP1001_NoFileLocalTypes
**Title:** MMSFP1001: Target type must not be a file-local type

**Description:** Target type `T` must not be declared as or contained within a file-local type

Type `T` with the [SafeFunctionPointer](../blob/master/SafeFunctionPointerAttribute.cs) attribute must not be declared as a [`file`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/file)-local type, nor can it be contained within a file-local type. Source generators cannot emit new code into existing files, and cannot provide `partial` implementations for file-local types.

### MMSFP1002_MustBePartial
**Title:** MMSFP1002: Target type must be 'partial'

**Description:** Target type `T` and all containing types must be declared as 'partial' types

Type `T` with the [SafeFunctionPointer](../blob/master/SafeFunctionPointerAttribute.cs) attribute and all containing types (if `T` is a nested type) must be declared with the [`partial`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-type) keyword. This is required to generate the implementation of your wrapper type's methods and properties.

### MMSFP1003_MustNotHaveAnyFields
**Title:** MMSFP1003: Target type must not have any fields

**Description:** Target type `T` must not have any fields

Type `T` with the [SafeFunctionPointer](../blob/master/SafeFunctionPointerAttribute.cs) attribute must not be declared with any fields (including backing fields for auto-properties). This ensures that the generated wrapper is as close as possible to a raw function pointer.

### MMSFP1004_MustBeGenericIfNotAction
**Title:** MMSFP1004: Target type with `IsAction` set to `false` must be generic

**Description:** Target type `T` with `IsAction` set to `false` must be generic with return type as the last type argument

Type `T` with the [SafeFunctionPointer](../blob/master/SafeFunctionPointerAttribute.cs) attribute must be a generic type when `IsAction` is set to `false` to supply the function pointer's return type. Like [Func&lt;TResult&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-1) (et al.), the last generic type argument will be interpreted as the function pointer's return type. This is also how raw function pointers (`delegate*`s) interpret type arguments.

### MMSFP1005_CallConvManagedMustBeSingleCallConv
**Title:** MMSFP1005: `CallConvManaged` is not supported with unmanaged calling conventions

**Description:** `CallConvManaged` is not supported with unmanaged calling conventions

When specifying the [CallConvManaged](../blob/master/CallConvManaged.cs) calling convention, you must not specify any other calling convention. This special calling convention is only used to disambiguate the managed calling convention (`delegate* managed`) from the system-default unmanaged calling convention (`delegate* unmanaged`). It cannot be combined with any other calling convention.

### MMSFP1006_OnlyOneUnmanagedCallConv
**Title:** MMSFP1006: Only one unmanaged calling convention is allowed

**Description:** Only one of `Cdecl`, `Fastcall`, `Stdcall`, `Swift`, or `Thiscall` unmanaged calling conventions is allowed

When specifying an unmanaged calling convention, only one of [Cdecl](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.callconvcdecl), [Fastcall](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.callconvfastcall), [Stdcall](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.callconvstdcall), [Swift](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.callconvswift), or [Thiscall](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.callconvthiscall) is allowed. These calling conventions are mutually exclusive. Modifiers such as [SuppressGCTransition](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.callconvsuppressgctransition) are still allowed.

### MMSFP1007_UnknownCallConv
**Title:** MMSFP1006: Unknown calling convention will be discarded

**Description:** Unknown calling convention `T` will be discarded

The specified calling convention `T` is not recognized and will be discarded. [Officially](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/calling-conventions), function pointers only support calling convention classes that are defined in the `System.Runtime.CompilerServices` namespace. If new calling conventions are added to that namespace, they can be [polyfilled](https://en.wikipedia.org/wiki/Polyfill_(programming)) (see [Polyfill/CallConvSwift](../blob/master/Polyfill/CallConvSwift.cs) as an example).

Because new calling conventions (or more likely, modifiers) may be added to `System.Runtime.CompilerServices` in the future, unknown types specified in `CallConvs` will be discarded. This diagnostic is only a warning, not an error.