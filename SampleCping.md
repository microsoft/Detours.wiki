Cping
=====

Detours multiple functions in the DCOM/RPC stack to measure the overhead
of sending DCOM messages.


Source is located in the [/samples/cping](https://github.com/microsoft/Detours/tree/master/samples/cping/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourFindFunction`](DetourFindFunction),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
