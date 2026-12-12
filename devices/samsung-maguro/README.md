# Samsung Galaxy Nexus (GT-I9250, samsung-maguro)

Port in progress. **Nothing is verified on hardware yet**: the folder
contains the kernel patches, the pmaports device package and the Cheip
device fixes needed for the first boot.

## Hardware

- TI OMAP4460: 2x Cortex-A9 at 1.2 GHz, PowerVR SGX540.
- 1 GB RAM, 16 or 32 GB eMMC (no microSD), 720x1280 Super AMOLED.
- TWL6030 PMIC and regulators, MAX17040 fuel gauge.
- Melfas MMS144 touchscreen on i2c3 (0x48).
- Broadcom BCM4330 Wi-Fi/Bluetooth on mmc5 (SDIO).
- Intel XMM6260 modem, Samsung S6E8AA0 panel.

## Kernel

`linux-postmarketos-omap` (mainline 7.1.x) plus:

- `kernel/0012-ARM-dts-omap4-add-Samsung-Galaxy-Nexus-maguro.patch`:
  the device tree. It keeps the `simple-framebuffer` that LK leaves at
  `0xbea70000` and disables the DSS target module so Linux does not
  reset the display. Boot with `clk_ignore_unused pd_ignore_unused`
  (already in `deviceinfo`).
- `kernel/0013-Input-mms114-add-MMS144-support.patch`: extends the
  mainline `mms114` driver with the MMS144 (6-byte events, reset shared
  with the IRQ, register-0 wake).
- `kernel/config-additions`: simpledrm, MAX17040/GPIO charger, sensors,
  pstore/ramoops, USB configfs.

The boot partition is **8 MiB**, so `boot.img` (kernel + DTB + initramfs)
must fit. `deviceinfo` sets `deviceinfo_create_initfs_extra="true"`:
`boot.img` carries only the minimal initramfs, and the extra one (udev,
fsck tools, on-screen keyboard, splash) lives in the `pmOS_boot`
partition inside `userdata`, where the first-stage init extracts it.
The rootfs itself goes to `userdata`, like other fastboot ports.

## Display

There is no free GPU driver for the SGX540. The shell uses
`SLINT_BACKEND=linuxkms-software` over the simpledrm device; expect slow
rendering at 720x1280.

## Touch

The MMS144 firmware (`mms144_ts_rev31.fw` / `rev32.fw`) is not packaged:
the vendor driver only reflashes when the version mismatches, so the
controller's own firmware should be enough for the first test.

## Wi-Fi

`firmware-samsung-maguro` provides the vendor NVRAM (`bcmdhd.cal`); the
Cheip device package exposes it under the `brcmfmac4330-sdio*.txt` names
that the mainline driver asks for. The firmware binary comes from the
AOSP Broadcom firmware package.

## Missing

Modem, camera, audio, suspend and hardware video decoding have no
mainline driver or are untested. Calls/SMS are not expected.

## Build

With pmbootstrap set up:

```sh
PMOS_PASSWORD=... sh devices/samsung-maguro/build.sh
```

The script applies the patches to `linux-postmarketos-omap`, adds the
config options, copies the device package, builds the armv7 Cheip
packages when they are present and exports `boot.img` and
`samsung-maguro.img`.

The existing `Port images` workflow only builds aarch64 shells. In a
fork, `.github/workflows/samsung-maguro.yml` builds the armv7 shell,
the patched OMAP kernel and the image in GitHub Actions, and uploads
`boot.img` and the compressed rootfs. Run it from Actions > Samsung
Galaxy Nexus (armv7). The upstream pull request should carry only
`devices/samsung-maguro/` (and `site/devices.json`), not this workflow.

## Notes

Bring-up notes and the extracted stock firmware live outside the repo,
in `../samsung-maguro-dump/` (`PORT-NOTES.md`, `forward-port/`).
