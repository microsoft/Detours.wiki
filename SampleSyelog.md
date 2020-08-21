Syelog
======

System event logging library and service. All of the tracing samples
connect to `syelogd.exe` through a named pipe. Syelogd outputs tracing
information to the console. You must run `syelogd.exe` in a separate
window in order to see the output from any of the following tracing
DLLs: [Traceapi](SampleTraceapi), [Tracelnk](SampleTracelnk),
[Tracemem](SampleTracemem), [Tracereg](SampleTracereg),
[Traceser](SampleTraceser), or [Tracetcp](SampleTracetcp).

Source is located in the [/samples/syelog](https://github.com/microsoft/Detours/tree/master/samples/syelog) directory.

Uses
----

Uses none of the Detours APIs.
