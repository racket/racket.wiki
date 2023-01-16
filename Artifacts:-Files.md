This page captures useful code snippets that are too small to be a package.

## Add one here

## Merge text files line by line

```
#lang racket

;; merge files a.txt and b.txt and write ab.txt where each line is constructed from the line in a.txt, immediately followed by the corresponding line in b.txt
(with-output-to-file "ab.txt"
  (lambda ()
    (printf
     (apply
      ~a
      (map
       (λ (a b)  (~a a b "\n"))
       (file->lines "a.txt")
       (file->lines "b.txt")))))
  #:mode 'text	 	 	 	 
  #:exists 'replace)
```

