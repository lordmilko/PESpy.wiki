### Contents

* [Introduction](#introduction)
* [C#](#c)
    * [Opening PE Files](#opening-pe-files)
    * [Working With Headers](#working-with-headers)
    * [File Overviews](#file-overviews)
* [PowerShell](#powershell)
    * [Opening PE Files](#opening-pe-files-1)
    * [Working With Headers](#working-with-headers-1)
    * [Finding PE Files](#finding-pe-files)
    * [File Overviews](#file-overviews-1)

## Introduction

Portable Executable (PE) files contain 32-bit or 64-bit code, and are the *de facto* format for representing programs in all modern versions of Windows. PE files were first introduced in 1993 as part of Windows NT 3.1, replacing the older 16-bit [[NE]] file format. The following illustration gives an idea as to what a PE File looks like (taken from `kernel32.dll` on Windows 11)

```powershell
# Header
IMAGE_DOS_HEADER
[DosStub] Bytes (13)
"!This program cannot be run in DOS mode.$\0"
[Padding] Bytes (6)
Rich Header
[Padding] Bytes (8)
IMAGE_NT_HEADERS
IMAGE_SECTION_HEADER .text
IMAGE_SECTION_HEADER .rdata
...
[Padding] Bytes (3320)

# Sections
.text (516 KB)
.rdata (220 KB)
...
Overlay (16.41 KB)
```

A PE File begins with an `IMAGE_DOS_HEADER`, which then points to an `IMAGE_NT_HEADERS` structure that describes the key pieces of information that pertain to the PE file. This structure is then followed by a series of `IMAGE_SECTION_HEADER` headers. In between the `IMAGE_DOS_HEADER` and `IMAGE_NT_HEADERS` are the DOS Stub (a small program that will run and show an error message should you try and execute this program under DOS) and the [[Rich Header]] which provides information about the compiler toolchain that was used to produce the executable.

Following these headers are the sections containing the actual code and data of the program. Scattered across these sections are various *directories*, which represent special data regions containing key pieces of information about the PE File. Not all sections may actually be loaded into memory when the program runs. **There is no standard format for what sections may exist in an executable**. Having said that, there are several section names that are commonly seen. The following table lists these sections and what you can expect to find in them

| Section | Description                                           |
|---------|-------------------------------------------------------|
| .text   | The executable code of the program. Sometimes also contains various data structures
| .rdata  | Read-only data that was emitted by the compiler. Most of the entities that PESpy provides access to tend to appear in here
| .data   | Data that the executable may need to modify at runtime
| .pdata  | The contents of the Exception Table Directory, consisting of a series of `RUNTIME_FUNCTION` entities whose exact format depends on the PE File's target architecture
| .didat  | The `IMAGE_THUNK_DATA` entities of the Delay Load Import Address Table
| .rsrc   | The Resource Table Directory, which in turn contains the various resources embedded within the PE File
| .reloc  | The Base Relocation Table Directory, containing `IMAGE_BASE_RELOCATION` entries
| Overlay | Data that exists after the last section explicitly listed in the file. The data in this section is not considered part of the program and won't be loaded into memory when the program runs. Commonly contains `WIN_CERTIFICATE` entries (i.e. certificates) and OMF CodeView data

## C#

### Opening Files

Files on disk can be opened via the `PEFile.FromFile` method

```c#
using var peFile = PEFile.FromFile("C:\\Windows\\system32\\ntdll.dll");
```

You can open a file in a remote process via the `PEFile.FromProcess` method.

```c#
using var peFile = PEFile.FromProcess(processId: 1001, moduleName: "ntdll");
```

Unless you specifically need to read something out of the memory of the process (such as the Import Address Table), it is more efficient to use `PEFile.FromFile`, as this allows memory mapping the file straight from disk. `PEFile.FromProcess` only supports live processes running on Windows. If you need to read a `PEFile` out of a custom data source, you can do so using either `PEFile.FromStream` (which takes a `Stream` or `PEFile.FromMemory` (which takes a custom `IMemoryAccessor`

If you have the `SymStoreKey` that encapsulates the symbol server index of a given PE File, you can pass this to the `PEFile.FromKey` method which will helpfully attempt to locate and open the file for you from your symbol path.

```c#
var key = new SymStoreKey("coreclr.pdb/75099299D3D948A68B594FC4439DFA521/coreclr.pdb");
using var peFile = PEFile.FromKey(key);
```

`PEFile.FromFile` also supports directly opening compressed files that you may find on Windows installation media (`*.dl_` files, etc). PESpy currently only supports opening *SZDD* compressed files. *KWAJ* files are not yet supported. For information on opening files contained in ISOs, please see [[Detector]].

### Working With Headers

PESpy's philosophy is to show you the truth of what data structures are contained within a file, and not hide anything from you. If you're reading this article, you've likely had to do some basic PE File parsing yourself previously; you're probably well acquainted with what an [IMAGE_OPTIONAL_HEADER](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-image_optional_header32) is. But I bet you have no idea what a [PEHeader](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.portableexecutable.peheader) entails. Is it an amalgamation of one or more entities? Which properties does it have? ...which properties does it *not* have? To understand what this abstraction exactly *is*, you now need to reverse engineer it to see how it relates to the mental model you already have.

PESpy relentlessly tries to show you the native representation of entities wherever possible. A native entity like `IMAGE_OPTIONAL_HEADER` is modelled as a nicely named managed entity: `ImageOptionalHeader`. The fields of structs should ideally exactly match their native counterparts, however in extreme examples where fields are outrageously obtuse (try and guess what `mpspnpnSt` means) has this rule been broken; in these scenarios however the XmlDocs make clear what the original struct name is.

```c#
ImageDosHeader dosHeader = peFile.DosHeader;
ImageSectionHeader[] sectionHeaders = peFile.SectionHeaders;

/* Since there isn't really anything of interest on the peFile.NtHeaders entity directly,
 * for convenience PESpy provides forwarder properties to get at the IMAGE_NT_HEADERS.FileHeader
 * and IMAGE_NT_HEADERS.OptionalHeader directly */
ImageFileHeader fileHeader = peFile.FileHeader;
ImageOptionalHeader optionalHeader = peFile.OptionalHeader;
```

The two most common pieces of information you will likely need to pull from a PE File are the `ImageBase` and `SizeOfImage`.

```c#
var imageBase = peFile.OptionalHeader.ImageBase;
var sizeOfImage = peFile.OptionalHeader.SizeOfImage;
```

Most entities in PESpy are lazy; they store a pointer internally and will try and avoid computing complex members until those members are explicitly requested for.

### File Overviews

A lot of useful identifying information can be found spread all over a PE File. PESpy allows you to get a high level overview of the key identifying characteristics of a PE File via the `PEFileOverview` class.

```c#
var overview = new PEFileOverview(peFile, peFile.GetSymbolAccessor());
```

Key information that the overview contains includes

* File Architecture
* Subsystem
* Image, Subsystem and OS versions
* Linker Version (from both IMAGE_OPTIONAL_HEADER and Rich Header)
* Compiler Backends, Languages and Toolset Versions (from Rich Headers)
* Entry Point (either native or managed, and includes symbol name)
* .NET TargetFrameworkAttribute
* .NET DebuggableAttribute
* NativeAOT header versions
* Whether we're an AppHost  and/or a Single File App
* Whether we're managed/NGEN/R2R and the versions of these associated headers if we are
* CodeView/symbol information
* .NET Platform Target; (whether it's AnyCPU, 32-bit preferred, etc)

To begin pulling interesting data structures from a PE File, see [Exports](0.-Export-Table)

## PowerShell

### Opening PE Files

Files can be opened via the `Get-PEFile` cmdlet

```powershell
Get-PEFile C:\Windows\\system32\\ntdll.dll
```

You don't need to specify a full path to `Get-PEFile`. As long as the file exists on the `PATH`, `Get-PEFile` will be able to open it

```powershell
Get-PEFile powershell.exe
```

`Get-PEFile` can be combined with the `Get-ChildItem` cmdlet to open all files in a given directory

```powershell
gci . | Get-PEFile
```

When interacting with PE Files in PowerShell, it's common that you might repeat the same basic commands multiple times, making minor adjustments to get the exact query you're after. To deal with this, `Get-PEFile` stores a weak reference between the file path you specified and the file that it opened. Attempting to "open" the same file multiple times will reuse the existing open file. The file will be closed when it is GC'd and you are not holding any remaining references to it or any of its associated entities.

If you have the symbol server index of a given PE File, you instead can specify this to the `-Index` parameter

```powershell
Get-PEFile -Index "coreclr.pdb/75099299D3D948A68B594FC4439DFA521/coreclr.pdb"
```

PESpy will automatically attempt to locate the file with the specified index on your symbol server, downloading it from `msdl.microsoft.com` if necessary.

All files matching a specified wildcard expression in a remote process can be read by specifying the `-ProcessId` parameter

```powershell
C:\> Get-PEFile -ProcessId 1001 *ntdll*
```

### Working With Headers

`Get-PEFile` returns a `PEFile` object. As such, its usage is identical to the C# API described above

```powershell
C:\> $peFile = Get-PEFile C:\Windows\\system32\\ntdll.dll
C:\> $peFile.OptionalHeader.SizeOfImage

2191360
```

### Finding PE Files

Suppose you want to find a particular PE File that has a certain entity value within it. While you *could* potentially do this with `Get-PEFile`, this will result in opening a lot of files that won't automatically close. A much faster option is to leverage the `Find-PEFile` cmdlet. Given a directory and a `ScriptBlock`, `Find-PEFile` will automatically locate all PE Files for which the expression holds true

```c#
# Find all PE Files under system32 that contain an IMAGE_DEBUG_DIRECTORY entry of type IMAGE_DEBUG_TYPE_EX_DLLCHARACTERISTICS

C:\> Find-PEFile C:\Windows\systgem32 { $_.DebugTable | where Type -eq "IMAGE_DEBUG_TYPE_EX_DLLCHARACTERISTICS" }
```

### File Overviews

A high level overview of the key identifying characteristics of a PE File can be retrieved by invoking `Get-PEFile` with the optional `-Overview` parameter. A snippet of some of the information that this command emits is as follows

```powershell
C:\> Get-PEFile C:\Windows\system32\WindowsPowerShell\v1.0\powershell.exe -Overview

FileKind                   : PE
Is64Bit                    : True
Machine                    : IMAGE_FILE_MACHINE_AMD64
Subsystem                  : IMAGE_SUBSYSTEM_WINDOWS_CUI
EntryPoint                 : wmainCRTStartup (0x4EB0)
ImageVersion               : 10.0
LinkerVersion              : Visual Studio 2022 (17.0) (14.30)
RichLinkerVersion          : LINK 14.30.30795
RichLinkerProdID           : prodidLinker1400
SubsystemVersion           : Windows 10 (10.00)
OSVersion                  : Windows 10 (10.00)
RichCompilerBackend        : {C2 19.30.30795, C2 (POGO_O) 19.30.30795}
RichLanguage               : {ASM, C, CPP}
RichToolsetVersion         : {VS 2008 9.0 RTM, VS 2008 9.0 SP1, VS 2022 17.0 PSDK}
PDBFile                    : {powershell.pdb}
CodeViewSig                : RSDS
DBGFile                    :
LocalSymbolFile            : c:\symbols\powershell.pdb\3B78977641C4519FC9B0A324126827751\powershell.pdb
HasEmbeddedPortablePDB     : False
HasEmbeddedCoffSymbols     : False
HasEmbeddedCodeViewSymbols : False
IsReproducible             : True
...
```

To begin pulling interesting data structures from a PE File, see [Exports](0.-Export-Table)