**How to set your PATH environment variable** so you can use `racket`, [`raco`](https://docs.racket-lang.org/raco/index.html) and other Racket command line functions.

**On macOS:**

* In DrRacket, click on **Help** then **Configure Command Line for Racket…**: This will configure your `$path` environment variable properly.

You can also set the `$path` by configuring `/etc/paths.d/racket` from the command line:
* If you have a single installation of Racket (the default), just type:
`sudo sh -c 'echo "/Applications/Racket v8.0/bin" > /etc/paths.d/racket'`

* If you have multiple installations of Racket (unusual), type instead:
`sudo sh -c 'echo "/Applications/Racket v8.0/bin" >> /etc/paths.d/racket'`
but you may wish to edit the file `/etc/paths.d/racket` to remove obsolete paths.

* If you prefer the command line, you can do `sudo sh -c 'echo "/Applications/Racket v8.0/bin" >> /etc/paths.d/racket'`
  (If you have installed a previous version you may want to edit `/etc/paths.d/racket` to remove the old paths. I used `vi` but you may prefer to delete the file with `sudo rm /etc/paths.d/racket`, and recreate it with the above command)

Note 1: `sudo xattr -r -d com.apple.quarantine /Applications/Racket v8.0/` can be used if there is a signing problem.

Note 2: If you have installed Racket via [homebrew](https://brew.sh/), you shouldn't have anything to do.

**On Windows 10:**

* Racket 8.1 or later: In DrRacket, click on **Help** then **Configure Command Line for Racket…**: This will configure your `PATH` environment variable properly.

* Racket 8.0 or earlier: Add the location of the racket folder to your `%Path%` environment variable. The location is probably `C:\Program Files\Racket\`. If you don't know how to do that, [follow these steps](https://beautifulracket.com/setting-the-windows-path.html).

**On Linux:**

* Ubuntu/Debian: If you have installed Racket via `apt` or the Software Center, or if you chose a Unix-style distribution, you shouldn't have anything to do.

* Otherwise, on Ubuntu, follow [these instructions](https://askubuntu.com/questions/3744/how-do-i-modify-my-path-so-that-the-changes-are-available-in-every-terminal-sess/3757#3757).

* For other Linux users, you probably know what to do. 

