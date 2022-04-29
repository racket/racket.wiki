For one-time items such as blockers, it probably makes sense to check them off using github's markdown (that is, use the edit button to put an "x" between the square brackets. For all standard "testing" and "history" items that are copied from the template, though, please just go ahead and delete them entirely when they're done; since this list is long, it's otherwise difficult to locate the un-checked items.

# Blockers

[ ] Tracking issue for package regressions: https://github.com/racket/racket/issues/4202

# History Updates

# Testing

* [ ] {John Clements <clements@racket-lang.org>}
  - [ ] Release tests for the Mac OS release:
    + [ ] Test that every binary installer other than the 32-bit one for MacOS works (install, start DrRacket)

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


* [ ] {Doug Williams <m.douglas.williams@gmail.com>}
  - [ ] Additional Plot Tests
