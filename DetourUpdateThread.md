DetourUpdateThread
==================

Enlist a thread for update in the current transaction.

Definition
----------

```cpp
LONG DetourUpdateThread(
    _In_ HANDLE hThread
);
```

Parameters
----------

*hThread*
:   The handle of the thread to be updated with the pending transaction.
    If `hThread` is equal to the current threads pseudo handle
    (as returned by [`GetCurrentThread()`](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getcurrentthread))
    no action is performed and **NO\_ERROR** is returned.

Return value
------------

Returns **NO\_ERROR** if successful; otherwise, returns an error code.

Error codes
-----------

**ERROR\_NOT\_ENOUGH\_MEMORY**
:   Not enough memory to record identity of thread.

Remarks
-------

`DetourUpdateThread` enlists the specified thread for update when the
current transaction, opened by the
[`DetourTransactionBegin`](DetourTransactionBegin) API, commits.

When a detour transaction commits, Detours insures that all threads
enlisted in the transaction via the `DetourUpdateThread` API are updated
if their instruction pointer lies within the rewritten code in either
the target function or the trampoline function.

Threads not enlisted in the transaction are not updated when the
transaction commits. As a result, they may attempt to execute an illegal
combination of old and new code.

Calling `DetourUpdateThread` with a non-pseudo handle to the current thread 
is currently unsupported and will result in application hangs.

For more information on using Detours to intercept function calls, see
[Interception of Binary Functions](OverviewInterception) or [Using
Detours](OverviewUsing) in the [Detours Overview](Home).

Related Samples
---------------

[Commem](SampleCommem), [Cping](SampleCping),
[Dtest](SampleDtest), [Excep](SampleExcep),
[FindFunc](SampleFindFunc), [Member](SampleMember),
[Simple](SampleSimple), [Slept](SampleSlept),
[Traceapi](SampleTraceapi), [Tracebld](SampleTracebld),
[Tracelnk](SampleTracelnk), [Tracemem](SampleTracemem),
[Tracereg](SampleTracereg), [Traceser](SampleTraceser),
[Tracetcp](SampleTracetcp), [Tryman](SampleTryman).
