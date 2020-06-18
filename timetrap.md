
https://github.com/samg/timetrap

## Installation

```bash
sudo apt install ruby-full
sudo apt install sqlite3 libsqlite3-dev
sudo gem install timetrap

ln -s /c/Users/philipf/Dropbox/timetrap/.timetrap.db ~/.timetrap.db


## Install formatters (optional)
git clone git://github.com/samg/timetrap_formatters ~/.timetrap

```
## Enable auto completion

Find location of completion files
Use `gem environment` to find gems path.\
Should be something like: `/var/lib/gems/2.7.0/gems/timetrap-1.15.2/completions/zsh`

Add to `.zshrc`:

## Aliases

```bash
alias td='t today all -v'
```

```zsh
fpath=(/var/lib/gems/2.7.0/gems/timetrap-1.15.2/completions/zsh $fpath)

autoload -Uz compinit
compinit
```

## Suppress: Insecure world writable on WSL

``` bash
#!/bin/bash
(ruby.orig "$@" 3>&1 1>&2 2>&3 | grep -v 'Insecure world writable dir'; exit ${PIPESTATUS[0]}) 3>&1 1>&2 2>&3
```