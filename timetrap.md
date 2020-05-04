# timetrap

https://github.com/samg/timetrap

## Installation

```
gem environment
```


Supress:

Insecure world writable



#!/bin/bash
(ruby.orig "$@" 3>&1 1>&2 2>&3 | grep -v 'Insecure world writable dir'; exit ${PIPESTATUS[0]}) 3>&1 1>&2 2>&3