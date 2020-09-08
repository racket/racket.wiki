

## [[How fast is Racket]]?

In some ways this is a silly question because it depends greatly on the code. Ranking doesn’t make sense with code because programs and systems are complex artifacts. If you still want a rank I’d say say pure racket is faster than pure python, but both these languages can use their **[FFI](https://docs.racket-lang.org/foreign/index.html#%28tech._ffi%29 )** in situations where specialist high performance libraries need to be used. e.g. [flomat](https://docs.racket-lang.org/manual-flomat/index.html) lets you call out to BLAS and LAPACK from standard Racket.

## Can you **Hot-Load** or hot-swap code without having to restart long running processes?

While the core functionality is provided by [`dynamic-rerequire`](https://docs.racket-lang.org/reference/interactive.html?q=dynamic-rerequire#%28def._%28%28lib._racket%2Frerequire..rkt%29._dynamic-rerequire%29%29) you can use the  [racket-reloadable](https://github.com/tonyg/racket-reloadable) library to add this functionality to your own applications.

## Why is the Racket REPL different to Common Lisp?

See [the DrScheme repl isn’t the one in Emacs](https://blog.racket-lang.org/2009/03/the-drscheme-repl-isnt-the-one-in-emacs.html)

## Why Hygienic Macros?

Hygienic Macros were developed to address the problem of Identifier Capture in symbol-based macro systems. Racket has advanced macro functionality in the form of `syntax-parse`, and supporting tooling like the Macro Stepper to help you write an debug macros.

(If you need to break hygiene [you can](https://cs.brown.edu/courses/cs173/2012/book/Desugaring_as_a_Language_Feature.html))

## Where is the GUI builder?

Racket has a gui builder: MrEd-Designer by @Metaxal ->
https://github.com/Metaxal/MrEd-Designer

see https://github.com/Metaxal/MrEd-Designer/wiki for some screenshots

It is free to use and has a GPLv2 licence.

## Can I run Racket on Android?

* [racket-android](https://github.com/jeapostrophe/racket-android) lets you write Apps for Android in Racket.

* you can also run Racket with Termux:  [[Android]]



