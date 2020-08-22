Excep
=====

Uses a first-chance exception filter to toggle virtual memory permissions on a page;
enabling writes after catching the first write to a page.

Source is located in the [/samples/excep](https://github.com/microsoft/Detours/tree/master/samples/excep/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourFindFunction`](DetourFindFunction),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
