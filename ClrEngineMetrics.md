* [Introduction](#introduction)
* [C#](#c)
* [PowerShell](#powershell)

## Introduction

In .NET Framework, when you want to debug a managed application you can easily do so by executing the following steps

1. Call `mscoree!CLRCreateInstance` to get an `ICLRMetaHost`
2. Call `ICLRMetaHost.GetRuntime` to get an `ICLRRuntimeInfo`
3. Call `ICLRRuntimeInfo.GetRuntime` to get an `ICorDebug`
4. Call `ICorDebug.CreateProcess` to launch your process under the debugger

This all works because there is a global DLL `mscoree.dll` that is able to dispatch to the desired `mscoreei.dll` to create your `ICorDebug` interface before the process has even started.

However, in .NET Core it's a completely different story. There is no global DLL for you to talk to; we have no idea which `mscordbi` we're supposed to be using. In fact .NET Core process doesn't even know where its runtime is until `hostfxr` locates it during startup. As such, in order to debug .NET Core programs, a strategy is needed to facilitate a *delayed attach*, wherein the process will continue to startup normally, but then as soon as `coreclr.dll` is loaded, the debugger be notified and given an opportunity to attach to the process. And central to this process is the `CLR_ENGINE_METRICS` entity.

1. Your debugger launches the target process with flag `CREATE_SUSPENDED`, allowing you to get the PID of the process without it running away from you
2. Your debugger then calls `dbgshim!GetStartupNotificationEvent`. This creates a global *TelestoStartupEvent* that includes the debuggee's PID in it
3. Your debugger calls `ResumeProcess`, and allowing the process to locate `coreclr` and continue loading
4. Inside, of `coreclr`, `debugger.cpp!DebuggerStartUp::NotifyDebuggerOfStartup()` calls into `debugger.cpp!OpenStartupNotificationEvent`, sees that the debugger is waiting on this event, and returns it to the caller
5. Back in `DebuggerStartUp::NotifyDebuggerOfStartup`, the *TelstoStartupEvent* is signalled, and coreclr begins waiting on a global event `g_hContinueStartupEvent`
6. The address of `g_hContinueStartupEvent` is stored in a global value `g_CLREngineMetrics` which is always exported at ordinal 2 by `coreclr.dll`. Back in your debugger, the way you gain access to this is typically by calling `dbgshim!EnumerateCLRs`, which will enumerate the CLRs in the target process, retrieve the `CLR_ENGINE_METRICS` for you, and return the `g_hContinueStartupEvent` to you as part of a list of "runtimes" that have been discovered
7. Your debugger would then call `dbgshim!CreateVersionStringFromModule` followed by `dbgshim!CreateDebuggingInterfaceFromVersion3` to locate and load the `mscordbi` that corresponds with the loaded `coreclr`
8. After setting up your `ICorDebug` and calling `ICorDebug.DebugActiveProcess`, you're finally free to call `SetEvent` on the `g_hContinueStartupEvent` that was provided to you. This causes `debugger.cpp!DebuggerStartUp::NotifyDebuggerOfStartup()` to return, and the debuggee to continue launching
9. Finally, you call `dbgshim!CloseCLREnumeration` to dispose of all of the memory that `dbgshim!EnumerateCLRs` allocated to provide you with its list of runtimes

If you're planning to leverage `dbgshim`, you don't need to concern yourself with `CLR_ENGINE_METRICS`. However, if you're thinking of replacing `dbgshim.dll` with your own custom component, you can easily do so using PESpy

## C#

If a given PE File represents either a `coreclr` or a Single File App, you can retrieve the associated `CLR_ENGINE_METRICS` via the `ClrEngineMetrics` property

```c#
using var peFile = PEFile.FromFile("C:\\Program Files\\PowerShell\\7\\coreclr.dll");

ClrEngineMetrics? clrEngineMetrics = peFile.ClrEngineMetrics;

if (clrEngineMetrics != null)
    Console.WriteLine($"ContinueStartupEvent: 0x{clrEngineMetrics.ContinueStartupEvent:X}");
```

## PowerShell

PESpy does not provided a dedicated cmdlet for retrieving `CLR_ENGINE_METRICS`. Rather, these can be retrieved directly from a `PEFile` instance

```powershell
C:\> $peFile = Get-PEFile "C:\Program Files\PowerShell\7\coreclr.dll"
C:\> $peFile.ClrEngineMetrics.ContinueStartupEvent.ToString("X")

180484528
```