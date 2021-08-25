# Scribble + LaTeX utils

[Scribble + LaTeX utils](https://docs.racket-lang.org/utils/index.html)


|[[Scribble]]|


example:

```
#lang scribble/base
@(require latex-utils/scribble/utils
          latex-utils/scribble/math)

@title{On the Cookie-Eating Habits of Mice}

@exact{$x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$}

```