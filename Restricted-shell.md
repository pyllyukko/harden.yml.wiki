:construction: UNDER CONSTRUCTION :construction:

Related issue: [#31](https://github.com/pyllyukko/harden.yml/issues/31)

## PATH

Running `rbash -c /bin/bash` naturally doesn't work, but `rbash -c bash` will work when `bash` is in `PATH`.

Bash's builtin `PATH`:

* <https://github.com/bminor/bash/blob/master/variables.c#L552>
* <https://github.com/bminor/bash/blob/6794b5478f660256a1023712b5fc169196ed0a22/config-top.h#L63-L67>

## Shell escapes

* Use `rvim` instead of `vim`
    * And `rview` instead of `view`
* `LESSSECURE`