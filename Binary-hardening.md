To protect against various threats, it would be good to harden at least some binaries and libraries with various memory protections / binary hardening.

The following technologies should be considered:

* [RELRO](https://tk-blog.blogspot.fi/2009/02/relro-not-so-well-known-memory.html)
* [PIE](https://en.wikipedia.org/wiki/Position-independent_code#Position-independent_executables)
* [Stack canaries](https://en.wikipedia.org/wiki/Buffer_overflow_protection#GNU_Compiler_Collection_.28GCC.29)
    * `-fstack-protector` < `-fstack-protector-strong` < `-fstack-protector-all`
    * `--param=ssp-buffer-size=4`
    * Do note that when you're checking binary protections with [checksec.sh](https://www.trapkit.de/tools/checksec/) against `strip`ped bins, `checksec.sh` is unable to find the `__stack_chk_fail` with `readelf -s` as the symbol table section (`.symtab`) has been removed and it will print `No canary found`. You can use `rabin2 -I file | grep '^canary'` instead.
* [-D\_FORTIFY\_SOURCE=2](https://gcc.gnu.org/ml/gcc-patches/2004-09/msg02055.html)
* [-ftrivial-auto-var-init=zero](https://gcc.gnu.org/pipermail/gcc-patches/2021-February/565514.html) (not available in the GCC version currently packaged in Slackware 15.0)
* `-fstack-clash-protection`

This can be achieved by using something like the following in SlackBuilds:

```
SLKCFLAGS="-O2 -fPIC -fPIE -pie -Wl,-z,relro,-z,now -fstack-protector-all --param=ssp-buffer-size=4 -D_FORTIFY_SOURCE=2"
```

Which binaries
--------------

Here's some thoughts about which binaries should/could be hardened:

* SSH (hardened by default)
* Communication clients:
    * irssi (has canary, but no RELRO & PIE)
    * Pidgin
    * BitTorrent clients
    * Mail
        * mutt
        * Postfix
        * Dovecot
* Libraries
    * OpenSSL
    * GnuTLS
    * gpgme
* gpg
* git
* coreutils
* Archiving tools:
    * tar
    * bzip2
    * rar
* Tools that are used against binaries etc.
    * less
    * strings
    * file
    * \*sum
    * hexdump
* PDF readers
* Traffic analyzers (tcpdump, wireshark)
* Clamav
* wget/curl
* SUID binaries
    * `sudo`
* Apache/PHP
* krb5
* OpenLDAP
* PAM

Checking binaries
-----------------

You can use [checksec.sh](https://www.trapkit.de/tools/checksec/) to check binary hardenings. Do note, that the stack canary check will not work for `strip`ped binaries, as the symbols do not exist and `checksec.sh` tries to look for `__stack_chk_fail` (in `.dynstr` section).

### radare2

You can use [radare2](https://rada.re/n/radare2.html) to check hardenings:

```
$ rabin2 -I $(which ssh) | grep '^\(canary\|nx\|pic\|relro\|rpath\)\b'
canary   true
nx       true
pic      true
relro    full
rpath    NONE
```

### TODO

`ldd` all the bins and find the most common libraries to harden.

Links
-----

* <https://wiki.debian.org/Hardening#Environment_variables>
* [Determining Programs to Immunize](https://www.novell.com/documentation/apparmor/apparmor201_sp10_admin/data/bx5bkfq.html)
* [-fstack-protector-strong](https://outflux.net/blog/archives/2014/01/27/fstack-protector-strong/)
* <https://security.stackexchange.com/questions/161799/why-does-checksec-sh-highlight-rpath-and-runpath-as-security-issues/165762#165762>:
    * [RPATH issue](https://wiki.debian.org/RpathIssue)
* [Using the GNU Compiler Collection (GCC): Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html#Code-Gen-Options)
* [Hardened compilation flags](https://madaidans-insecurities.github.io/guides/linux-hardening.html#hardened-compilation-flags)
* <https://gcc.gnu.org/onlinedocs/gccint/target-macros/stack-layout-and-calling-conventions/stack-smashing-protection.html>
* [Learning Linux Binary Analysis](https://www.packtpub.com/en-us/product/learning-linux-binary-analysis-9781782167105)

[Secure Code Partitioning With ELF binaries, aka. SCOP](http://bitlackeys.org/papers/secure_code_partitioning_2018.txt):

> A Secure ELF binary should have the following mitigations applied:
> 
> * RELRO                 gcc -Wl,-z,relro,-z,now
> * SCOP                  gcc -Wl,-z,code-separation
> * PIE (Full ASLR)       gcc -fPIC -pie
> * Stack Canaries        gcc -fstack-protector
> * PaX mprotect(2)       paxctl -M
> 
> Do not forget that statically linked executables do not officially support
> PIE or RELRO, but have had some solutions proposed in the paper "ASLR and
> RELRO protection for statically linked executables"

Signing
-------

Signing binaries with either `elfsign` or `bsign`? Apparently `bsign` doesn't work against 64-bit binaries

## Look into

* <https://github.com/struct/mms>: `ld -z now`
* [-static-pie](https://gcc.gnu.org/onlinedocs/gcc-9.3.0/gcc/Link-Options.html#Link-Options)
