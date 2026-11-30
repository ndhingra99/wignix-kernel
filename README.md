# wignix-kernel

The WigNix kernel for the IBM ThinkPad 770 (Pentium MMX, 233 MHz).
Linux 6.18 LTS with no source changes: this branch carries the
configuration.

## Configuration

`arch/x86/configs/wignix_i586_defconfig` is the whole configuration.

- **CPU**: `M586MMX`. No CMOV, no PAE, no high memory.
- **PC Card**: PCCARD, PCMCIA, YENTA and CardBus built in, with PNPBIOS, ISA
  and APM. The 770 has no ACPI, so the PnP BIOS is what gives the PC Card
  layer its I/O and memory windows.
- **Console**: vesafb with the framebuffer console. The panel shows nothing
  in VGA text mode. `tridentfb` is a module.
- **X**: `STRICT_DEVMEM` and `IO_STRICT_DEVMEM` off, so the Trident X driver
  can map the video memory.
- **Timer**: `HZ_100`.
- **Sound**: `snd-cs4236` drives the ISA side of the sound chip as a CS4232.
- **Left out**: Bluetooth, IPv6, DRM, PCI and PCIe network cards, PCIe WiFi,
  SoC and HDA sound, SCSI adapters, xHCI, NVMe.
- **Kept**: PC Card and USB network adapters, USB storage, USB 2.0 (EHCI),
  USB WiFi, PPP, the Mwave modem, iPhone USB tethering.

## Building

```
make ARCH=i386 wignix_i586_defconfig
make ARCH=i386 -j$(nproc)
```

The packaged form is the `linux-i586` template in `wignix-packages`, which
carries the same configuration as `files/i586.config`.
