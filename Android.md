# Install with [termux](https://termux.dev/en/) package

```bash
$ pkg install unstable-repo
$ pkg install racket
```

# Compile from source:
on your android device, install [termux](https://termux.dev/en/) and run these commands:
```bash
$ pkg install git make clang binutils fontconfig libcairo pango 
$ git clone https://github.com/racket/racket --depth=1
$ cd racket
$ git checkout stable
$ time make in-place
$ ./racket/bin/racket
```
The binary will be located at `racket/racket/bin/racket`