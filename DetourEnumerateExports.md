DetourEnumerateExports
======================

Enumerate exports from a module.

Definition
----------

```cpp
BOOL DetourEnumerateExports(
    _In_     HMODULE hModule,
    _In_opt_ PVOID pContext,
    _In_     PF_DETOUR_ENUMERATE_EXPORT_CALLBACK pfExport
);
```

Parameters
----------

*hModule*
:   The handle to the module whose exports are to be enumerated.

*pContext*
:   Program specific context that will be passed to *pfExport*.

[*pfExport*](DetourEnumerateExportCallback)
:   Callback function to be called once per symbol exported from module.

Return value
------------

`TRUE` if module exports are enumerated; otherwise `FALSE`.

Error codes
-----------

The function sets one of the following error codes, as appropriate. The
error code may be retrieved after the function has returned by calling
[`GetLastError`](https://docs.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-getlasterror).

**ERROR\_BAD\_EXE\_FORMAT**
:   The MZ header of specified module is invalid.

**ERROR\_EXE\_MARKED\_INVALID**
:   The [NT COFF header](https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#coff-file-header-object-and-image) of the specified module is invalid.

**ERROR\_INVALID\_EXE\_SIGNATURE**
:   The [NT COFF header](https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#coff-file-header-object-and-image) of the specified module has an invalid signature.

Related Samples
---------------

[Disas](SampleDisas), [Dumpe](SampleDumpe),
[Einst](SampleEinst), [Tracelnk](SampleTracelnk),
[Tracereg](SampleTracereg).
