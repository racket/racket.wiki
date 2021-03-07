The [getting-started](https://docs.racket-lang.org/getting-started/index.html) guide covers installation, and learning resources for both beginners and experienced programmers.


Installing and running Racket for the first time on
* Windows: https://youtu.be/PT9hbSFyP1k
* MacOS https://youtu.be/o4-baTdEJWQ


## Getting Racket:

* [Download official Racket](https://download.racket-lang.org) -> includes Linux, MacOS, Windows and UNIX. 
   * The Linux installer is the recommended way to install on Linux and should work on most distributions, including relatively old distributions.
   * Many Linux package managers do not have the latest release: https://repology.org/project/racket/badges
   * [Racket Ubuntu PPA](https://launchpad.net/~plt/+archive/ubuntu/racket) is available on [current Ubuntu versions](https://wiki.ubuntu.com/Releases)
* [[Chromebook Install]] (also PPA based) 
* [Build from source](https://docs.racket-lang.org/racket-build-guide/build.html) 
* [Android](https://github.com/racket/racket/wiki/Android)
* You can also use [[Racket in the Cloud]], but these are either not free, or lack functionality you get with installing Racket and using DrRacket or Racket Mode(on Emacs).

## Configuring your environment/editor

IDE/Editor: 
* DrRacket IDE (included in Racket installer)
* Emacs: [Racket Mode](https://www.racket-mode.com) 
* [[Vim, VSC, Neovim, and many others|IDE's and text editors]]

Environment:
* [[Configure Command Line for Racket]]: set your PATH environment variable so you can use
  *  [`raco`](https://docs.racket-lang.org/raco/index.html) and other Racket command line tools (e.g. `scribble` & `slideshow`)

Once configured you can install any packages you need from the command line; 
* `raco pkg install cover` - A code coverage tool
* `raco pkg install metapict` - The metapict library provides functions and data structures useful for generating picts. The library includes support for points, vectors, Bezier curves, and, general curves.
* `raco pkg install rash` - The Reckless Racket Shell. For interactions and scripting.
 
* `raco pkg install sicp` - SICP Support for DrRacket
* `raco pkg install c` - This package is for writing C programs in DrRacket. 
* `raco pkg install drracket-restore-workspace` - Restore workspace for DrRacket
* [`raco pkg install quickscript-extra`](https://docs.racket-lang.org/quickscript/index.html) - useful scripts that extend DrRacket.
* `raco pkg install DrRacketTheme` - set the background image for DrRacket  menu: `View` -> `Set Background`
* `raco pkg install files-viewer` - a file manager for DrRacket
* `raco pkg install drcomplete` -  [DrComplete](https://github.com/yjqww6/drcomplete) is a set of DrRacket Plugins for better autocompletion.
* `raco pkg install todo-list` - A list of goals + interactive commands for solving them in DrRacket` - Todo List is a DrRacket tool that displays a list of the unwritten parts of a program, as determined by the macros that implement those unwritten parts, as well as providing opportunities to write the unfinished parts of the program with compiler support.
* `raco pkg install chez-runner` - simple plugin to run chez scheme in DrRacket.



When you upgrade Racket: `raco pkg update --all`

### Other tasks
1. `raco setup --doc-index`  rebuild the local copy of the documentation
2. rebuild installed packages e.g. `raco setup -l quickscript-extra`

There is also a [Note to Readers with Lisp/Scheme Experience](https://docs.racket-lang.org/guide/intro.html#%28part._use-module%29) in the Racket Guide.

### MacOS Save Problems

Newer versions of MacOS may run programs with restricted permissions.  Using
DrRacket this usually manifests itself as not being able to save or open files.
This can be fixed by giving DrRacket permission to access your computer by
going to "System Preferences" -> "Security & Privacy" -> "Privacy" -> "Full Disk Access", 
and then making sure "DrRacket" is checked.

## First tasks 
There are various tasks you can attempt to learn Racket; 
* [[Easy bugs to fix]]
* let us know if you have trouble with the [Racket Documentation](https://docs.racket-lang.org): When you find the documentation obscure, _treat it as a documentation bug and report it_ by sending an email with your observations and suggestions to the [Racket mailing list](https://lists.racket-lang.org) or  https://groups.google.com/forum/#!forum/racket-users **This is an important way you can contribute even if you are very new to Racket**
* use http://timb.net/popular-languages.html to find incomplete rosetta-code tasks
* [[Intro Projects]]

## Useful resources:  
* [How to Program Racket: a Style Guide](http://docs.racket-lang.org/style/index.html)
* [Racket Cheat Sheet](http://docs.racket-lang.org/racket-cheat/index.html) 
* [Beautiful Racket: an intro­duc­tion to language-oriented program­ming using Racket](https://beautifulracket.com) 
* [Teach Yourself Racket](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/)(TYR): is a rapid introduction to the basics of programming in full Racket, intended for mature programmers.  
* [Learning Racket](https://github.com/lojic/LearningRacket) by Brian Adkins of Lojic Technologies
* [[IDE's and text editors]] 
* [Tutorial: Creating a Package](https://blog.racket-lang.org/2017/10/tutorial-creating-a-package.html) by Stephen Chang & [Getting Started with packages](https://docs.racket-lang.org/pkg/getting-started.html)
* [Racket dev workflow](https://www.greghendershott.com/2014/11/racket-workflow.html) by [Greg Hendershott](https://www.greghendershott.com/index.html)
* [[API support in Racket]]
* [Portable (USB Stick) Racket for Windows](https://github.com/plicatibu/racket-portable)  
* [Scheme and Racket books](https://erkin.party/scheme/bibliography/)