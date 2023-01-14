We provide installers for the latest Racket Distribution(8.7) at <https://download.racket-lang.org>

If you prefer to use your package manager we will endeavour to provide installation instructions below

****


### Gentoo Linux

Stable version of Racket can be installed by simply emerging `racket`
(you can also specify the category (`dev-scheme`), in case 
any other package, in a different category, is named `racket`).

```bash
emerge --ask racket
```

To install the latest, and possibly unstable, version of Racket
either specify a particular version to install 
or configure `/etc/portage/package.accept_keywords`.

Here is a quick 1st approach one-liner:

```bash
emerge --ask --autounmask --autounmask-write =dev-scheme/racket-8.7
```  
to be also considered is the [racket overlay](https://gitlab.com/gentoo-racket/gentoo-racket-overlay), which can be enabled via eselect-repository:
```bash
eselect repository enable racket-overlay
``` 
don't forget to sync it the overlay and follow the README.

### OpenSUSE
openSUSE Tumbleweed: src-oss
```
zypper install racket
```

### Ubuntu
Ubuntu 23.04: lunar/universe
```
apt install racket
```

### Void Linux

```
?????
```

## Windows

~Racket can be installed using … ~

**~Scoop:~**

```
???
```

**~Chocolatey:~**

```
choco install ???
```

## MacOS 

**Recommended**

The recommended way of installing Racket is to use an installer
from https://download.racket-lang.org/ . This installer is always 
up-to-date and well-tested.

**Homebrew**

Racket can also be installed using Homebrew. 
If you do choose Homebrew, we recommend using the full distribution.

The full Racket distribution is available as a cask:
```
brew install --cask racket
```

To install a version built from source: 
```
brew install minimal-racket
```
but as its name suggests this is a minimal build without documentation and DrRacket.
The minimal distribution is mainly for servers.