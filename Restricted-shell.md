:construction: UNDER CONSTRUCTION :construction:

* Related issue: [#31](https://github.com/pyllyukko/harden.yml/issues/31)
* [Escaping Restricted Linux Shells](https://www.sans.org/blog/escaping-restricted-linux-shells/)
* [The Restricted Shell](https://www.gnu.org/software/bash/manual/html_node/The-Restricted-Shell.html)

[chsh(1) — Linux manual page](https://www.man7.org/linux//man-pages/man1/chsh.1@@shadow-utils.html):

> An account with a restricted login shell may not change her login shell. For
> this reason, placing /bin/rsh in /etc/shells is discouraged since accidentally
> changing to a restricted shell would prevent the user from ever changing her
> login shell back to its original value.

<https://github.com/shadow-maint/shadow/blob/77eb67d4a83600febf326b4551949ce5e71e5a34/src/chsh.c#L124-L136>:

```C
/*
 * is_restricted_shell - return true if the shell is restricted
 *
 */
static bool is_restricted_shell (const char *sh)
{
    /*
     * Shells not listed in /etc/shells are considered to be restricted.
     * Changed this to avoid confusion with "rc" (the plan9 shell - not
     * restricted despite the name starting with 'r').  --marekm
     */
    return !shell_is_listed (sh);
}
```

## PATH

Running `rbash -c /bin/bash` naturally doesn't work, but `rbash -c bash` will work when `bash` is in `PATH`.

Bash's builtin `PATH`:

* <https://github.com/bminor/bash/blob/master/variables.c#L552>
* <https://github.com/bminor/bash/blob/6794b5478f660256a1023712b5fc169196ed0a22/config-top.h#L63-L67>

## Shell escapes

### Known

* `env`
* `find` (`-exec`)
* [Learning the vi Editor: Shell escape](https://en.wikibooks.org/wiki/Learning_the_vi_Editor/Details#Shell_escape)

### Protections

* Use `rvim` instead of `vim`
    * And `rview` instead of `view`
* `LESSSECURE`