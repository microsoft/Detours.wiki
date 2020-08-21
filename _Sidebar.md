## Overview
- [[Home]]
- [Frequently Asked Questions (FAQ)](FAQ)
- [Using Detours](Using-Detours)
- [Interception of Binary Functions](OverviewInterception)
- [Payloads and DLL Import Editing](OverviewPayloads)
- [Detouring 32-bit and 64-bit Processes](OverviewHelpers)

## [[Samples]]
- [Commem](SampleCommem)
- [Cping](SampleCping)
- [Disas](SampleDisas)
- [Dtest](SampleDtest)
- [Dumpe](SampleDumpe)
- [Dumpi](SampleDumpi)
- [dynamic_alloc](SampleDynamicAlloc)
- [Einst](SampleEinst)
- [Excep](SampleExcep)
- [FindFunc](SampleFindFunc)
- [Impmunge](SampleImpmunge)
- [Member](SampleMember)
- [Region](SampleRegion)
- [Setdll](SampleSetdll)
- [Simple](SampleSimple)
- [Slept](SampleSlept)
- [Syelog](SampleSyelog)
- [Traceapi](SampleTraceapi)
- [Tracebld](SampleTracebld)
- [Tracelnk](SampleTracelnk)
- [Tracemem](SampleTracemem)
- [Tracereg](SampleTracereg)
- [Traceser](SampleTraceser)
- [Tracetcp](SampleTracetcp)
- [Tryman](SampleTryman)
- [Withdll](SampleWithdll)

## API Reference

### APIs For Detouring Target Functions

- [[DetourTransactionBegin]]
- [[DetourUpdateThread]]
- [[DetourAttach]]
- [[DetourAttachEx]]
- [[DetourDetach]]
- [[DetourSetIgnoreTooSmall]]
- [[DetourSetRetainRegions]]
- [[DetourSetSystemRegionLowerBound]]
- [[DetourSetSystemRegionUpperBound]]
- [[DetourTransactionAbort]]
- [[DetourTransactionCommit]]
- [[DetourTransactionCommitEx]]

### APIs For Finding Target Functions

- [[DetourFindFunction]]
- [[DetourCodeFromPointer]]

### APIs For Accessing Loaded Binaries and Payloads

- [[DetourEnumerateModules]]
- [[DetourGetEntryPoint]]
- [[DetourGetModuleSize]]
- [[DetourEnumerateExports]]
- [[DetourEnumerateImport]]
- [[DetourEnumerateImportEx]]
- [[DetourFindPayload]]
- [[DetourFindPayloadEx]]
- [[DetourGetContainingModule]]
- [[DetourGetSizeOfPayloads]]

### APIs For Modifying Binaries

- [[DetourBinaryOpen]]
- [[DetourBinaryEnumeratePayloads]]
- [[DetourBinaryFindPayload]]
- [[DetourBinarySetPayload]]
- [[DetourBinaryDeletePayload]]
- [[DetourBinaryPurgePayloads]]
- [[DetourBinaryEditImports]]
- [[DetourBinaryResetImports]]
- [[DetourBinaryWrite]]
- [[DetourBinaryClose]]

### APIs For Inserting DLLs and Payloads Into New Processes

- [[DetourCreateProcessWithDllEx]]
- [[DetourCreateProcessWithDlls]]
- [[DetourCopyPayloadToProcess]]
- [[DetourFinishHelperProcess]]
- [[DetourIsHelperProcess]]
- [[DetourRestoreAfterWith]]
