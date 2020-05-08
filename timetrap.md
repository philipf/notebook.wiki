
https://github.com/samg/timetrap

## Installation

```bash
sudo apt install ruby-full
sudo apt install libsqlite3-dev
sudo gem install timetrap
```

```
gem environment
```


Suppress:

Insecure world writable


``` bash
#!/bin/bash
(ruby.orig "$@" 3>&1 1>&2 2>&3 | grep -v 'Insecure world writable dir'; exit ${PIPESTATUS[0]}) 3>&1 1>&2 2>&3
```