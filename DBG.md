* [Introduction](#introduction)
* [C#](#c)
* [PowerShell](#powershell)

## Introduction

In PE Files, information that may be of use to debuggers can be found in the Debug Table Directory. However, this data can sometimes to take up a lot of space, inflating the size of the PE File. To deal with this, older versions of MSVC contained a facility to "split" a PE File in two; all of the debug information is moved to a separate `*.dbg` file, and the PE File is patched and to point to this `*.dbg` file and then *truncated*, thereby saving space.

There are three mechanisms through which `*.dbg` files can be created

* `REBASE.EXE`
* `SYMSPLIT.EXE`
* `imagehlp!SplitSymbols`

`REBASE.EXE` and `SYMSPLIT.EXE` are essentially lightweight wrappers around the `imagehlp!SplitSymbols` function (as well as `imagehlp!ReBaseImage` function, in the case of `REBASE.EXE`). In modern versions of Windows, `imagehlp!SplitSymbols` more or less seemed to be stubbed out and no longer functions the way it used to.

To understand the effect of splitting, consider the [pre-split](https://github.com/lordmilko/PESpy/tree/master/samples/VC/vc60%20(1998)/CoffAndPdbSymbols_PreSplit) and [post-split](https://github.com/lordmilko/PESpy/tree/master/samples/VC/vc60%20(1998)/CoffAndPdbSymbols_PostSplit) samples included with PESpy. The contents of these files can be easily visualized as follows

```c#
var base = "C:\\PESpy\\samples\\VC\\vc60 (1998)\\CoffAndPdbSymbols_";

var pre = PEFile.FromFile(base + "PreSplit\\TestApp.exe").GetView();
var post = PEFile.FromFile(base + "PostSplit\\TestApp.exe").GetView();
```
```
# Pre                                | # Post
0x0-0xFFF      | Header              | 0x0-0xFFF | Header
0x1000-0xBFFF  | .text (44 KB)       | 0x1000-0xBFFF | .text (44 KB)
0xC000-0xDFFF  | .rdata (8 KB)       | 0xC000-0xDFFF | .rdata (8 KB)
0xE000-0xEFFF  | .data (4 KB)        | 0xE000-0xEFFF | .data (4 KB)
0xF000-0x17065 | Overlay (32.1 KB)   | 0xF000-0xF10F | Overlay (272 B)
```

For the most part, these look the same, however there is one big difference: the overlay has been massively reduced!

Comparing the overlays of these two files, we see the following

```
# Pre                                       | # Post
0xF000-0xF01F   | IMAGE_COFF_SYMBOLS_HEADER | 0xF000-0xF017 | IMAGE_DEBUG_MISC
0xF020-0x16EFD  | Coff Symbol Table         | 0xF018-0xF01D | "p.exe\0"
0x16EFE-0x16EFF | [Padding] Bytes (2)       | 0xF01E-0xF10F | [Padding] Bytes (242)
0x16F00-0x16F1D | IMAGE_DEBUG_MISC          |
0x16F1E-0x1700F | [Padding] Bytes (242)     |
0x17010-0x17065 | NB10I                     |
```

In the original file, there were three `IMAGE_DEBUG_DIRECTORY` entries: `IMAGE_DEBUG_TYPE_COFF`, `IMAGE_DEBUG_TYPE_CODEVIEW` and `IMAGE_DEBUG_TYPE_MISC`.

The `IMAGE_DEBUG_TYPE_MISC` entry is special in that it serves dual purposes. By default, the `IMAGE_DEBUG_MISC` entry that the debug directory points to contains the name of the EXE (hence the constant `IMAGE_DEBUG_MISC_EXENAME`)

```
0x16F0C-0x16F1D | Data = "Debug/TestApp.exe\0"
```

however, during splitting this name is overwritten with the name of the `*.dbg` file, in this case `TestApp.dbg`. The data pointed to by the other debug directories is then removed, leaving us with just the `IMAGE_DEBUG_MISC` entity and the stray bytes of the original filename that weren't overwritten.

If we take a look inside the `.rdata` section, we see the following

```
# Pre                                                                 | # Post
0xC000-0xC0C3 | [Directory] ImportAddressTableDirectory (1)           | 0xC000-0xC0C3 | [Directory] ImportAddressTableDirectory (1)
0xC0C4-0xC0CF | [Padding] Bytes (12)                                  | 0xC0C4-0xC0CF | [Padding] Bytes (12)
0xC0D0-0xC123 | [Directory] DebugTableDirectory (3)                   | 0xC0D0-0xC0EB | [Directory] DebugTableDirectory (1)
    0xC0D0-0xC0EB | IMAGE_DEBUG_DIRECTORY (IMAGE_DEBUG_TYPE_COFF)     |     0xC0D0-0xC0EB | IMAGE_DEBUG_DIRECTORY (IMAGE_DEBUG_TYPE_MISC)
    0xC0EC-0xC107 | IMAGE_DEBUG_DIRECTORY (IMAGE_DEBUG_TYPE_MISC)     |
    0xC108-0xC123 | IMAGE_DEBUG_DIRECTORY (IMAGE_DEBUG_TYPE_CODEVIEW) |
0xC124-0xC133 | [Data] Bytes (16)                                     | 0xC0EC-0xC133  | [Data] Bytes (72)
0xC134-0xCD28 | Strings (184)                                         | {0xC134-0xCD28 | Strings (184)
```
All of the data surrounding the Debug Table Directory is still the same...but the number of unknown bytes after the end of the Debug Table Directory has now increased! Essentially, `SplitSymbols` has simply monkey patched the `IMAGE_OPTIONAL_DATA.DataDirectory[IMAGE_DIRECTORY_ENTRY_DEBUG].Size` to reflect the reduced size. The fact that these entries have been stripped is reflected in the `IMAGE_FILE_HEADER.Characteristics` field via the `IMAGE_FILE_DEBUG_STRIPPED` flag.

Taking a look inside the resulting `*.dbg` file, we see the following

```
0x0-0x2F      | IMAGE_SEPARATE_DEBUG_HEADER
0x30-0x57     | IMAGE_SECTION_HEADER .text
0x58-0x7F     | IMAGE_SECTION_HEADER .rdata
0x80-0xA7     | IMAGE_SECTION_HEADER .data
0xA8-0xC3     | IMAGE_DEBUG_DIRECTORY (IMAGE_DEBUG_TYPE_COFF)
0xC4-0xDF     | IMAGE_DEBUG_DIRECTORY (IMAGE_DEBUG_TYPE_MISC)
0xE0-0xFB     | IMAGE_DEBUG_DIRECTORY (IMAGE_DEBUG_TYPE_CODEVIEW)
0xFC-0xFF     | [Padding] Bytes (4)
0x100-0x11F   | IMAGE_COFF_SYMBOLS_HEADER
0x120-0x7FFD  | Coff Symbol Table
0x7FFE-0x7FFF | [Padding] Bytes (2)
0x8000-0x801D | IMAGE_DEBUG_MISC
0x801E-0x810F | [Padding] Bytes (242)
0x8110-0x812B | NB10I
```

This tells us a lot about the format of a `*.dbg` file

* The file begins with an `IMAGE_SEPARATE_DEBUG_HEADER`, which is an amalgamation of the key pieces of information found in the `IMAGE_FILE_HEADER` and `IMAGE_OPTIONAL_HEADER`
* An `IMAGE_SECTION_HEADER` is then listed for each section in the original PE File
* If there were any exports in the original PE File, these would also be listed
* Finally followed by all of the various entities that existed in the original overlay

There is an implicit assumption here that *debug data will be in the overlay*. This may have been guaranteed in older versions of MSVC, but these days debug data can be found just about anywhere, which isn't really a problem thanks to the fact that `*.dbg` files are no longer produced.

## C#

`*.dbg` files can be opened via the `DBGFile.FromFile` method. From here, the entire contents of the file are exposed via the `DebugHeader`, `SectionHeaders`, `ExportedNames` and `DebugTable` properties. The following snippet shows how to open a `*.dbg` file and print

```c#
using static PESpy.IMAGE_DEBUG_TYPE;

using var dbgFile = DBGFile.FromFile("C:\\TestApp.dbg");

ImageDebugDirectory[]? debugTable = dbgFile.DebugTable;

if (debugTable != null)
{
    foreach (ImageDebugDirectory entry in debugTable)
    {
        if (entry.Type == IMAGE_DEBUG_TYPE_CODEVIEW)
        {
             * There are several types of CodeView data that may be present in a debug directory;
             * The ICodeViewData interface can be used to gain access to the CodeView Signature that
             * will tell you what type of data we're dealing with, but if you're dealing with a *.dbg file,
              * odds are it's got a NB10 entry pointing to a PDB file */
            var rdsi = (NB10I) entry.Data;
            Console.WriteLine(rsdsi.Path);
        }
    }
}
```