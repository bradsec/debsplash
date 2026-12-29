# Image resolution and resizing

Each target prints its output size and the source before it is applied, for example
`plymouth: 2560x1440 (detected: card1-eDP-1)`, `grub: 1920x1080 (default)` or
`login: 3840x2160 (--resolution)`. Dry runs print the same lines.

| Target            | Size used                                                               |
|-------------------|-------------------------------------------------------------------------|
| GRUB              | 1920x1080, always, because the firmware mode is unknown and large PNGs slow GRUB down |
| Plymouth (boot)   | Native mode of the single connected display, else 1920x1080             |
| Login screen      | Native mode of the single connected display, else 1920x1080             |

Detection reads `/sys/class/drm/card*-*/status` and `modes`. A connector counts only when
`status` is exactly `connected`; its native mode is the first line of `modes`. debsplash
uses it only when exactly one connector is connected and the mode is a plain `WIDTHxHEIGHT`
between 320x240 and 7680x4320. With zero or several connected connectors, or an unparsable
or out-of-range mode, it uses 1920x1080 and prints the reason. `xrandr` is not used for
this, because it depends on the user session and on `DISPLAY`/`XAUTHORITY` under `sudo`.
`status` still prints the current screen resolution; that value does not set output size.

Pass `--resolution WIDTHxHEIGHT` to override detection and the GRUB default for every target, for example
`--resolution 2560x1440` or `--resolution 3840x2160`. The minimum is 320x240 and
the maximum is 7680x4320. Use a source image with the same aspect ratio as the
target, at or above its size, to avoid cropping and upscaling.

### Resize Modes

Use `--resize` to control how the image is adapted to the target resolution:

- **none**: copies the image as-is with no processing
- **fit**: scales to fit within the target dimensions, adding black letterbox bars
- **fill** (default): scales to cover the entire target, center-cropping any overflow
- **crop**: alias of **fill**, kept for existing commands
