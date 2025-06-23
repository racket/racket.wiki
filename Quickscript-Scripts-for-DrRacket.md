<!-- DO NOT EDIT THE TITLE OF THIS PAGE: it will break links -->

A collection of scripts for DrRacket's [Quickscript](https://github.com/Metaxal/quickscript). 

Scripts can be install either by installing a package, or fetched from a url with `url2script` for single-file scripts, or merely copy/pasted in a new script.

## Packages of several scripts

Below is a list of packages that contain multiple scripts. You can install them with `raco pkg install` or from `File|Install package…` in DrRacket. You can disable the scripts you don't want from the Script Library. You can also configure them with [shadow scripts](https://docs.racket-lang.org/quickscript/index.html#%28part._.Shadow_scripts%29).

* [quickscript-extra](https://pkgs.racket-lang.org/package/quickscript-extra): package with many scripts
* [Quickscript Competition 2020](https://pkgs.racket-lang.org/package/quickscript-competition-2020): package with many scripts
* [Dexter's quickscripts](https://pkgs.racket-lang.org/package/dexter-quickscripts): a personal collection

## Standalone scripts

To install the following scripts, you have 2 options:
1. In DrRacket, do **Scripts | Manage | New script…**, type a name for the script and save. This creates a new quickscript with a default template. Replace the template with the code of the script below. Reload the menu.
2. Install the `quickscript-extra` package (see [above](#packages-of-several-scripts)) to obtain `url2script`. Then, to install any of the scripts below, just copy the url of the script (right-click on the link), then click in DrRacket on `Scripts|url2script|Fetch script…` and paste in the url.

* [classify-position](https://gist.github.com/Metaxal/6a25ca345e829a65a0bcfa3db3d5a82f) (for debugging purposes)
* [move-line up/down](https://gist.github.com/Metaxal/77f5f33d558b0739ee6eff27e1d4f62e)
* [delete-line](https://gist.github.com/StevenKW/362707021bfe42bd5389aa5bce16d550)
* [clipboard->text+url](https://gist.github.com/Metaxal/66bfe03ea875100933fea017187c8a1c)
* [interactions2pdf](https://gist.github.com/Metaxal/8e22dcdd48cefb61fcd843e02b345493)
* [print-editor](https://gist.github.com/Metaxal/0b65f604bb7c7f5a446e7ad22fff85a2)
* [rename current file](https://gist.github.com/Metaxal/31859c787804b4e40a1b2154172edcc3)
* [open multiple files at once](https://gist.github.com/Metaxal/3ed323747e1af0bd4df5acd56b03b45e)
* [new file in same directory](https://gist.github.com/Metaxal/e66dc7bdfadd3002252ddb5caecae124)
* [workspaces](https://gist.github.com/Metaxal/f5ea8e94b802eac947fe9ea72870624b)
* [save-and-run](https://gist.github.com/Metaxal/2f4a301af488448c9f26a5bf10b1c4c5)
* [fix-true-false](https://gist.github.com/Metaxal/52ec3ee6fc43b0e8917d19c3daf2c57b)
* [join-lines](https://gist.github.com/maueroats/4482d93ea4d33332d14e427b491e6f4a)
* [remove-trailing-spaces](https://gist.github.com/Metaxal/971e7a4d3098ac45930381beb02f8892)
* [string2unicode](https://gist.github.com/Metaxal/c328dca7849018388f792094f8e0895c) (needs the `text-block` and `search-list-box` packages)
* [move-tab-to-new-window](https://gist.github.com/Metaxal/bfef2b3ee77f3e40aa449d87851dbf81)
* [transform-s-exp](https://gist.github.com/Metaxal/cb9ba6d6a8214ef5f092fd82e83c32ff) (example to customize)
* [rename-identifier](https://gist.github.com/Metaxal/a9dc34faaff4ec7e3c7872b63cc1b76f)
* [reopen-last-tab](https://gist.github.com/Metaxal/56d288626574debac24b41fb0232bbe1)
* [debug-tool](https://gist.github.com/Metaxal/5c91eddafb86bb0c06b4d8322ad53045)
* [command-palette](https://gist.github.com/Metaxal/d06f50a2534ca229309e71a2d244a912) (needs the `search-list-box` package)
* [Insert](https://gist.github.com/spdegabrielle/a6c1dc432599591bb7808c01ec04cfdb): Insert characters for [Qi](https://docs.racket-lang.org/qi/index.html): A Functional, Flow-Oriented DSL
* [CommonMark render](https://gist.github.com/Metaxal/4755dff3f47d76f616736d5abf83e810): Render your README.md from DrRacket into the browser (requires `commonmark`)
* [select-send-sexpr](https://gist.github.com/Metaxal/9f313c17269f9cbcc95f614385309fb8): Select the current s-expression or send it to the interactions window
* [Open recent](https://gist.github.com/Metaxal/0bbd874891442aad78fbd0c08a329cd9): Open one or several recently opened files (requires `search-list-box`)
* [fmt](https://gist.github.com/Metaxal/f45ea1a893a1bdedaadbeafd11144e3d): Reformat (and not just reindent). Requires [fmt](https://github.com/sorawee/fmt) (`raco pkg install fmt`)
* [Rectangle selection](https://gist.github.com/Metaxal/5860b23973b99aac247ed998136a0fd4): Select text in DrRacket as a rectangle. Useful to copy/delete some columns of a table for example ([explanatory pictures](https://gist.github.com/Metaxal/5860b23973b99aac247ed998136a0fd4?permalink_comment_id=4328588#gistcomment-4328588))
* [Remove trailing spaces on save](https://gist.github.com/Metaxal/2628c2d4909cee135e5f6dd8254602a0). Requires Racket 8.10.3 (quickscript hooks).
* [Newline, keep comments](https://gist.github.com/Metaxal/0b1dd0176f9d4700e68a14eba1ceff2a) Press Ctrl-Enter to move code to the right of the cursor but not line comments to the next line
* [Just one space](https://gist.github.com/sogaiu/4a33ab18ef707fba9f60367bd767d9bb) - Emulation of Emacs' [just-one-space](https://doc.endlessparentheses.com/Fun/just-one-space.html) command
* [Exports](https://gist.github.com/Metaxal/b45c16c22ff9986977f47408a01d0c47) - See and navigate exports of the module name under the cursor (e.g., in a `require` line)

* [add yours here] …
<!--
Any script on gist, gitlab snippets, pastebin, pasterack, or any link to raw code can be imported by url2script.
-->

## Other standalone scripts

Below is a list of scripts that can't be installed with url2script. So you'll have to do the copy/pasting work yourself.

* [Plot Selection](https://github.com/Metaxal/quickscript-extra/issues/1) (in progress) 
* [add yours here] …
