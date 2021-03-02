Someone handed you a Racket program, but you don't know Racket and you have no idea what to do? Read on.

If you are using Linux, or if you are comfortable with the command line, you can skip to [here](#command-line-users).

## Graphical interface users

### 1. Installation

First, download Racket: https://download.racket-lang.org

Start the DrRacket IDE:
* **Windows:** Click on the Windows menu and enter `drracket` in the search box.
* **MacOS X:** DrRacket is in the **Applications** folder. Otherwise, open Spotlight (Cmd+space) and enter `drracket`.

### 2. Option 1: You were handed out a single file, say `my-program.rkt`

Save the file `my-program.rkt` somewhere in your home directory.
Then, in DrRacket, click on `File | Open…` and look for `my-program.rkt`.

Now, click on `Run` or press F5. If nothing happens or if you see an error in red, either you should reach out to the person who handed you the program,
or, if there's a corresponding website, look for more instructions there.

If it works however, and you intend to run the program multiple times, you don't need to open DrRacket every time you want to run this program though.
* **Windows:** In the Windows File Explorer, look for `my-program.rkt`, right click on it, and associate it with the `racket.exe` executable, which is found usually in `C:\Program Files\Racket`.
* **MacOS X:** _please someone fill this in_

### 2. Option 2: You were told to try out the package named `a-cool-game` (say)

Once DrRacket is started, click on `File | Install package…` then type in the name of the package, like `a-cool-game`, and click on `Install`.
Wait for the installation to finish. Depending on the package it can take a few seconds to a few minutes. 

Then click on `Close`.

If the package has a README, you should follow the instructions there to run it. If no instruction is given, perhaps the following will work.

In DrRacket, you should see two panels.
In the top panel, type the following, replacing `a-cool-game` with the actual package name:
```racket
#lang racket
(require a-cool-game)
```
and click on the Run button (top right) or press F5.

If nothing happens, you'll have to look for more information on the package's website about how to use it.

If it works however, you don't need to start DrRacket each time you want to start `a-cool-game`.
* **Windows:** XXX
* **MacOS X:** XXX

**TODO**: _How to make a launcher without going through DrRacket?_
_On Windows for example, one can right-click on a racket file then select a program and choose the racket executable in `C:\Program Files\Racket\racket.exe`._
_But this doesn't work well when installing a package, as the latter is hidden in the hierarchy._



## Command line users

### 1. Install Racket

Download Racket: https://download.racket-lang.org

Note for Linux users: The file to download is a `.sh`. Once downloaded, you can 

### 2. Setting up PATH

* Windows: Follow [these instructions](https://beautifulracket.com/setting-the-windows-path.html)
* MacOS X: Follow [these instructions](https://beautifulracket.com/setting-the-mac-os-path.html)
* Linux:
  * If you have chosen a Unix-style installation, you shouldn't have anything to do.
  * Otherwise, on Ubuntu, try [these instructions](https://askubuntu.com/a/3757/48734). For other Linux, you probably know what to do.

### 3. Option 1: You were handed out a single file, say `my-program.rkt`

Save `my-program.rkt` somewhere in your home directory.
Open a terminal, `cd` to the corresponding directory then enter:
```shell
racket my-program.rkt
```

And voilà. If it doesn't work, you should reach out to the person who handed you the file.

### 3. Option 2: You were told to try out the package named `a-cool-game` (say)

First, install the package (and its dependencies):
```shell
raco pkg install --auto --update-deps a-cool-game
```
Then just run it:
```shell
racket -l a-cool-game
```

And voilà. If it doesn't work, there should be instructions on the corresponding website about how to use this package.


