# Notes

Sony VAIO VPCYB15AB (2011), AMD E-350, 5.6 GiB RAM, FreeBSD 15.1-RELEASE, MATE desktop.

## Graphics (Radeon HD 6310 "PALM")

Works with `radeonkms` from drm-kmod, with one required workaround: the kernel panics at boot or when loading the driver (NULL pointer dereference in `linux_backlight_device_register`) unless backlight support is disabled with these tunables:

    compat.linuxkpi.radeon_backlight="0"
    hw.radeonkms.backlight="0"

Consequence: no brightness control through the driver. Reported as Bugzilla 301200 and drm-kmod issue 535.

## Wifi (Atheros AR9285, ath0)

Works. About once per boot, right after `wlan0: link state changed to UP`, the kernel logs `ath0: bb hang detected (0x4)`. The link stays usable afterwards. This is the long-known Bugzilla 193512 (added my data there as a comment).

## Ethernet (Atheros AR8131, alc0)

Works.

## Audio (Realtek ALC269 + HDMI)

Internal audio and HDMI audio devices attach and work. Headphone jack and microphone were not tested yet.

## Webcam (Chicony, USB)

Works through `webcamd` and `cuse` (not natively).

## Bluetooth (Broadcom BCM2070, ubt0)

Detected and working with `ng_ubt`.

## Card reader (Realtek)

Recognized. Reading and writing cards was not tested yet.

## CPU limitation

The AMD E-350 has SSE3/SSSE3/SSE4A but no SSE4.1/SSE4.2/AVX. Software built with those baselines crashes with `Illegal instruction`; for example numpy 2.x from the package repository on this machine.
