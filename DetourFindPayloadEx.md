DetourFindPayloadEx
===================

Return the address of the specified payload within a process.

Definition
----------

```cpp
_Writable_bytes_(*pcbData)
_Readable_bytes_(*pcbData)
_Success_(return != NULL)
PVOID DetourFindPayloadEx(
    _In_      REFGUID rguid,
    _Out_opt_ DWORD  *pcbData
);
```

Parameters
----------

*rguid*
:   `GUID` of the specified payload.

*pcbData*
:   Variable to receive the size in bytes of the specified payload.

Return value
------------

Pointer to the specified payload or `NULL` if the payload doesn't exist.

Error codes
-----------

The function sets one of the following error codes if it was unable to
search the module for the target payload. The error code may be retrieved
after the function has returned by calling
[`GetLastError`](https://docs.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-getlasterror).

**ERROR\_BAD\_EXE\_FORMAT**
:   The MZ header of specified module is invalid.

**ERROR\_EXE\_MARKED\_INVALID**
:   The [NT COFF header](https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#coff-file-header-object-and-image) of the specified module is invalid.

**ERROR\_INVALID\_EXE\_SIGNATURE**
:   The [NT COFF header](https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#coff-file-header-object-and-image) of the specified module has an invalid signature.

**ERROR\_MOD\_NOT\_FOUND**
:   All modules in the process were enumerated, and non matching payload was found.

Remarks
-------
Where [`DetourFindPayload`](DetourFindPayload) takes a module to search for the payload
in, `DetourFindPayloadEx` instead enumerates over every module in the process,
searching for the specified payload.

`DetourFindPayloadEx` returns the address of the specified payload within
a module. Payloads can either be created at compile link time, see the
[Einst](SampleEinst), or can be inserted it an existing binary using
the [`DetourBinarySetPayload`](DetourBinarySetPayload) API.

For more information on binary editing with Detours and payloads, see
[Payloads and DLL Import Editing](OverviewPayloads) in the [Detours
Overview](Home).

Related Samples
---------------

[Einst](SampleEinst), [Payload](SamplePayload), [Tracebld](SampleTracebld).
