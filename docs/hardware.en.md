# Sheng hardware

[Project home](../README.en.md) · [简体中文](hardware.md)

The [debian-sheng build](https://github.com/ianchb/debian-sheng/blob/master/.github/workflows/rootfs.yml) is the baseline for board integration. Use the checks below before claiming equivalent behavior on the tablet.

| Feature | Image integration | Device check |
| --- | --- | --- |
| Speakers, headphones and microphone | Debian's Sheng ALSA UCM profile, with PipeWire and WirePlumber in graphical sessions | Play and record through each route and check `wpctl status` |
| Automatic rotation | FastRPC, Qualcomm SSC and Sheng's patched IIO Sensor Proxy. GNOME and KDE consume sensor events, and Niri and Umbriel start an orientation helper | Check all four orientations with `monitor-sensor`, then verify the internal display and touch coordinates |
| Touch and pen | Sheng touch host processor, Bluetooth and the desktop pen status utility | Multitouch, pressure, pairing and battery readings |
| Xiaomi keyboard | Qualcomm TEE authentication, fold-angle service and microphone LED helper | Attach and detach the cover, fold it, and test the backlight and mute indicator |
| Fingerprint | FPC1553 backend and fprintd D-Bus service | `fprintd-enroll` and `fprintd-verify`. Test login integration separately |
| Charging | Xiaomi MiPPS service and the charger-only framebuffer UI | Verify negotiation and behavior when connecting or disconnecting power while shut down |
| WLAN identity | Read the factory MAC from the read-only `persist` partition | Compare the MAC and test connection and rejoining |
| A/B boot slots | Include `qbootctl` for reading and managing Qualcomm boot slots | Run `sudo qbootctl` to inspect the current slot and boot state |

When reporting results, include the image layout, desktop profile, Actions run, and `uname -r`.

## Internal display and pen

New images request `3048x2032@120` on `DSI-1`. Niri and Umbriel also select 120 Hz in their session configurations. Check the active mode in KDE or GNOME display settings. Pair the pen over Bluetooth before testing pressure.

## Keyboard troubleshooting

Keyboard authentication starts by default. Fold-angle disabling is opt-in so that an unreliable angle sensor does not prevent typing.

```sh
sudo sv status sheng-qtee sheng-devauth
ls -l /dev/tee0 /dev/nanosic_auth
sudo tail -n 60 /var/log/sheng-qtee/current /var/log/sheng-devauth/current
```

Create `/etc/sheng/enable-keyboard-fold-disable` to enable fold-angle disabling. Early keyboard firmware is included in the initramfs.

## Charging notifications

MiPPS negotiates charging independently of desktop notifications. Desktop sessions expose a bus endpoint for the notification helper. Delivery to Noctalia was tested on the device. The full unplug, reconnect and fast-charger notification sequence still needs verification.
