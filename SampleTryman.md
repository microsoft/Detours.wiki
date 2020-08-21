Traceapi
========

Demonstration of using helper processes to hook both 32-bit and 64-bit
target processes.

Source is located in the [/samples/tryman](https://github.com/microsoft/Detours/tree/master/samples/tryman/) directory.

Uses
----

[DetourAttach](DetourAttach),
[DetourCreateProcessWithDllEx](DetourCreateProcessWithDllEx),
[DetourDetach](DetourDetach),
[DetourFinishHelperProcess](DetourFinishHelperProcess),
[DetourIsHelperProcess](DetourIsHelperProcess),
[DetourRestoreAfterWith](DetourRestoreAfterWith),
[DetourTransactionBegin](DetourTransactionBegin),
[DetourTransactionCommit](DetourTransactionCommit),
[DetourUpdateThread](DetourUpdateThread).
