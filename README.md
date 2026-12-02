# wignix-kernel

The WigNix kernel for the ThinkPad X1 Nano Gen 1 (Tiger Lake) specifically.
Based on Linux 7.3.x . It carries no driver changes; the commits on top are:

## Build fixes

- **kbuild: keep the full version out of the generated autoconf.h** — so
  ccache survives a minor version change.
- **kbuild: fixdep: build with large-file support** — `_FILE_OFFSET_BITS 64`.
- **kbuild: only reference `__clear_pages_unrolled` for built-ins** — wrap
  the KCFI reference in `#ifndef MODULE`.

## Building

```
make defconfig        # or use the X1 Nano config from wignix-packages
make -j$(nproc)
```

The packaged form (config, signing) is the `linux-tiger` template on the
`sandy` branch of `wignix-packages`: its `files/tiger.config` is an
allow-list applied on top of `allnoconfig`, and it compiles the kernel
with `-march=tigerlake`. The kernel is the only part of the system built
for Tiger Lake; the packages are the sandy ones, which this CPU runs
unchanged.
