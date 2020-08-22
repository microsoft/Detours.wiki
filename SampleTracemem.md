Tracemem
========

Traces all calls to the Windows [`HeapAlloc`](https://docs.microsoft.com/en-us/windows/win32/api/heapapi/nf-heapapi-heapalloc)
API. Output from the trace is logged to the [syelogd.exe](SampleSyelog) daemon.

Source is located in the [/samples/tracemem](https://github.com/microsoft/Detours/tree/master/samples/tracemem/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourCreateProcessWithDllEx`](DetourCreateProcessWithDllEx),
[`DetourDetach`](DetourDetach),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
