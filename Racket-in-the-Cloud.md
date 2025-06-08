You can also develop/run Racket in a variety of online environments: 

In addition to [PasteRack http://pasterack.org](http://pasterack.org) the Racket Pastebin, there are many other ways to run Racket in the cloud.

## IRacket Jupyter notebook on free AWS instances
[a draft notebook](https://github.com/pschmied/studio-lab-examples/tree/main/custom-environments/racket-lang) that installs Racket, the IRacket Jupyter kernel, and some dependencies in a mostly sandboxed Conda environment.

For more details see [the Racket Discourse thread](https://racket.discourse.group/t/running-racket-in-the-cloud/878/4).

## [R16](https://sr.ht/~williewillus/r16/)
[R16](https://sr.ht/~williewillus/r16/) aka `!rkt` on the [Racket Discord chat server `#bots` channel](https://discord.gg/2TQbR2Sgs8).

> R16 is a bot for interactive, community-driven code evaluation. It saves snippets of code, which can then be recalled and executed on user-provided input. 

More details at https://sr.ht/~williewillus/r16/ and in the [R16 documentation](https://docs.racket-lang.org/r16/index.html).

Like PasteRack it can do images. Try `!!fishsay Welcome!` or `!!color-wheel (/ (* (sub1 z) (add1 z)) (* (+ z +i) (+ z -i)))`.

And a web ui https://r16.eutro.dev/ (in testing)

To get started: `!rkt help` in the [Racket Discord `#bots` channel](https://discord.gg/2TQbR2Sgs8). https://discord.gg/2TQbR2Sgs8

## [RacketScript Playground](http://racketscript.org)

> RacketScript is an experimental lightweight Racket to JavaScript (ECMAScript 6) compiler. RacketScript aims to leverage both JavaScript and Racket's ecosystem, and make interoperability between them clean and smooth.

> RacketScript takes in Racket source files, uses Racket's macro expander to produce Fully Expanded Programs, and then compile these fully expanded programs to JavaScript. RacketScript currently supports only a subset of Racket.

http://racketscript.org

https://github.com/racketscript/racketscript

http://play.racketscript.org

## [Compiler Explorer](https://godbolt.org)

Compiler Explorer is a multi-language playground aimed at advanced users and language toolchain developers who want to inspect how bits of source code along with various optimisation flags affect the assembly produced by the toolchain. It can also be useful to learn more about how language implementations work by seeing what they do with different inputs.

[Racket example](https://godbolt.org/z/q7f93fMW7)

https://godbolt.org

## [PasteRack](http://pasterack.org/) 

PasteRack is an evaluating pastebin for Racket. e.g. http://pasterack.org/pastes/47258

Supports rendering images in the output.

Uncheck the "Submit as text only" box to see the output.

## [DrRacket on RollApp](https://www.rollapp.com/app/drracket) 

DrRacket on RollApp application virtualization service. (free to try)

note: free mode does not provide a method to save files. 

## JDoodle

JDoodle is text-only. The designation of "interactive mode" means the text you type is provided to your program on the standard input.

https://www.jdoodle.com/execute-racket-online/


## Nextjournal

* Racket 8.17 cs environment: https://nextjournal.com/spdegabrielle/racket-environment-817-cs?token=SoKqC7zkWQKkUZDVQpkDq5
* Racket 8.17 cs template: https://nextjournal.com/spdegabrielle/Racket-template8.17?version=latest

* Racket 7.5 template  <https://nextjournal.com/nextjournal/racket-template> to get started with Racket
* Racket 7.5 environment https://nextjournal.com/nextjournal/racket-environment

## [WeScheme](https://www.wescheme.org/) 

WeScheme allows you to save files by linking to a Google (Drive) account. It includes the HtDP image manipulation functions and can even open a separate animation window (big-bang). Left side is "definitions pane" and the right side is the "interactions pane". No indication is given when tests (check-expect) pass, only when they fail.

WeScheme good for an introductory class; there are almost no visible differences from DrRacket when using a How to Design Programs curriculum. 

https://www.wescheme.org/

## [Try it online!](https://tio.run/)

Racket 6.8 (24 Jan 2017) 
[Racket example](https://tio.run/##XUzNCsIwDL73KSJekpMTnyhr4yirHYsV5tPXrA4pBpLw/Sr7WUqt58R5Am3IOVRZX1HlIC6TZFEui5JpQe4xC2wwdAgZRnKA7TylnEy/UWfwxv9qAM3WjaUx8WMM9gnwHSUFuBL9ub78Rq3X0761fgA)



## Try Racket

Archived project https://github.com/Bogdanp/try-racket
