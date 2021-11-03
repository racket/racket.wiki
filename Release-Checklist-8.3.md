
For one-time items such as blockers, it probably makes sense to check them off using github's markdown (that is, use the edit button to put an "x" between the square bracekts. For all standard "testing" and "history" items that are copied from the template, though, please just go ahead and delete them entirely when they're done; since this list is long, it's otherwise difficult to locate the un-checked items.

# Blockers

- [ ] See https://github.com/racket/racket/issues/4024
- [x] Executables with large images: https://github.com/racket/racket/issues/4027


# Testing

* [ ] {Robby Findler <robby@cs.northwestern.edu>}

  - [ ] Games Tests: play a bunch of games (not automated)

  - [ ] Pict Tests. Uncomment the tests disabled [here](https://github.com/racket/pict/commit/eec716eabe1018226cb674f672388f1f709c6423) then

    ```
    raco test -p pict pict-lib pict-doc pict-test
    ```

  - [ ] Release tests for the Windows release:
    + [ ] Test that the `racket-minimal` source release compiles fine; follow the instructions in `src/README`.
    + [ ] Test that the binary installers for both work.

* [ ] {Ryan Culpepper <ryanc@racket-lang.org>}
  - [ ] DB Tests
    ```
    # basic tests with sqlite3; other tests require local software & configuration
    racket -l tests/db/all-tests
    ```

* [ ] {John Clements <clements@racket-lang.org>}
  - [ ] Release tests for the Mac OS release: (can't test 32-bit or M1 releases)
 

* [ ] {Doug Williams <m.douglas.williams@gmail.com>}
  - [ ] Additional Plot Tests
