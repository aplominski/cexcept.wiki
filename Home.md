== Introduction

`cexcept` is a minimalist header-only exception handling library for C, leveraging `setjmp`/`longjmp` to provide structured error handling with macros: `TRY`, `CATCH`, `CATCH_ALL`, and `THROW`.

It supports thread-local exception contexts, enabling safe usage in multithreaded applications, and automatically logs uncaught exceptions with detailed stack traces.

== Quick Start

[source,c]
----
#include "cexcept_library.h"

int main() {
    TRY {
        THROW(EXC_RUNTIME_ERROR);
    }
    CATCH(EXC_RUNTIME_ERROR) {
        printf("Caught runtime error exception\n");
    }
    CATCH_ALL {
        printf("Caught unknown exception\n");
    }
    return 0;
}
----

== API and Syntax

.TRY
Defines a block within which exceptions can be thrown and caught.

.CATCH(e)
Catches exceptions of type `e`.

.CATCH_ALL
Catches all exceptions not handled by previous `CATCH` blocks.

.THROW(e)
Throws an exception of type `e`. If no active `TRY` context exists, it logs the exception details, including timestamp, process and thread IDs, and stack trace, then aborts the program.

== Implementation Details

`cexcept` uses `jmp_buf` to save execution context and `longjmp` to perform non-local jumps when exceptions are thrown.

Exception contexts are stored in thread-local storage (`__thread` or `_Thread_local`), ensuring safe use in concurrent environments.

== Usage Examples

[source,c]
----
TRY {
    if (param < 0)
        THROW(EXC_INVALID_ARGUMENT);
    // continue logic
}
CATCH(EXC_INVALID_ARGUMENT) {
    fprintf(stderr, "Invalid argument error\n");
}
----

== Limitations and Notes

* Does not perform stack unwinding or resource cleanup (no RAII).
* Does not support nested exceptions or rethrowing.
* Designed primarily for C; C++ integration requires additional extensions.
* Stack trace functionality depends on GNU/Linux-compatible `backtrace` and `backtrace_symbols`.

== Logging and Diagnostics

Uncaught exceptions trigger detailed logging including timestamp, process ID, thread ID, and stack trace. Terminal output uses ANSI color codes by default, which can be disabled by modifying the source.

== Installation and Integration

Simply include `cexcept_library.h` in your project and compile normally. No additional dependencies are required.

== Contact and Support

For questions, bug reports, and feature requests, contact: olek@example.com

== License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0). See the LICENSE file for details.

