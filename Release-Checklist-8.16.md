For one-time items such as blockers, it probably makes sense to check them off using github's markdown (that is, use the edit button to put an "x" between the square brackets. For all standard "testing" and "history" items that are copied from the template, though, please just go ahead and delete them entirely when they're done; since this list is long, it's otherwise difficult to locate the un-checked items.

# History Updates


* [ ] {Sam Tobin-Hochstadt <samth@ccs.neu.edu>}
  - [ ] Typed Racket Updates: update HISTORY
      (updates should show `v8.16` as the most current version; include
      the text "merge" in the commit message, or tell me if there 
      are no such changes.)


# Testing

* [ ] Blockers: https://github.com/racket/racket/issues/5179

* [ ] {Robby Findler <robby@cs.northwestern.edu>}

  - [ ] Quickscript Tests passsed except:
```
$  raco test -l quickscript-test/drracket-hooks
raco test: (file "/Users/robby/Desktop/Racket v8.15.900/share/pkgs/quickscript-test/drracket-hooks.rkt")
raco test: @(test-responsible '(lorseau))
hook check passed: '#(debug "qs-test: hook: on-startup\n" #f qs-test)
hook check passed: '#(debug "qs-test: hook: after-create-new-drracket-frame\n[#:show? #f]\n" #f qs-test)
hook check passed: '#(debug "qs-test: hook: after-load-file\n[#:file /Users/robby/Desktop/Racket v8.15.900/share/pkgs/quickscript-test/scripts/hooks/../string-reverse.rkt]\n[#:in-new-tab? #f]\n" #f qs-test)
hook check passed: '#(debug "qs-test: hook: on-tab-change\n[#:tab-from #(struct:object:test-tab%-mixin178 ...)]\n[#:tab-to #(struct:object:test-tab%-mixin178 ...)]\n" #f qs-test)
hook check passed: '#(debug "qs-test: hook: after-create-new-tab\n" #f qs-test)
hook check passed: '#(debug "qs-test: hook: on-tab-change\n[#:tab-from #(struct:object:test-tab%-mixin178 ...)]\n[#:tab-to #(struct:object:test-tab%-mixin178 ...)]\n" #f qs-test)
hook check passed: '#(debug "qs-test: hook: after-load-file\n[#:file /Users/robby/Desktop/Racket v8.15.900/share/pkgs/quickscript-test/scripts/hooks/all-hooks.rkt]\n[#:in-new-tab? #t]\n" #f qs-test)
Bad hook message.
 Got: #f
 Expected: "qs-test: hook: on-close\n"
```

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


* [ ] {Jay McCarthy <jay.mccarthy@gmail.com>}
  - [ ] Web Server Tests
    ```
    raco test -c tests/web-server
    ```

  - [ ] XML Tests
    ```
    raco test -c tests/xml
    ```

  - [ ] HTML Tests
    ```
    raco test -c tests/html
    ```

  - [ ] PLAI Tests
    ```
    raco test -c plai
    ```

  - [ ] Racklog tests
    ```
    raco test -c racklog/tests
    ```

  - [ ] Datalog tests
    ```
    raco test -c datalog/tests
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

