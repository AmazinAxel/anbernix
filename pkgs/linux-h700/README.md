# Kernel Sources

The H700 kernel package reads its config, patches and panel firmware from the
locked `rocknix` flake input — nothing is vendored here:

```text
ROCKNIX/distribution
projects/ROCKNIX/devices/H700/linux/linux.aarch64.conf
projects/ROCKNIX/devices/H700/patches/linux
projects/ROCKNIX/packages/linux/patches/7.2
projects/ROCKNIX/packages/linux/patches/mainline
projects/ROCKNIX/packages/linux-firmware/kernel-firmware/extra-firmware
```

## Version

The tarball is the newest stable point release of the series ROCKNIX uses for
H700, not ROCKNIX's exact version: security fixes land there weekly and ROCKNIX
bumps rarely. To take a newer one, set `kernelVersion` and `kernelHash`
(nixpkgs lists both in `pkgs/os-specific/linux/kernel/kernels-org.json`). A
patch that stops applying fails the build; if the fix is upstream now, name it
in `supersededPatches`.

A series gets no more fixes a few weeks after the next one comes out. Then run
`nix flake update rocknix rocknix-joypad` and set the version to the series it
moved to. That also brings ROCKNIX's driver and device tree changes: test
display, sound, joypad, Wi-Fi and hibernation on the device.

## Config

`default.nix` takes ROCKNIX's config verbatim and applies `configOverlay` on
top. That overlay is deliberately small:

- the two `@PLACEHOLDER@` values ROCKNIX's own build system substitutes
  (`INITRAMFS_SOURCE`, `DEFAULT_HOSTNAME`)
- `EXTRA_FIRMWARE`, generated from the `builtinFirmware` attrset so the config
  and the blobs staged in `postPatch` cannot drift apart
- the options systemd requires under NixOS (`nixos/modules/system/boot/systemd.nix`,
  `system.requiredKernelConfig`). ROCKNIX already sets all of these, so today
  the overlay is a no-op guard rather than a change.
- `nft` expressions the NixOS firewall uses (`NFT_CT`, `NFT_FIB_*`, `NFT_LOG`)
- `hardening`: protections ROCKNIX turns off that cost well under 1% CPU

`DMIID` is the one required option we cannot set — it is x86-only. It is faked
in `passthru.config` instead (`armMissingOptions`).

Four things fail the build rather than degrading silently:

- a config placeholder the overlay does not substitute
- a ROCKNIX H700 bump to another kernel series or past our point release, which
  needs a new source tarball hash and a fresh look at the patch set
- a `supersededPatches` entry that no longer matches a patch
- an overlay option that does not survive `make oldconfig`, which would
  otherwise leave NixOS asserting against options the kernel does not have
