# wignix-kernel

The WigNix kernel for the ThinkPad W520 specifically (branch `sandy`; the
other machines' kernels are on their own branches, listed below).
Based on Linux 7.3.x. Notable commits on top are:

## nouveau / W520 (Fermi)

- **drm/nouveau: W520 reclock, low voltage, context-switch firmware,
  copy-engine fix** — memory runs at 900 MHz; the engine level follows
  the power source (0f on mains, 07 on battery); every level runs at the
  lowest level's voltage (0.83 V) by default. Uses NVIDIA's graphics
  context-switch firmware when present and gives each channel its own
  ZCULL save buffer. Fixes the built-in copy-engine image to set the
  control bit that makes the engine honour address high bytes — the fix
  the Vulkan driver (`wignix-nouveau`) depends on.

  Options on the kernel command line, `nouveau.config=...`:
  `NvW520Reclock`, `NvClkMode`, `NvClkModeAC`/`NvClkModeDC`,
  `NvMemExec`, `NvW520EngExec`, `NvW520LowVolt`, `NvW520HoldVolt`,
  `NvGrUseFW`, `NvGrZcullCtxsw`. A read-only `pstate` file reports the
  requested level and the clocks read back.

## Build fixes

- **kbuild: keep the full version out of the generated autoconf.h** — so
  ccache survives a minor version change.
- **kbuild: fixdep: build with large-file support** — `_FILE_OFFSET_BITS 64`.
- **kbuild: only reference `__clear_pages_unrolled` for built-ins** — wrap
  the KCFI reference in `#ifndef MODULE`.

## The WigNix kernels

One branch per machine; each is packaged in `wignix-packages` with its own
config, patches and CPU tuning.

| branch | machine | package (`wignix-packages`) |
|---|---|---|
| `sandy` | ThinkPad W520 | `linux-sandy` (x86_64 branch) |
| `ivy` | Mac Pro 6,1 (2013) | `linux-ivy` (x86_64 branch) |
| `tiger` | ThinkPad X1 Nano Gen 1 | `linux-tiger` (x86_64 branch) |
| `i586` | IBM ThinkPad 770 | `linux-i586` (i586 branch) |

## Building

```
make defconfig        # or the W520 config from wignix-packages
make -j$(nproc)
```

The packaged form (config, signing, out-of-tree modules) is the
`linux-sandy` template in `wignix-packages`.
