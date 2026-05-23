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
IMAGE_SECTION_HEADER .data
IMAGE_SECTION_HEADER .pdata
IMAGE_SECTION_HEADER .didat
IMAGE_SECTION_HEADER .rsrc
IMAGE_SECTION_HEADER .reloc
[Padding] Bytes (3320)

# Sections
.text (516 KB)
.rdata (220 KB)
.data (4 KB)
.pdata (24 KB)
.didat (4 KB)
.rsrc (4 KB)
.reloc (4 KB)
Overlay (16.41 KB)
```

A PE File begins with an `IMAGE_DOS_HEADER`, which then points to an `IMAGE_NT_HEADERS` structure that describes the key pieces of information that pertain to the PE file. This structure is then followed by a series of `IMAGE_SECTION_HEADER` headers. In between the `IMAGE_DOS_HEADER` and `IMAGE_NT_HEADERS` are the DOS Stub (a small program that will run and show an error message should you try and execute this program under DOS) and the [[Rich Header]] which provides information about the compiler toolchain that was used to produce the executable.

Following these headers are the sections containing the actual code and data of the program. Not all sections may actually be loaded into memory when the program runs. **There is no standard format for what sections may exist in an executable**. Having said that, there are several section names that are commonly seen. The following table lists these sections and what you can expect to find in them