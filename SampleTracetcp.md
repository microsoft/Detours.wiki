Tracetcp
========

Traces activity through WinSock TCP APIs. Output from the trace is
logged to the [syelogd.exe](SampleSyelog) daemon.

Source is located in the [/samples/tracetcp](https://github.com/microsoft/Detours/tree/master/samples/cping/) directory.

Uses
----

[DetourAttach](DetourAttach),
[DetourDetach](DetourDetach),
[DetourTransactionBegin](DetourTransactionBegin),
[DetourTransactionCommit](DetourTransactionCommit),
[DetourUpdateThread](DetourUpdateThread).
