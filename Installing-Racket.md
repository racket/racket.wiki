We provide installers for the latest Racket Distribution(8.7) at <https://download.racket-lang.org>

If you prefer to use your package manager we will endeavour to provide installation instructions below

****

### Fedora Linux

~You can install the COPR package for Racket via~

```
sudo dnf copr enable varlad/???
sudo dnf install ???
```

### Gentoo Linux

Stable version on Racket can be installed by simply emerging `racket`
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

### Void Linux

```
sudo xbps-install ???
```

## Windows

Racket can be installed using … 

**Scoop:**

```
scoop install ???
```

**Chocolatey:**

```
choco install ???
```

**MSYS2:**

```
??  install ???
```

## macOS 

Racket can be installed using …

**HOMEBREW**

```
??? install ???
```

**something else**

```
??? install ???
```
