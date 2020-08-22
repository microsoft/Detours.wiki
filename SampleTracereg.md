Tracereg
========

Traces activity through the registry APIs. Output from the trace is
logged to the [syelogd.exe](SampleSyelog) daemon.

Source is located in the [/samples/tracereg](https://github.com/microsoft/Detours/tree/master/samples/tracereg/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourCreateProcessWithDllEx`](DetourCreateProcessWithDllEx),
[`DetourDetach`](DetourDetach),
[`DetourEnumerateModules`](DetourEnumerateModules),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
