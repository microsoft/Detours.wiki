DetourCopyPayloadToProcess
==========================

Copy a payload into a target process.

Definition
----------

```cpp
BOOL DetourCopyPayloadToProcess(
    _In_                     HANDLE hProcess,
    _In_                     REFGUID rguid,
    _In_reads_bytes_(cbData) LPCVOID pvData,
    _In_                     DWORD cbData
);
```

Parameters
----------

*hProcess*
:   Process into which payload should be copied.

*rguid*
:   `GUID` of the specified payload.

*pvData*
:   Pointer to payload data.

*pcbData*
:   Size in bytes of payload data.

Return value
------------

Returns `TRUE` if the payload was successfully copied to the target
process; otherwise, returns `FALSE`.

Error codes
-----------

On failure, `DetourCopyPayloadToProcess` will return `FALSE`. Extended
error code information may be retrieved by calling 
[`GetLastError`](https://docs.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-getlasterror).

Remarks
-------

`DetourCopyPayloadToProcess` allocated a region of memory in the target
process using the [`VirtualAllocEx`](https://docs.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualallocex)
API. It then uses the [`WriteProcessMemory`](https://docs.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-writeprocessmemory)
API to create an artificial PE binary module in the
target memory. In the artificial module, `DetourCopyPayloadToProcess`
creates a `.detours` section with the specified payload data.

Code in the target process can find the payload by enumerating through
all modules using the [`DetourEnumerateModules`](DetourEnumerateModules) API
and querying each module for the payload using the
[`DetourFindPayload`](DetourFindPayload) API.

Related Samples
---------------

[Tracebld](SampleTracebld), [WithDll](SampleWithdll).
