For one-time items such as blockers, it probably makes sense to check them off using github's markdown (that is, use the edit button to put an "x" between the square brackets. For all standard "testing" and "history" items that are copied from the template, though, please just go ahead and delete them entirely when they're done; since this list is long, it's otherwise difficult to locate the un-checked items.


# Testing

* [ ] Package regressions: https://github.com/racket/racket/issues/4366

* [ ] {Robby Findler <robby@cs.northwestern.edu>}

  - [ ] Release tests for the Windows release:
    + [ ] Test that the `racket-minimal` source release compiles fine; follow the instructions in `src/README`.

* [ ] {Sam Tobin-Hochstadt <samth@ccs.neu.edu>}
  
  - [ ] Typed Racket Tests:
  ```
  raco pkg install --skip-installed --auto typed-racket-test
  racket -l typed-racket-test -- --all
  ```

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
