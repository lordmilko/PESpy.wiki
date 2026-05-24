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
0xC124-0xC133 | [Data] Bytes (16)                                     | 0xC0EC-0xC133 | [Data] Bytes (72)
0xC134-0xCD28 | Strings (184)                                         | {0xC134-0xCD28 | Strings (184)
```
All of the data surrounding the Debug Table Directory is still the same...but the number of unknown bytes after the end of the Debug Table Directory has now increased! Essentially, `SplitSymbols` has simply monkey patched the `IMAGE_OPTIONAL_DATA.DataDirectory[IMAGE_DIRECTORY_ENTRY_DEBUG].Size` to reflect the reduced size. The fact that these entries have been stripped is reflected in the `IMAGE_FILE_HEADER.Characteristics` field via the `IMAGE_FILE_DEBUG_STRIPPED` flag