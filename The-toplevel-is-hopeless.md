
“it's basically that the top-level is hopeless -- interactive redefinition can't be given a consistent semantics”

“ The reason the top-level is hopeless is that when you macro-expand some expression, you have to _already_ know what references in that expression are reference to macros. But if you allow subsequent things to define macros that you might have referred to (either through re-definition or because you referenced something that was not yet defined) then you _can't know_ whether something is a macro, because that decision is made in the future.”


“Here's an example of the semantics not making sense:”
```
[samth@huor:~/sw/plt (master) plt] r
Welcome to Racket v8.2.0.7 [cs].
> (define (f x) (g x))
> (define/contract (g x) (-> any/c any/c) x)
> (f 1)
; g: undefined;
;  cannot reference an identifier before its definition
;   in module: top-level
; [,bt for context]
```
