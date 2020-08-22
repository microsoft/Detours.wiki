Slept
=====

More elaborate version of the [`simple`](SampleSimple) sample.
Demonstrates detouring both static and dynamic functions. Also
demonstrates how to capture program execution after DLL initialization
by detouring the programs entry point.

Source is located in the [/samples/slept](https://github.com/microsoft/Detours/tree/master/samples/slept/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourCodeFromPointer`](DetourCodeFromPointer),
[`DetourDetach`](DetourDetach),
[`DetourGetEntryPoint`](DetourGetEntryPoint),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
