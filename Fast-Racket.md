The performance of Racket programs is usually faster than equivalent Python programs and compares favourably with other languages in
the same category. For mode details see [The Computer Language Benchmarks Game](https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/racket-python3.html) page.

The performance of an individual program will depend both on the chosen algorithms data structures and the Racket environment in which it is run:
* run your program using `racket` from the command line. Non-interactive mode should be used instead of the REPL to benefit from the module system. 
* consider **[creating an executable](https://docs.racket-lang.org/guide/running.html)** to reduce startup time, as well as using `#lang racket/base` instead of `#lang racket` and `require`ing all necessary modules, as this may lower the amount of code that is loaded overall.
* consider using Typed Racket if your application uses a lot of mathematical calculation.
* consider using [`futures`](https://docs.racket-lang.org/guide/parallelism.html#%28part._effective-futures%29) for parts of your application that are parallelizable.
* use the **[FFI](https://docs.racket-lang.org/foreign/index.html#%28tech._ffi%29)** to run for performance sensitive parts of your application in C or C++. e.g. [flomat](https://docs.racket-lang.org/manual-flomat/index.html) lets you call out to BLAS and LAPACK from standard Racket.

When writing your program
* make use of the profiler in DrRacket to better understand the performance of your code.
* make DrRacket perform more like `racket` by using the `Choose Language...` dialog `Show Details` panel to;  

    1. disable debugging & profiling.
    2. disable `Preserve stacktrace` (checkbox).

* Profile parallel programs written using [**`future`'s**](https://docs.racket-lang.org/guide/parallelism.html) using the [**`futures visualizer`** graphical profiling tool](https://docs.racket-lang.org/future-visualizer/index.html).


When evaluating the performance of your own Racket programs please be aware of
the following caveats:
* Student Languages are aimed at providing help for students and have extra
  debugging enabled. Port your code to '#lang racket' for a speed boost.
* Programs run inside DrRacket, have debugging enabled by default.  This will
  provide better error reporting, but programs will run slower.

Here are a few tips for ensuring your Racket programs run fast:
* choose an appropriate algorithm and data structure for your program.
* run your program using racket (not inside the DrRacket IDE).
* if the startup time is important consider compiling your program and
  creating an executable and reducing dependencies (e.g. `#lang racket/base` instead `#lang racket`).
* if your program uses a lot of mathematical calculation, consider using Typed
  Racket.
* Racket provides a FFI interface and you can write performance sensitive
  parts of your application in C or C++ -- this is the approach that Python
  takes with their numpy and scipy libraries.

**For more details** on Racket Performance, Virtual Machine Implementations, byte code, machine code, and Just-in-Time (JIT) Compilers see the [Performance Chapter](https://docs.racket-lang.org/guide/performance.html) in the Racket Guide and [more information about compilation](https://docs.racket-lang.org/reference/compiler.html#%28part._cs-compiler-modes%29).

Miscellaneous:
* There's a compiler rule that inlines *local* functions if they are used only once. This doesn't apply to module-scope functions however.
