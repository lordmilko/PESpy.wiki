* [Introduction](#introduction)
* [C#](#c)
* [PowerShell](#powershell)

## Introduction

In Visual Studio 97 SP3 (Visual C++ 5.0) began secretly emitting "product information" in their `*.obj` files, which would automatically be incorporated into the resulting `*.exe` in an area between the DOS Stub and `IMAGE_NT_HEADERS` entity. Since the existence of this information has never been officially documented by Microsoft, it has become colloquially referred to as "Rich Header" information.

Rich Header information manifests itself as symbol named `@comp.id` (`symProdIdentName`) in an `*.obj` file's Coff Symbol Table. Each identifier consists of two components: a build ID and a `PRODID`

```
comp.id: 0xB1FE8
PRODID : 0xB (11) -> PRODID.prodidUtc12_CPP
BuildId: 0x1FE8 (8168)
```

Using just these two values, it is possible to extrapolate a wide variety of information using lookup tables. `prodidUtc12_CPP` tells us

* The file was compiled with [Universal Tuple Compiler](https://devblogs.microsoft.com/cppblog/optimizing-c-code-overview/) 12.0; that is to say, `c2.dll` 12.0
* `c2.dll` 12.0 was part of Visual Studio 6.0 (1998)
* The programming language was C++, specifically Visual C++ 6.0

Using the BuildId (8168), we can then lookup the specific details of the product that that ID was associated with, which tells us that it was Visual Studio 6.0 RTM. There is no easy list of build IDs provided to Microsoft; you have to painstakingly enumerate these IDs yourself. While there are many Rich Header lists available on GitHub, the most overwhelmingly comprehensive list of product versions can be found in the Russian PE analysis program *PEAnatomist*. This data has been used as a starting point for PESpy's version lookups, and has been extended with additional versions I've discovered as I've collected old Visual C++ artifacts for the purposes of testing PESpy.

When your object files are linked together, the various `@comp.id` entries from each object file will be grouped together and encrypted inside of your PE File. Initially, there was no way to prevent the linker from embedding, however in later versions of `link.exe` secret `/emittoolversioninfo:no` switch was added to instruct the linker to ignore these `@comp.id` symbols

## C#

The Rich Header of a `PEFile` can be accessed via the `RichHeader` property

```c#
using var peFile = PEFile.FromFile("C:\\Windows\\system32\\ntdll.dll");

RichHeader? richHeader = peFile.RichHeader;

if (richHeader != null)
{
    foreach (ProdItem prodItem in richHeader.Items)
    {
        Console.WriteLine(prodItem);
    }
}
```

PESpy's managed equivalent of the native `PRODITEM` type is `ProdItem`. Whereas the native `PRODITEM` merely stores the unified "product ID", `ProdItem` deconstructs this value to its constituent `PRODID` Build ID for you. The actual interpretation of these values is then provided via the `ProductInfo` property.

```c#
ProdItem prodItem = ...

ProductInfo? productInfo = prodItem.ProductInfo;

if (productInfo != null)
{
    Console.WriteLine(productInfo.Value.LanguageKind);
}
```

`ProductInfo` provides many useful pieces of information, including

* The name of the producing toolset (i.e. MASM, Visual Studio 2013, etc)
* The build and release type of that tool (i.e. whether it was RTM, SP3, etc)
* The languages the tool is used for
* Which tool was used (i.e. C2, LINK, MASM, etc)
* Any other flags unique to the particular tool in use

## PowerShell

**Note: This section describes functionality that is only present in PESpy 0.1.1+**

The Rich Header items of a PE File can be enumerated via the `Get-RichHeader` cmdlet

```powershell
C:\> Get-RichHeader -Path kernel32.dll

ProdId                 BuildId   CompID Count ProductInfo
------                 -------   ------ ----- -----------
prodidImplib1400         30795 16873547     4 Import 14.30.30795, VS 2022 17.0 PSDK
prodidImplib900          30729  9664521   203 Import 9.0.30729, VS 2008 9.0 SP1
prodidImport0                0    65536  1341 Import (No Version)
prodidUtc1900_C          30795 17070155    10 C, C2 19.30.30795, VS 2022 17.0 PSDK
prodidExport1400         30795 16808011     1 Export 14.30.30795, VS 2022 17.0 PSDK
prodidMasm1400           30795 17004619     5 ASM, MASM 14.30.30795, VS 2022 17.0 PSDK
prodidUtc1900_POGO_O_C   30795 17659979   208 C, C2, POGO_O 19.30.30795, VS 2022 17.0 PSDK
prodidCvtres1400         30795 16742475     1 CVTRES 14.30.30795, VS 2022 17.0 PSDK
prodidLinker1400         30795 16939083     1 LINK 14.30.30795, VS 2022 17.0 PSDK
```