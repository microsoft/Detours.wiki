DetourGetEntryPoint
===================

Return the entry point for a module.

Definition
----------

```cpp
PVOID DetourGetEntryPoint(
    _In_opt_ HMODULE hModule
);
```

Parameters
----------

*hModule*
:   The handle of the module to which the entry point is desired.
    If this parameter is `NULL`, `DetourGetEntryPoint` returns the
    entry point of the module used to create the calling process (`.EXE`).

Return value
------------

Returns the entry point for the module, if found; otherwise, returns
`NULL`.

Error codes
-----------

The function sets one of the following error codes, as appropriate. The
error code may be retrieved after the function has returned by calling
[`GetLastError`](https://docs.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-getlasterror).

**NO\_ERROR**
:   The specified module has no entry point.

**ERROR\_BAD\_EXE\_FORMAT**
:   The MZ header of specified module is invalid.

**ERROR\_EXE\_MARKED\_INVALID**
:   The [NT COFF header](https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#coff-file-header-object-and-image) of the specified module is invalid.

**ERROR\_INVALID\_EXE\_SIGNATURE**
:   The [NT COFF header](https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#coff-file-header-object-and-image) of the specified module has an invalid signature.

**ERROR\_EXE\_MARKED\_INVALID**
:   The PE header of specified module is invalid, parsing resulted in an error.  

Remarks
-------

`DetourGetEntryPoint` returns the entry point for a module. For a `.EXE`
file, the entry point is the start of the code for the runtime startup
runtimes. For a `.DLL` file, the entry point is the start of the code
for the `DllMain` function.

The [Slept](SampleSlept) sample shows how to capture program execution
after DLL initialization by detouring the entry point of a program.

Related Samples
---------------

[Disas](SampleDisas), [Dumpe](SampleDumpe),
[FindFunc](SampleFindFunc), [Tracebld](SampleTracebld),
[Slept](SampleSlept).
