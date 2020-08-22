Tracelnk
========

Traces all calls to the Windows dynamic linking APIs. Output from the
trace is logged to the [syelogd.exe](SampleSyelog) daemon.

Source is located in the [/samples/tracelnk](https://github.com/microsoft/Detours/tree/master/samples/tracelnk/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourDetach`](DetourDetach),
[`DetourEnumerateModules`](DetourEnumerateModules),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
