Racket can run on Android using Termux.

```bash
$ pkg install unstable-repo
$ pkg install racket
```

Termux installing from source:
```bash
$ pkg install git make clang binutils
$ git clone https://github.com/racket/racket --depth=1
$ cd racket
$ git checkout v8.17
$ time make in-place
```