# gez

Generates a `noctalia` theme for the [gez](https://code.hosaka.cc/hosaka/gez) Game Boy emulator. The theme has a light and a dark variant, both taken from the active Noctalia palette.

Tested with gez built from `main`.

## Setup

Enable **gez** in **Noctalia Settings -> Templates**. Then open gez's **Settings**, pick **noctalia** under **Theme**, and click **Save**. **Variant** picks which one is shown: **System** follows the desktop, or choose **Light** or **Dark**.

You can also set the theme in `$XDG_CONFIG_HOME/gez/config.zon`:

```zig
.settings = .{ .theme = "noctalia" },
```

## Output

- `$XDG_CONFIG_HOME/gez/themes/noctalia.zon`

gez reads its themes when it starts. Restart gez after changing the palette to see the new colours. Switching between light and dark needs no restart, because the file has both variants.

If you have your own theme at this path, back it up before enabling the template. The template does not edit `config.zon` and runs no hooks.
