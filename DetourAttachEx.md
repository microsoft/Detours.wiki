DetourAttachEx
==============

Attach a detour to a target function and retrieve additional detail
about the ultimate target.

Definition
----------

```cpp
LONG DetourAttachEx(
    _Inout_   PVOID * ppPointer,
    _In_      PVOID pDetour,
    _Out_opt_ PDETOUR_TRAMPOLINE * ppRealTrampoline
    _Out_opt_ PVOID * ppRealTarget
    _Out_opt_ PVOID * ppRealDetour
);
```

Parameters
----------

*ppPointer*
:   Pointer to the target pointer to which the detour will be attached. See the remarks section below for additional considerations.

*pDetour*
:   Pointer to the detour function.

*ppRealTrampoline*
:   Variable to optionally receive the address of the trampoline.

*ppRealTarget*
:   Variable to optionally receive the final address of the target function.

*ppRealDetour*
:   Variable to optionally receive the final address of the detour function.

Return value
------------

Returns **NO\_ERROR** if successful; otherwise, returns an error code.

Error codes
-----------

**ERROR\_INVALID\_BLOCK**
:   The function referenced is too small to be detoured.

**ERROR\_INVALID\_HANDLE**
:   The `ppPointer` parameter is `NULL or points to a `NULL` pointer.

**ERROR\_INVALID\_OPERATION**
:   No pending transaction exists.

**ERROR\_NOT\_ENOUGH\_MEMORY**
:   Not enough memory exists to complete the operation.

Remarks
-------

**Warning**: The variable pointed to by the `ppPointer` argument must remain alive for the duration of the transaction, that is until [`DetourTransactionCommit`](DetourTransactionCommit), [`DetourTransactionCommitEx`](DetourTransactionCommitEx) or [`DetourTransactionAbort`](DetourTransactionAbort) is called.

`DetourAttachEx` attaches a detour to a target function and retrieves
additional detail about the ultimate target as part of the current
transaction opened by the [`DetourTransactionBegin`](DetourTransactionBegin)
API.

For more information on using Detours to intercept function calls, see
[Interception of Binary Functions](OverviewInterception) or [Using
Detours](OverviewUsing) in the [Detours Overview](Home).

Related Samples
---------------

[dynamic_alloc](SampleDynamicAlloc), [Tracebld](SampleTracebld).
