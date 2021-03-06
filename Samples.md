Building The Samples
====================

To build the sample applications, type `nmake` in the samples directory.
Note that you must build the setdll and syslog samples in order to use
many of the other sample programs.

Each of the sample directories has a test, which can be invoked by
typing `nmake test`, to demonstrate the usage of the sample. With very
few exceptions, all of the .exe programs also accept a `/?` command to
display a usage message.

The trace samples log their output through the
[syelogd.exe](SampleSyelog) daemon and hook `CreateProcessW` to load
themselves into any child processes. For example, typing
`withdll -d:traceapi.dll cmd.exe` will create a command shell under
which all processes log their API calls through [traceapi.dll](SampleTraceapi).

### Detours includes the following samples:

| Name                                | Description  |
| :---------------------------------- | :----------- |
| [Commem](SampleCommem)              | Demonstrates how to detour a member function of a COM interface. |          
| [Cping](SampleCping)                | Detours multiple functions in the DCOM/RPC stack to measure the overhead of sending DCOM messages. |
| [Disas](SampleDisas)                | Tests the Detours disassembler tables. |
| [Dtest](SampleDtest)                | Detours the Win32 Sleep function and a private function. |
| [Dumpe](SampleDumpe)                | Dumps the list of all functions exported from a binary.  |
| [Dumpi](SampleDumpi)                | Dumps the list of all functions imported by a binary.    |
| [dynamic_alloc](SampleDynamicAlloc) | Detours to a code that is crafted on a dynamically allocated region |
| [Einst](SampleEinst)                | Find payloads compiled into binary files.                |
| [Excep](SampleExcep)                | Uses a first-chance exception filter to toggle VM permissions on a page.   | 
| [FindFunc](SampleFindFunc)          | Detours a function using [[DetourFindFunction]] to find the function using debug symbols. |
| [Impmunge](SampleImpmunge)          | Modifies all of the entries in a binary's imports table. |
| [Member](SampleMember)              | Demonstrates how to detour a class member function.      |
| [Payload](SamplePayload)            | Demonstrates various ways to use payloads to communicate information at runtime. |
| [Region](SampleRegion)              | Demonstrates how to change the region of memory off limits for trampolines. |
| [Setdll](SampleSetdll)              | Adds a DLL to the import table of any binary (a `.DLL` or `.EXE` for example)   |
| [Simple](SampleSimple)              | Modifies the [`Sleep`](https://docs.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-sleep) API to record the number of ticks spent sleeping. | 
| [Slept](SampleSlept)                | More elaborate version of the `Simple` sample. | 
| [Syelog](SampleSyelog)              | System event logging library and service. |
| [Traceapi](SampleTraceapi)          | Win32 API tracing sample. Detours and prints tracing statements for 1401 Win32 API functions. |
| [Tracebld](SampleTracebld)          | Traces the file access patterns of a process and all of its children. |
| [Tracelnk](SampleTracelnk)          | Traces all calls to the Windows dynamic linking APIs.                 |
| [Tracemem](SampleTracemem)          | Traces all calls to the Windows [`HeapAlloc`](https://docs.microsoft.com/en-us/windows/win32/api/heapapi/nf-heapapi-heapalloc) API. |
| [Tracereg](SampleTracereg)          | Traces activity through the registry APIs. | 
| [Traceser](SampleTraceser)          | Traces activity through the serial ports (com1 or com2). | 
| [Tracetcp](SampleTracetcp)          | Traces activity through WinSock TCP APIs. |
| [Tryman](SampleTryman)              | Demonstration of using helper processes to hook both 32-bit and 64-bit target processes. |
| [Withdll](SampleWithdll)            | Demonstrates how to load a detour DLL into a new process without modifying the target application. |

