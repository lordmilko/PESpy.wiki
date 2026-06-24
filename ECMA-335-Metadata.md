* [Introduction](#introduction)
* [C#](#c)
* [PowerShell](#powershell)

## Introduction

In order to support advanced features such as Just In Time compilation (JIT) and runtime reflection, .NET applications contain a large amount of embedded metadata that describes the types and members found in an application's code. The format of this metadata is described in the standard [ECMA 335: The Common Language Infrastructure](https://ecma-international.org/wp-content/uploads/ECMA-335_6th_edition_june_2012.pdf). This has given rise to this metadata being described as *ECMA 335 Metadata*.

Since the release of .NET Core, Microsoft has developed a package `System.Reflection.Metadata` which aims to provide a low level, ultra high performance interface for dealing with ECMA 335 metadata. An unfortunate consequence of its low level nature is it is completely impossible to see the entities a given metadata row describes in the debugger without first writing either a large amount of boilerplate code, or writing a wrapper library on top of `System.Reflection.Metadata` that exposes this data in a more user friendly way.

The following table lists the differences between how `System.Reflection.Metadata` and PESpy handle ECMA 335 Metadata

| System.Reflection.Metadata | PESpy
|----------------------------|-----------------------------------
| **Super high performance, everything is super optimized to workaround JIT quirks, etc. Everything is pay for play, structs are as small as they possibly can be** | Performance is sacrificed for the sake of convenience/conformance to PESpy's design goals. `StringIndex` types carry around a reference to the `StringHeap` for an improved debugger display, etc |
| Zero allocation metadata rows | Zero allocation metadata rows |
| Zero ergonomics. You can't see what any handle or metadata row represents in the debugger without writing a bunch of code first | **Super high ergonomics. The entire hierarchy of a type can be explored in all directions directly from within the debugger**  |
| Zero debugger displays | **Complex debugger displays, including complex signatures like type/method specs and custom attributes** |
| Strings cannot be used without forcing an allocation | **Strings can be peeked as a `FixedUtf16String` allocation free** |
| ECMA 335 internals (tables, coded indices, header types, etc) are abstracted away from you | **ECMA 335 internals are exposed to you. You will see the data exactly as it exists on disk** |
| An empty collection of elements is provided for metadata tables that weren't present | **Metadata tables that weren't present are listed as being `null`** |
| Collections cannot be index into | **Collections can be indexed into**
| Collections yield metadata handles | **Collections yield metadata rows** |
| **EnC is properly supported** | EnC is not yet tested/supported |
| Metadata tokens are extremely hard to work with | **Metadata tokens are very easy to work with** |