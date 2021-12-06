|[[Artifacts]]|

```racket
(define (say . xs)
  (displayln (apply ~a xs)))
```

Use as follows:

```racket
(say "The value of x is: " x)
```