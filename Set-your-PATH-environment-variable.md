Hot Tip: [[Set your PATH environment variable]] so you can use [`raco`](https://docs.racket-lang.org/raco/index.html) and other Racket command line functions.

On macOS:

* The menu item to configure Mac OS `$path` is in the "Help" menu: "Configure Command Line for Racket...".

* you cal also do this manually with `sudo sh -c 'echo "/Applications/Racket v8.0/bin" >> /etc/paths.d/racket'`
  (If you have installed a previous version you may want to edit `/etc/paths.d/racket` to remove the old paths. I used `vi` but you may prefer to delete the file with `sudo rm /etc/paths.d/racket`, and recreate it with the above command)

NB `sudo xattr -r -d com.apple.quarantine /Applications/Racket v8.0/` can be used if there is a signing problem.

On Windows 10:

* Add the location of the racket folder to your `Path`(`%Path%`) environment variable. The default location is `C:\Program Files\Racket\`.

* The follow page does a great job of showing all the steps for editing environment variables under Windows, including the `Path`: [https://www.hows.tech/2019/03/how-to-set-environment-variables-in-windows-10.html](https://www.hows.tech/2019/03/how-to-set-environment-variables-in-windows-10.html).
