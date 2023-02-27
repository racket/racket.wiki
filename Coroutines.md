!rkt eval

```scheme
#lang racket
;; coroutines implementation from https://hillside.net/plop/plop2001/accepted_submissions/PLoP2001/dferguson0/PLoP2001_dferguson0_1.pdf
(define (coroutine-maker proc)
  (let ([saved-continuation '()])
    (let ([update-continuation! (λ (v)
                                  (displayln "updating")
                                  (set! saved-continuation v))])
      (let ([resumer (resume-maker update-continuation!)] [first-time #t])
        (λ (value)
          (cond
            [first-time
             (set! first-time #f)
             (proc resumer value)]
            [else (saved-continuation value)]))))))

(define (resume-maker update-proc!)
  (λ (next-coroutine value)
    (let ([receiver (λ (continuation)
                      (update-proc! continuation)
                      (next-coroutine value))])
      (call-with-current-continuation receiver))))

(define ping
  (let ([ping-procedure (lambda (resume value)
                          (displayln "Pinging 1")
                          (resume pong value)
                          (displayln "Pinging 2")
                          (resume pong value)
                          (displayln "Pinging 3")
                          (resume pong value))])
    (coroutine-maker ping-procedure)))

(define pong
  (let ([pong-procedure (lambda (resume value)
                          (displayln "Ponging 1")
                          (resume ping value)
                          (displayln "Ponging 2")
                          (resume ping value)
                          (displayln "Ponging 3")
                          (resume ping value))])
    (coroutine-maker pong-procedure)))

(ping 1)
```

Output

```
Pinging 1
updating
Ponging 1
updating
Pinging 2
updating
Ponging 2
updating
Pinging 3
updating
Ponging 3
updating
1
```
