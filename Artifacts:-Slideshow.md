
moved to https://github.com/Racket-Cookbooks/Slideshow-cookbook#slideshow-cookbook


Simple slideshows:  https://github.com/apg/slideshow-simple

Some `#lang slideshow` resources / examples

* https://github.com/mflatt/talks/
* https://github.com/samth/polyconf-2015
* [Robby Findler's ICFP 2014 Keynote](https://github.com/rfindler/icfp-2014-contracts-talk/)

* [Progressive pict slideshow template](https://github.com/racket-templates/ppict-slideshow-template)

## https://github.com/shriram/scribble-embedding

## [packages tagged slideshow](https://pkgd.racket-lang.org/pkgn/search?tags=slideshow)

## [slideshow-repl](https://github.com/mflatt/slideshow-repl)

## [slideshow-pretty](https://github.com/LeifAndersen/slideshow-pretty) transitions

## Live code in Slideshow

example of live code in a talk: https://github.com/mflatt/talks/tree/master/mredtalk3

## include live video in slides

use `#lang video` to include live video in slides; 
https://github.com/videolang/website/blob/master/pub/icfp2017/slidesrc/slides.rkt


## lexi-lambda/talks/blob/master/2020-06-effects/main.rkt
https://github.com/lexi-lambda/talks/blob/master/2020-06-effects/main.rkt

## [Asumu Takikawa's slideshow tutorial](https://www.asumu.xyz/blog/2018/03/31/making-the-most-of-lang-slideshow/)


## Animated slideshow

```racket
#lang slideshow

(require slideshow/code
         slideshow/play
         plot)

(play-n (lambda (n1 n2 n3)
          (vl-append (cellophane (t "Hello") (* n1 (- 1.0 n2)))
                     (rectangle (* 10 n1) (* 10 n1))
                     (arrow (* 30 n2) 0)
                     (circle (* 10 n3)))))

(slide (plot-pict (function sqr -1 1 #:label "y = x^2")))
```