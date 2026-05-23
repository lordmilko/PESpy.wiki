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