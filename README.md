# wignix-kernel

The WigNix kernel for the Mac Pro 6,1 (2013) specifically (branch `ivy`; the
other machines' kernels are on their own branches, listed below).
Based on Linux 7.3.x. Notable commits on top are:

## amdgpu / Mac Pro 6,1

- **drm/amd/amdgpu: keep SI clocks up with no display** — the SI legacy DPM
  path told the SMC there was no display when there was no CRTC, and the
  SMC held the lowest level; keep the display-change flag set so a
  headless SI GPU can still clock up.
- **drm/amd/amdgpu: optional user caps for SI** — `si_max_sclk`,
  `si_max_mclk` and a throttle point, defaulting to the VBIOS values.
- **drm/amd/amdgpu: guard the virtual-display path on legacy DPM** — guard
  the bandwidth-update call on `adev->mode_info.funcs`, which a virtual
  display never sets on the SI path.

## ALSA / Mac Pro 6,1

- **ALSA: hda/cs4208: fixup for the Mac Pro 6,1 audio GPIOs** — GPIO0 is the
  internal speaker amp enable, GPIO1 the headphone amp enable; jack
  detection on pin 0x10 is not inverted.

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
make defconfig        # or the Mac Pro config from wignix-packages
make -j$(nproc)
```

The packaged form (config, signing, out-of-tree modules) is the
`linux-ivy` template in `wignix-packages`.
