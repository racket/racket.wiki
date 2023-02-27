!rkt eval 
```
#lang racket
;; coroutines
(define (coroutine-maker proc)
  (let ([saved-continuation '()])
    (let ([update-continuation!
           (λ (v)
             (write-line "updating")
             (set! saved-continuation v))])
      (let ([resumer    (resume-maker update-continuation!)]
            [first-time #t])
        (λ (value)
          (cond
            [first-time (set! first-time #f)
                        (proc resumer value)]
            [else       (saved-continuation value)]))))))


(define (resume-maker update-proc!)
  (λ (next-coroutine value)
    (let ([receiver (λ (continuation)
                      (update-proc! continuation)
                      (next-coroutine value))])
      (call-with-current-continuation receiver))))

(define write-line displayln)

(define ping
  (let ((ping-procedure
         (lambda (resume value)
           (write-line "Pinging 1")
           (resume pong value)
           (write-line "Pinging 2")
           (resume pong value)
           (write-line "Pinging 3")
           (resume pong value))))
    (coroutine-maker ping-procedure)))

(define pong
  (let ((pong-procedure
         (lambda (resume value)
           (write-line "Ponging 1")
           (resume ping value)
           (write-line "Ponging 2")
           (resume ping value)
           (write-line "Ponging 3")
           (resume ping value))))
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
