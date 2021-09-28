# Game development resources 

See also [[Gamejam]]

## New

* [R-cade](https://r-cade.io/): R-cade is a simple, retro, game engine for the Racket programming language with a few, specific goals in mind.
* [racket-godot-experiment](https://github.com/samdphillips/racket-godot-experiment) **EXPERIMENTAL** Embedding Racket in Godot.
* [mode-lambda:](https://docs.racket-lang.org/mode-lambda/index.html) the best 2D graphics of the 90s, today!


. 
See also lispgames gamejam resources: https://github.com/lispgames/lispgames.github.io/wiki/Racket


## example games
* [Fission Flare](https://github.com/default-kramer/fission-flare): A Falling Block video game.  100% Racket, most of it Typed. The graphics are all done using pict.
* [Terminal Phase](https://cwebber.itch.io/terminal-phase) by Christopher Lemmer Webber. Terminal Phase is a space shooter that runs in your terminal!
* [C64 robotfindskitten](https://pezi-pink.itch.io/c64-robotfindskitten) by Ross McKinlay. An implementation of the classic robotfindskitten “Zen Simulator” and is written in my Racket-based 6502 assembler, asi64 https://docs.racket-lang.org/asi64/index.html
* [Racket-Onitama](https://dcsw.itch.io/onitama): A great Racket implementation of the popular Onitama boardgame by Dustin Wagner.
* [Groovee](https://tjm25225.itch.io/groovee) Puzzle Game by tjm25225. Stay in the groove!
* [Slimesteroids](https://samdphillips.itch.io/slimesteroids) ([Slimesteroids source](https://github.com/samdphillips/lgj_2018_10))
* [Flappy Birds](https://github.com/soegaard/flappy-bird)
* [flappy-birds](http://play.racketscript.org/#example/flappy-birds) in [RacketScript](https://github.com/racketscript/racketscript)
* [space-invaders](https://github.com/soegaard/urlang/tree/master/urlang-examples/space-invaders) in [Urlang](https://github.com/soegaard/urlang)
* **Space invaders** <https://github.com/jeapostrophe/gamejam-2019> 
* [towers](https://github.com/Metaxal/towers) - Towers is an original 2-player board game.
* [Breakout](https://github.com/soegaard/breakout) - the classic breakout game
* [Snake](https://github.com/bogdanp/hebi) - classic snake game

## documentation, resources & tools 

### Game Engines

* [R-cade](https://r-cade.io/): R-cade is a simple, retro, game engine for the Racket programming language with a few, specific goals in mind.
* [racket-godot-experiment](https://github.com/samdphillips/racket-godot-experiment) **EXPERIMENTAL** Embedding Racket in Godot.
* [mode-lambda:](https://docs.racket-lang.org/mode-lambda/index.html) - Sprite-based 2D graphics engine - the best 2D graphics of the 90s, today!
* [game-engine](https://github.com/thoughtstem/game-engine) - This is an educational game engine for 2D games.
  * [game-engine-rpg](https://github.com/thoughtstem/game-engine-rpg) - This provides utilities for making RPG games with game-engine.
  * [game-engine-demos-common](https://pkgs.racket-lang.org/package/game-engine-demos-common)
* [Worlds and the Universe](https://docs.racket-lang.org/teachpack/2htdpuniverse.html) games & functional programming done right `(require 2htdp/universe)` 

### Other
* [get-bonus](https://github.com/get-bonus/get-bonus) - An experimental video game development environment
  * [Get Bonus wiki](https://github.com/get-bonus/get-bonus/wiki) 
  * [RacketCon video](https://www.youtube.com/watch?v=_x0Ob2HY8C4)
* [Lux](https://github.com/jeapostrophe/lux) a simple library for creating real-time graphical apps 


* [3D OpenGL documentation](http://docs.racket-lang.org/sgl/index.html)
* [Racket code generator for Vulkan](https://zyrolasting.itch.io/racket-vulkan) by Sage Gerard. Generates Racket bindings for Vulkan. Use this for next-gen game engines, simulations, and research applications. The source code is available on GitHub along with detailed documentation.

* [Implementing New Games](https://docs.racket-lang.org/games/new-games.html) in [Games: Fun Examples](https://docs.racket-lang.org/games/index.html)
* [Turn-Based Games](https://docs.racket-lang.org/turn-based-game/index.html) interfaces and tools for defining and playing turn-based games

* [Pict3D](https://github.com/jeapostrophe/pict3d), a 3D engine with a purely functional API

* [[Racket gaming]] aims to make developing games within Racket more convenient
* [apse](https://github.com/jeapostrophe/apse) - A Pixel Sprite Editor.

* [GL Board Game: 3-D Game Support](https://docs.racket-lang.org/gl-board-game/index.html)



* [Sketching](https://soegaard.github.io/sketching/) A Language for Creative Coding
* [vr-engine](https://github.com/thoughtstem/vr-engine) - Racket Lang for Virtual Reality (Aframe).
  * [vr-assets](https://github.com/thoughtstem/vr-assets) - Assets suitable for use with vr-engine
* [RacketTown](https://github.com/hendrikboom3/rackettown): Urban landscape generation library by Hendrik Boom
* [Fluxus](http://www.pawfal.org/fluxus/), a 3D game engine for livecoding worlds into existence

## Blog posts
* A [Space Invaders](https://alex-hhh.github.io/2020/11/space-invaders.html) game implementation in about 1000 lines of Racket code, using `racket/gui` and `racket/draw` facilities.  Shows how to design animated characters using the `pict` package, how to build a simple game engine and design the actors which make up the game.
* [Ishido](https://alex-hhh.github.io/2020/06/ishido.html) -- a simple board game implementation in about 1000 lines of Racket code, using `racket/gui` and `racket/draw` facilities.  Shows how to use Unicode characters to design the tiles for the game and use the `ship%` and `pasteboard%` classes to build a GUI application where the user can manipulate objects on the screen using the mouse.
* [A Game of Tetris](https://alex-hhh.github.io/2020/03/a-game-of-tetris.html)
  * [A Game of Tetris (gameplay)](https://alex-hhh.github.io/2020/03/a-game-of-tetris.html) -- A Tetris game implementation in about 700 lines of code, using picts for drawing the pieces and using strings for the internal representation and handling collisions.
  * [A Game of Tetris (user interface)](https://alex-hhh.github.io/2020/03/a-game-of-tetris-2.html) -- The second part shows how to use `racket/gui` to add a user interface to the Tetris game, to show the score, the next piece and statistics about the pieces that were spanwed so far.
* [Chess Game Using Racket’s Pasteboard](https://alex-hhh.github.io/2018/10/chess-game-using-racket-s-pasteboard.html) -- A 3 part walk-through implementation for a chess board where the user can take turns moving white and black pieces according to the rules of the chess game. There is no "play against the computer" functionality. The implementation is about 750 lines of code and illustrates how to use Unicode characters for the chess pieces and use the `ship%` and `pasteboard%` classes to build a GUI application where the user can manipulate objects on the screen using the mouse.
  * [Chess Game Using Racket’s Pasteboard (part 2)](https://alex-hhh.github.io/2018/10/chess-game-using-racket-s-pasteboard-part-2.html)
  * [Chess Game Using Racket’s Pasteboard (part 3)](https://alex-hhh.github.io/2018/10/chess-game-using-racket-s-pasteboard-part-3.html)

* [Racket, OpenGL, and You](http://zone.dog/braindump/racket_and_opengl/)


## books & papers

* [Realm of Racket](https://www.realmofracket.com) (BOOK/EBOOK)
* [Creating Languages in Racket](http://dl.acm.org/authorize?6529547)  alt: [[Queue](http://dl.acm.org/authorize?6501038)] covers creating a text adventure game as a language creation tutorial 


## Assets

* Characters and tilesets from [gameart2d](https://www.gameart2d.com/freebies.html)
* [Planet Cute Images](https://docs.racket-lang.org/teachpack/2htdpPlanet_Cute_Images.html) The 2htdp/planetcute library contains the Planet Cute art by Daniel Cook (Lostgarden.com).
* https://github.com/thoughtstem/cartoon-assets
* https://github.com/thoughtstem/pzuh-assets
* https://github.com/thoughtstem/kenney-assets

# related

<https://github.com/nitros12/racket-cord> is a Discord library in Racket
