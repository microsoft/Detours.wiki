PF\_DETOUR\_BINARY\_COMMIT\_CALLBACK
====================================

Pointer to function called at the end of editing an import table using
the [`DetourBinaryEditImports`](DetourBinaryEditImports) API.

Definition
----------

```cpp
BOOL BinaryCommitCallback(
    _In_opt_ PVOID pContext
);
```

Parameters
----------

*pContext*
:   Unmodified program specific context pointer passed as `pContext`
    argument to [`DetourBinaryEditImports`](DetourBinaryEditImports).

Return value
------------

`TRUE` to continue editing import table or `FALSE` to abort.
