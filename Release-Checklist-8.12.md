For one-time items such as blockers, it probably makes sense to check them off using github's markdown (that is, use the edit button to put an "x" between the square brackets. For all standard "testing" and "history" items that are copied from the template, though, please just go ahead and delete them entirely when they're done; since this list is long, it's otherwise difficult to locate the un-checked items.

# History Updates

# Testing

* [ ] Link to regressions tracking issue: https://github.com/racket/racket/issues/4898

* [ ] {Ryan Culpepper <ryanc@racket-lang.org>}
  - [ ] syntax-parse Tests
    ```
    raco test -c tests/stxparse
    ```

  - [ ] Data Tests
    ```
    raco test -c tests/data
    ```

  - [ ] Macro Debugger Tests
    ```
    racket -l tests/macro-debugger/all-tests -- --gui
    ```

  - [ ] RackUnit GUI Tests
    ```
    # not automated; use the Macro Stepper tests to exercise the RackUnit GUI
    ```

  - [ ] DB Tests
    ```
    # basic tests using sqlite3
    raco test -c tests/db
    # server-dependent tests: pg, my, etc
    ./share/pkgs/db-test/tests/db/bin/docker-util.sh pg     # start server
    racket -l tests/db/all-tests -- -t pg                   # run tests
    ./share/pkgs/db-test/tests/db/bin/docker-util.sh stop   # stop server
    ```

  - [ ] Rackunit Tests
    ```
    # note: some tests are intended to fail
    racket -l tests/rackunit/run-tests
    ```

  - [ ] SRFI Tests
    ```
    racket -l tests/srfi/run-tests
    ```

* [ ] {John Clements <clements@racket-lang.org>}
  - [ ] Release tests for (a chosen) linux release:
    + [ ] Test that a `racket` source release compiles on linux
          Hint:
          ```
          ../configure --enable-bc --enable-cs
          ```
    + [ ] Test that a `racket-minimal` source release compiles on linux
    + [ ] Test that every binary installer for linux works in normal mode (install
          then start racket) [FIXME: is this enough?]
    + [ ] Test that a binary installer for linux works in unix-style mode
          (install then start racket) [FIXME: is this enough?]

* [ ] {Stephen Chang <stchang@ccs.neu.edu>}
  - [ ] Lazy Racket Tests
    
    ```
    raco test -l lazy/tests/main.rkt
    ```
  - [ ] Lazy stepper tests

    ```
    raco pkg install --skip-installed --auto htdp-test
    raco test -l tests/stepper/automatic-tests.rkt
    ```


