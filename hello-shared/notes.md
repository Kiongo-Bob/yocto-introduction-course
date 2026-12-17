# Notes — hw01-toolchain: cross-compiled app + shared library

## Toolchain

- Host: x86_64 Linux.
- Cross toolchain: Bootlin `aarch64--glibc--stable-2026.08-1`
  (`aarch64-linux-gcc` 15.3.0, glibc), prefix `aarch64-linux-`.
  The Makefile reads the prefix from `CROSS_COMPILE` (default `aarch64-linux-`),
  so the Debian toolchain also works with `make CROSS_COMPILE=aarch64-linux-gnu-`.

## Build command

```bash
# Point at your toolchain (or just have it on PATH already):
export TOOLCHAIN_DIR=/path/to/aarch64--glibc--stable-2026.08-1
export PATH="$TOOLCHAIN_DIR/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
make clean && make
```

The full, ordered command list for building and verifying is in `commands.txt`.
It contains no machine-specific paths: it picks the toolchain from
`CROSS_COMPILE`/`TOOLCHAIN_DIR` if they are set, otherwise from PATH, otherwise
from a Bootlin toolchain found under `$HOME` or `/opt`, and runs as
`bash hello-shared/commands.txt`;
the captured clean build is in `build.log`, and the `file`/`readelf` output is
in `inspect.txt`.

`file` output:

```text
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, not stripped
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, not stripped
```

What the Makefile does:

1. `message.c` → `message.o` compiled with `-fPIC`.
2. `message.o` → `libmessage.so` linked with `-shared -Wl,-soname,libmessage.so`.
3. `main.c` → `main.o`.
4. `main.o` is linked with `-L. -lmessage -Wl,-rpath,'$ORIGIN'` → `hello`.

Both objects depend on `message.h`, so changing the header rebuilds them.
`make clean` removes `hello`, `libmessage.so` and `*.o`.

## Answers

### Which compiler option produces position-independent code, and why is it used for shared-library objects?

`-fPIC`. A shared library is mapped at a different address in each process,
so its code can't rely on fixed absolute addresses. With `-fPIC` the compiler
makes code that addresses things relative to the program counter and reaches
global data and external functions through the GOT/PLT. The dynamic loader only
has to fill in those tables, and the text pages stay read-only and can be
shared by every process that uses the library. On AArch64 the linker also
rejects non-PIC objects in a `-shared` link, because their absolute relocations
can't be used there.

### Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

Cross-compiling only means the compiler *runs* on the x86_64 host. The output
is AArch64 machine code (ELF `e_machine` = AArch64), which an x86_64 CPU can't
execute. It also asks for the target's dynamic loader
(`/lib/ld-linux-aarch64.so.1`) and AArch64 builds of its libraries, which the
host doesn't have. Running it on the PC fails with `Exec format error`, or with
"no such file" for the loader, unless emulation is used. Build platform and
target platform are different things.

### Inspecting the dynamic linkage

- **`NEEDED` entry for the library:** `readelf -d hello` shows
  `(NEEDED) Shared library: [libmessage.so]`. The name comes from the library's
  `SONAME`, set with `-Wl,-soname,libmessage.so`. A second entry,
  `[libc.so.6]`, is the C library.
- **Where `print_message` is undefined and defined:** in `hello`'s dynamic
  symbol table (`readelf --dyn-syms hello`) it is `FUNC GLOBAL DEFAULT UND print_message`,
  which means undefined and resolved at runtime. In `libmessage.so` it is
  `FUNC GLOBAL DEFAULT 11 print_message` at `0x5e0`, size 12, defined in
  section 11 (`.text`) and exported.
- **Which library supplies the C output routine:** `message.c` calls `puts`
  (GCC may turn `printf("...\n")` into `puts` too). In `libmessage.so`, `puts`
  is `UND` (`puts@GLIBC_2.17`), and `readelf -d libmessage.so` lists
  `NEEDED [libc.so.6]`, so glibc's `libc.so.6` supplies it.
- **How the runtime loader finds `libmessage.so` on another machine:**
  `-lmessage` only matters at link time: `-L.` lets the linker find the file on
  the host. At runtime the loader (`/lib/ld-linux-aarch64.so.1`, shown by
  `readelf -l hello` as the program interpreter) searches the binary's
  `DT_RPATH` (if it has no `DT_RUNPATH`), then `LD_LIBRARY_PATH`, then
  `DT_RUNPATH`, then `ld.so.cache` and the default directories (`/lib`,
  `/usr/lib`).

## Runtime-loader choice: `$ORIGIN` runtime search path

`hello` is linked with `-Wl,-rpath,'$ORIGIN'`, so `readelf -d hello` shows
`(RPATH) Library rpath: [$ORIGIN]`. The Bootlin linker writes the older
`DT_RPATH` tag by default. A linker that defaults to `--enable-new-dtags`, like
the Ubuntu host one, writes `DT_RUNPATH` instead. Either works here; the only
difference is that `RPATH` is searched before `LD_LIBRARY_PATH`. When the program runs, the loader
replaces `$ORIGIN` with the directory that holds the `hello` executable. So
when `hello` and `libmessage.so` are copied into the same directory anywhere on
the target, `./hello` works with no environment variables set and with no
absolute path from the host built in.

I chose this over `LD_LIBRARY_PATH` because it is self-contained: no wrapper
script, and no need to remember an environment variable every time the
program runs. In the Makefile `$` is written as `$$`, and the argument is in
single quotes so the shell doesn't expand `$ORIGIN` either.

## Problems solved

- `message.h` had a typo, `void print_message(void):` with a colon, which is a
  compile error. I changed it to a semicolon.
- The Makefile was incomplete and hardcoded `aarch64-linux-gcc`. I rewrote it
  to take the prefix from `CROSS_COMPILE`, with separate PIC/shared-library
  rules, header dependencies and a `clean` target.
- The toolchain wasn't on PATH; I added the Bootlin `bin/` directory (the
  path contains spaces, so it has to be quoted).
- Escaping `$ORIGIN` through both make and the shell: `'$$ORIGIN'`.

## Optional hardware run

Not done: no ARM64 board available.
