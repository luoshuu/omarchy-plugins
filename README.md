# Omarchy Plugins

Omarchy Quattro plugins by [ssupt](https://github.com/ssupt).

## Audio Control Suite

The audio suite keeps Omarchy's native shell experience while restoring deeper
PipeWire controls that do not belong in a compact quick panel.

| Plugin | Purpose |
| --- | --- |
| [Advanced Audio Control](https://github.com/ssupt/omarchy-audio-control) | Per-application output routing, device profiles, Bluetooth codecs, and headset policy |
| [Advanced Bluetooth Audio](https://github.com/ssupt/omarchy-bluetooth-audio) | View and switch Bluetooth audio codecs inside Omarchy's native Bluetooth panel |

They are separate plugins because each extends a different built-in Omarchy
widget. Install either one independently or use both as a unified audio setup.

### Install both

```bash
omarchy plugin add https://github.com/ssupt/omarchy-audio-control.git --enable
~/.config/omarchy/plugins/ssupt.audio-control/scripts/audio-menu-entry install
omarchy plugin add https://github.com/ssupt/omarchy-bluetooth-audio.git --enable
```

The menu helper adds the optional **Setup > Audio** entry. Both plugins replace
their corresponding built-in widgets only while enabled.

### Remove both

```bash
~/.config/omarchy/plugins/ssupt.audio-control/scripts/audio-menu-entry remove
omarchy plugin remove ssupt.audio-control
omarchy plugin remove ssupt.bluetooth-audio
```

Removing them restores Omarchy's built-in Audio and Bluetooth widgets.

## License

Each plugin repository contains its own license and documentation.
