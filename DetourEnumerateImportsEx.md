DetourEnumerateImportsEx
========================

Enumerate imports from a module.

Definition
----------

```cpp
BOOL DetourEnumerateImportsEx(
    _In_opt_ HMODULE hModule,
    _In_opt_ PVOID pContext,
    _In_opt_ PF_DETOUR_IMPORT_FILE_CALLBACK pfImportFile,
    _In_opt_ PF_DETOUR_IMPORT_FUNC_CALLBACK_EX pfImportFunc
);
```

Parameters
----------

*hModule*
:   The handle to the module whose imports are to be enumerated.

*pContext*
:   Program specific context that will be passed to *pfImportFile* and
    *pfImportFunc*.

[*pfImportFile*](DetourImportFileCallback)
:   Callback function to be called once per file imported by module.

[*pfImportFunc*](DetourImportFuncCallbackEx)
:   Callback function to be called once per function imported by module.

Return value
------------

`TRUE` if module imports are enumerated; otherwise `FALSE`.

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

Remarks
-------

[`DetourEnumerateImports`](DetourEnumerateImports) and
`DetourEnumerateImportsEx` are very similar. `DetourEnumerateImports`'s
callback receives a pointer to the code (or less commonly, data) pointed
to by the [Import Address Table](https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#import-address-table)
("IAT"). `DetourEnumerateImportsEx`'s callback receives a pointer into the IAT.

Related Samples
---------------

[Tracebld](SampleTracebld).
