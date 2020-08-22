Traceser
========

Traces activity through the serial ports (com1 or com2). Output from the
trace is logged to the [syelogd.exe](SampleSyelog) daemon.

Source is located in the [/samples/traceser](https://github.com/microsoft/Detours/tree/master/samples/traceser/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourCreateProcessWithDllEx`](DetourCreateProcessWithDllEx),
[`DetourDetach`](DetourDetach),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
