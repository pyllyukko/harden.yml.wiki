Hardening flags
---------------

To protect against various threats, it would be good to harden at least some binaries and libraries with various memory protections / binary hardening.

The following technologies should be considered:

* [Relocation Read-Only (RELRO)](https://trapkit.de/articles/relro/)
* [Position-independent executable (PIE)](https://en.wikipedia.org/wiki/Position-independent_code#Position-independent_executables)
* [Stack canaries](https://en.wikipedia.org/wiki/Buffer_overflow_protection#GNU_Compiler_Collection_.28GCC.29)
    * `-fstack-protector` < `-fstack-protector-strong` < `-fstack-protector-all`
    * `--param=ssp-buffer-size=4`
    * Do note that when you're checking binary protections with [checksec.sh](https://www.trapkit.de/tools/checksec/) against `strip`ped bins, `checksec.sh` is unable to find the `__stack_chk_fail` with `readelf -s` as the symbol table section (`.symtab`) has been removed and it will print `No canary found`. You can use `rabin2 -I file | grep '^canary'` instead.
    * [fstack-protector](https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/2025-1/fstack-protector.html)
    * ["Strong" stack protection for GCC](https://lwn.net/Articles/584225/) February 5, 2014
* [Source Fortification](https://www.gnu.org/software/libc/manual/html_node/Source-Fortification.html)
    * [-D\_FORTIFY\_SOURCE=2](https://gcc.gnu.org/ml/gcc-patches/2004-09/msg02055.html) 21 Sep 2004
    * gcc (GCC) 11.2.0 & glibc 2.33: `warning: #warning _FORTIFY_SOURCE > 2 is treated like 2 on this platform [-Wcpp]`
    * [A new builtin provides enhanced buffer size detection](https://developers.redhat.com/articles/2022/09/17/gccs-new-fortification-level#1__a_new_builtin_provides_enhanced_buffer_size_detection) (`_FORTIFY_SOURCE=3` in GCC 12) September 17, 2022
    * [Enhance application security with FORTIFY\_SOURCE](https://www.redhat.com/en/blog/enhance-application-security-fortifysource) March 26, 2014
    * [Broadening compiler checks for buffer overflows in \_FORTIFY\_SOURCE](https://developers.redhat.com/blog/2021/04/16/broadening-compiler-checks-for-buffer-overflows-in-_fortify_source) April 16, 2021
    * [Security Technologies: FORTIFY\_SOURCE](https://www.redhat.com/en/blog/security-technologies-fortifysource) September 26, 2018
    * You can check for the fortified functions with `rabin2 -i file | gawk 'NR<3 || $5 ~ /_chk$/{print}'`
* [-ftrivial-auto-var-init=zero](https://gcc.gnu.org/pipermail/gcc-patches/2021-February/565514.html) (not available in the GCC version currently packaged in Slackware 15.0)
* [-fstack-clash-protection](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html#index-fstack-clash-protection)
    * "Most targets do not fully support stack clash protection."
    * [Stack clash mitigation in GCC, Part 3](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)
        * [The Stack Clash](https://www.qualys.com/2017/06/19/stack-clash/stack-clash.txt)
    * [Bringing Stack Clash Protection to Clang / X86 — the Open Source Way](https://blog.llvm.org/posts/2021-01-05-stack-clash-protection/)
* [-fcf-protection](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html#index-fcf-protection)
    * "The value `full` is an alias for specifying both `branch` and `return`."
    * "Currently the x86 GNU/Linux target provides an implementation based on [Intel Control-flow Enforcement Technology (CET)](https://www.intel.com/content/www/us/en/developer/articles/technical/technical-look-control-flow-enforcement-technology.html)."
    * [Complex Shadow-Stack Updates (Intel® Control-Flow Enforcement Technology)](https://software.intel.com/sites/default/files/managed/4d/2a/control-flow-enforcement-technology-preview.pdf)
    * [Control-flow Enforcement Technology (CET) Shadow Stack](https://www.kernel.org/doc/html/next/x86/shstk.html)
        * `readelf -n <application> | grep -a SHSTK`
* [-fhardened](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html#index-fhardened)
    * "When the system glibc is older than 2.35, `-D_FORTIFY_SOURCE=2` is used instead."
        * Slackware 15.0 has glibc 2.33
* `-Wformat-security`
    * [What is -Wformat-security](https://fedoraproject.org/wiki/Format-Security-FAQ#What_is_-Wformat-security)
* `-fplugin=annobin` (when you have [Annobin](https://sourceware.org/annobin/))
    * The readelf program can be used to examine the notes: `readelf --notes --wide <file>`
* `-mbranch-protection`

This can be achieved by using something like the following in SlackBuilds:

```
SLKCFLAGS="-O2 -fPIC -fPIE -pie -Wl,-z,relro,-z,now -fstack-protector-all -fstack-clash-protection -fcf-protection=full -D_FORTIFY_SOURCE=2 -D_GLIBCXX_ASSERTIONS"
```

### Position-independent executable (PIE)

Some packages can not be built with PIE, when they try to build shared libraries with it, and you can see the build failing for example like this:

```
building shared krb5support library (0.1)
set -x; objlist=`set -x && perl -p -e 'BEGIN { $SIG{__WARN__} = sub {die @_} }; $e=$ARGV; $e =~ s/OBJS\...$//; s/^/ /; s/ $//; s/ / $e/g;' OBJS.SH` && gcc -shared -fPIC -Wl,-h,libkrb5support.so.0 -Wl,--no-undefined -o libkrb5support.so.0.1 $objlist -Wl,--enable-new-dtags -Wl,-rpath -Wl,/usr/lib64 -L../../lib -lkeyutils -lresolv  -ldl  -Wl,--version-script binutils.versions 
++ set -x
++ perl -p -e 'BEGIN { $SIG{__WARN__} = sub {die @_} }; $e=$ARGV; $e =~ s/OBJS\...$//; s/^/ /; s/ $//; s/ / $e/g;' OBJS.SH
+ objlist=' threads.so init-addrinfo.so plugins.so errors.so k5buf.so gmt_mktime.so fake-addrinfo.so utf8.so utf8_conv.so zap.so path.so base64.so json.so hex.so hashtab.so bcmp.so strerror_r.so dir_filenames.so strlcpy.so'
+ gcc -shared -fPIC -Wl,-h,libkrb5support.so.0 -Wl,--no-undefined -o libkrb5support.so.0.1 threads.so init-addrinfo.so plugins.so errors.so k5buf.so gmt_mktime.so fake-addrinfo.so utf8.so utf8_conv.so zap.so path.so base64.so json.so hex.so hashtab.so bcmp.so strerror_r.so dir_filenames.so strlcpy.so -Wl,--enable-new-dtags -Wl,-rpath -Wl,/usr/lib64 -L../../lib -lkeyutils -lresolv -ldl -Wl,--version-script binutils.versions
/usr/bin/ld: utf8_conv.so: warning: relocation against `krb5int_utf8_mintab' in read-only section `.text'
/usr/bin/ld: threads.so: relocation R_X86_64_PC32 against symbol `stderr@@GLIBC_2.2.5' can not be used when making a shared object; recompile with -fPIC
/usr/bin/ld: final link failed: bad value
collect2: error: ld returned 1 exit status
make[2]: *** [Makefile:925: libkrb5support.so.0.1] Error 1
make[2]: Leaving directory '/tmp/krb5-1.21.3/src/util/support'
make[1]: *** [Makefile:857: all-recurse] Error 1
make[1]: Leaving directory '/tmp/krb5-1.21.3/src/util'
make: *** [Makefile:1521: all-recurse] Error 1
```

In these cases you need to remove the `-fPIE -pie` from `SLKCFLAGS`.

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

### TODO

* `ldd` all the bins and find the most common libraries to harden.

Checking binaries
-----------------

### checksec

You can use [checksec.sh](https://www.trapkit.de/tools/checksec/) to check binary hardenings. Do note, that the stack canary check will not work for `strip`ped binaries, as the symbols do not exist and `checksec.sh` tries to look for `__stack_chk_fail` (in `.dynstr` section).

#### Modern checksec

A fork from checksec that is currently maintained is available here: <https://github.com/slimm609/checksec>.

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

### GEF

[GEF](https://github.com/hugsy/gef) has a [checksec command](https://hugsy.github.io/gef/commands/checksec/).

References
----------

* <https://wiki.debian.org/Hardening#Environment_variables>
* [Determining Programs to Immunize](https://www.novell.com/documentation/apparmor/apparmor201_sp10_admin/data/bx5bkfq.html)
* [-fstack-protector-strong](https://outflux.net/blog/archives/2014/01/27/fstack-protector-strong/)
* [Using the GNU Compiler Collection (GCC): Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html#Code-Gen-Options)
* [Hardened compilation flags](https://madaidans-insecurities.github.io/guides/linux-hardening.html#hardened-compilation-flags)
* <https://gcc.gnu.org/onlinedocs/gccint/target-macros/stack-layout-and-calling-conventions/stack-smashing-protection.html>
* [Learning Linux Binary Analysis](https://www.packtpub.com/en-us/product/learning-linux-binary-analysis-9781782167105)
* [Use compiler flags for stack protection in GCC and Clang](https://developers.redhat.com/articles/2022/06/02/use-compiler-flags-stack-protection-gcc-and-clang)
* [Hardening](https://wiki.debian.org/Hardening)
    * "Prior to GCC 4.9, `-fstack-protector --param ssp-buffer-size=4` is used to cover functions that defines a 4 or more byte local character array, which is an okay balance for security and performance. For those who want to protect all the functions then `-fstack-protector-all` is recommended."
* [-fstack-protector-strong](https://outflux.net/blog/archives/2014/01/27/fstack-protector-strong/)
    * "the default (`-fstack-protector`), only includes the canary code when a function defines an 8 (`--param=ssp-buffer-size=`**N**, N=8 by default) or more byte local character array"
    * "Various distributions ended up lowering their default `--param=ssp-buffer-size` option down to 4, since there were still cases of functions that should have been protected but the conservative gcc upstream default of 8 wasn’t covering them."
    * "However, even with the increased function coverage, there are rare cases when a stack overflow happens on other kinds of stack variables. To handle this more paranoid concern, `-fstack-protector-all` was defined to add the canary to **all** functions."
* [Compiler Options Hardening Guide for C and C++](https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html)
* LQ thread: [Hardening options for C and C++ in Slackware](https://www.linuxquestions.org/questions/slackware-14/hardening-options-for-c-and-c-in-slackware-4175731697/)
* [What’s new in security for Ubuntu 24.04 LTS?](https://ubuntu.com/blog/whats-new-in-security-for-ubuntu-24-04-lts) (the Binary hardening section)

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

### rpath

* <https://security.stackexchange.com/questions/161799/why-does-checksec-sh-highlight-rpath-and-runpath-as-security-issues/165762#165762>:
    * [RPATH issue](https://wiki.debian.org/RpathIssue)
* [rpath security issues (SSA:2024-275-03)](http://www.slackware.com/security/viewer.php?l=slackware-security&y=2024&m=slackware-security.365300)

Signing
-------

Signing binaries with either `elfsign` or `bsign`? Apparently `bsign` doesn't work against 64-bit binaries

## Look into

* <https://github.com/struct/mms>: `ld -z now`
* [-static-pie](https://gcc.gnu.org/onlinedocs/gcc-9.3.0/gcc/Link-Options.html#Link-Options)
* Check the hardening flags in [goom.SlackBuild](https://github.com/SlackBuildsOrg/slackbuilds/blob/6514141efa7dbbcf0c24edfb08964319c15e6ec1/multimedia/goom/goom.SlackBuild#L56)
