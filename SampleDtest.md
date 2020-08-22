Dtest
=====

Detours the Win32 `Sleep` function and a private function. The private
function is first detoured, then detoured recursively 3 times using the
[`DetourAttach`](DetourAttach) API.

Source is located in the [/samples/dtest](https://github.com/microsoft/Detours/tree/master/samples/dtest/) directory.

Uses
----

[`DetourAttach`](DetourAttach),
[`DetourTransactionBegin`](DetourTransactionBegin),
[`DetourTransactionCommit`](DetourTransactionCommit),
[`DetourUpdateThread`](DetourUpdateThread).
