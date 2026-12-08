# Omarchy Plugins

Omarchy Quattro plugins by [luoshuu](https://github.com/luoshuu).

## Media Controls

[Media Controls](https://github.com/luoshuu/omarchy-media-controls) turns the
built-in media widget into an adaptive now-playing rail with album art,
previous/play-pause/next controls, and a focused lyrics window. It works with
Spotify and local MPRIS players, reads local embedded or sidecar lyrics first,
and uses LRCLIB as an optional streaming fallback.

```bash
omarchy plugin add https://github.com/luoshuu/omarchy-media-controls.git --enable
```

The layout adapts to top, bottom, left, and right bars. Removing the plugin
restores Omarchy's built-in media widget.

## Audio Control Suite

The audio suite keeps Omarchy's native shell experience while restoring deeper
PipeWire controls that do not belong in a compact quick panel.

| Plugin | Purpose |
| --- | --- |
| [Advanced Audio Control](https://github.com/luoshuu/omarchy-audio-control) | Per-application output routing, device profiles, Bluetooth codecs, and headset policy |
| [Advanced Bluetooth Audio](https://github.com/luoshuu/omarchy-bluetooth-audio) | View and switch Bluetooth audio codecs inside Omarchy's native Bluetooth panel |

They are separate plugins because each extends a different built-in Omarchy
widget. Install either one independently or use both as a unified audio setup.

### Install both

```bash
omarchy plugin add https://github.com/luoshuu/omarchy-audio-control.git --enable
~/.config/omarchy/plugins/ssupt.audio-control/scripts/audio-menu-entry install
omarchy plugin add https://github.com/luoshuu/omarchy-bluetooth-audio.git --enable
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
