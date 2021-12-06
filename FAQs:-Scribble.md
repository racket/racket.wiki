# Scribble FAQs

## How to type `@` (at sign) in [[Scribble]]

Use `@"@"`. 

For example, `@bold{a@"@"b}` is rendered as **a@b**

Furthermore:

> In some cases, a text contains many literal `@`s, which can be cumbersome to quote individually. For such case, braces have an alternative syntax: A block of text can begin with a `|{` and terminated accordingly with a `}|`.

For example, `@bold|{a@b}|` is also rendered as **a@b**

Reference: https://docs.racket-lang.org/scribble/reader.html?q=escape#%28part._.The_.Scribble_.Syntax_at_a_.Glance%29