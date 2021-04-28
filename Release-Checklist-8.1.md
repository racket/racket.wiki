Although github has a nifty syntax for checking the boxes below, you should probably just go ahead and delete the items, rather than check them off; it's much easier to see what remains to be done when everything else is simply not there.

# Blockers

* [ ] See https://github.com/racket/racket/issues/3779
* [ ] FrTime error

# History Updates

* [ ] {Robby Findler <robby@cs.northwestern.edu>}
   - [ ] Updates:
     + [ ] DrRacket Updates: update HISTORY
     + [ ] Redex Updates: update HISTORY (updates should show `v8.1` as the most current version)
     + [ ] Update man pages in `racket/man/man1`: `drracket.1`


# Testing

* [ ] {Blockers}

* [ ] {Robby Findler <robby@cs.northwestern.edu>}
   + [ ] Ensure that previous version of DrRacket's preference files still starts up with new DrRacket
   
  - [ ] Games Tests: play a bunch of games (not automated)

  - [ ] Release tests for the Windows release:
    + [ ] Test that the `racket-minimal` source release compiles fine; follow the instructions in `src/README`.
    + [ ] Test that the binary installers for both work.

* [ ] {John Clements <clements@racket-lang.org>}
  - [ ] FrTime Tests (in frtime/demos) *set language level to frtime before running*
    + [ ] Test that expressions with time-varying values (e.g., `seconds`,
        `(build-list (modulo seconds 10) identity)`) render and update as
        expected in the FrTime language level. Check that they continue
        updating even after a garbage collection.
    + [ ] Test that a sampling of graphical demos (e.g., `analog-clock.rkt`,
        `tetris.rkt`) work as expected, responding to relevant key and mouse
        events and interactions with control widgets.
 