For one-time items such as blockers, it probably makes sense to check them off using github's markdown (that is, use the edit button to put an "x" between the square brackets. For all standard "testing" and "history" items that are copied from the template, though, please just go ahead and delete them entirely when they're done; since this list is long, it's otherwise difficult to locate the un-checked items.

# Blockers

* [x] Github tracking issue : https://github.com/racket/racket/issues/4125

* [x] start a fresh drracket and open two files in bsl. The second one's coloring will be all red instead of the proper colors.

* [x] New method in color-textoid% ?

* [x] possible problem https://github.com/racket/racket/issues/4141

* [x] possible wayland blocker

# History Updates

* [ ] {Sam Tobin-Hochstadt <samth@ccs.neu.edu>}
  - [ ] Typed Racket Updates: update HISTORY
      (updates should show `v8.4` as the most current version; include
      the text "merge" in the commit message, or tell me if there 
      are no such changes.)


# Testing

* [ ] {Blockers}

* [ ] {Sam Tobin-Hochstadt <samth@ccs.neu.edu>}
  - [ ] Match Tests:
  ```
  raco pkg install --skip-installed --auto racket-test
  raco test -l tests/match/main
  ```
  
  - [ ] Typed Racket Tests:
  ```
  raco pkg install --skip-installed --auto typed-racket-test
  racket -l typed-racket-test -- --all
  ```

  - [ ] Unit Contract Tests
    ```
    raco test -l tests/units/test-unit-contracts
    ```

  - [ ] Contract Region Tests
    ```
    racket -l tests/racket/contract/define-contract
    racket -l tests/racket/contract/with-contract
    ```

  - [ ] Class Contract Tests
    ```
    racket -l tests/racket/contract/class
    ```

  - [ ] EoPL Tests
    ```
    raco test -c eopl/tests
    ```
* [ ] {John Clements <foo bar baz>}


    + [ ] Test that every binary installer for MacOS works (install, start DrRacket)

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
