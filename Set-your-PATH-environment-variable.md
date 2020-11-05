Hot Tip: [[Set your PATH environment variable]] so you can use [`raco`](https://docs.racket-lang.org/raco/index.html) and other Racket command line functions.

On macOS:

* `sudo sh -c 'echo "/Applications/Racket v7.9/bin" >> /etc/paths.d/racket'`
  (If you have installed a previous version you may want to edit `/etc/paths.d/racket` to remove the old paths. I used `vi` but you may prefer to delete the file with `sudo rm /etc/paths.d/racket` , and recreate it with the above command)
* To use command line tools (`raco`) with a [snapshot](https://snapshot.racket-lang.org)(nightly build) you will also need to run the command `sudo xattr -r -d com.apple.quarantine /Applications/Racket\ v7.9.0.3/`

On Windows 10:

* Add the location of the racket folder to your `Path`(`%Path%`) environment variable. The default location is `C:\Program Files\Racket\`.

* The follow page does a great job of showing all the steps for editing environment variables under Windows, including the `Path`: [https://www.hows.tech/2019/03/how-to-set-environment-variables-in-windows-10.html](https://www.hows.tech/2019/03/how-to-set-environment-variables-in-windows-10.html).