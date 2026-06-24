* [Introduction](#introduction)
* [C#](#c)
* [PowerShell](#powershell)

## Introduction

In order to support advanced features such as Just In Time compilation (JIT) and runtime reflection, .NET applications contain a large amount of embedded metadata that describes the types and members found in an application's code. The format of this metadata is described in the standard [ECMA 335: The Common Language Infrastructure](https://ecma-international.org/wp-content/uploads/ECMA-335_6th_edition_june_2012.pdf). This has given rise to this metadata being described as *ECMA 335 Metadata*.

Since the release of .NET Core, Microsoft has developed a package `System.Reflection.Metadata` which aims to provide a low level, ultra high performance interface for dealing with ECMA 335 metadata. An unfortunate consequence of its low level nature is it is completely impossible to see the entities a given metadata row describes in the debugger without first writing either a large amount of boilerplate code, or writing a wrapper library on top of `System.Reflection.Metadata that exposes this data in a more user friendly way.