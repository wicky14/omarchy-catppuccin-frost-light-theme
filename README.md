# Catppuccin Frost Light

Catppuccin Latte under frosted glass — the light sibling of
[Catppuccin Frost](https://github.com/wicky14/omarchy-catppuccin-frost-theme),
with lightened versions of the same four artworks.

![Catppuccin Frost Light](preview.png)

## Install

```sh
omarchy theme install https://github.com/wicky14/omarchy-catppuccin-frost-light-theme
```

## Update

```sh
omarchy theme update
```

## Remove

```sh
omarchy theme remove catppuccin-frost-light
```

## The theme

- Catppuccin Latte palette: base `#eff1f5`, text `#4c4f69`, blue accent
  `#1e66f5`, and the full Latte accent range. Yellow, green, magenta and
  `dark_foreground` are deepened slightly from the stock Latte values so they
  stay readable (3:1+) on the light base.
- Frosted shell surfaces: the bar, popups, menus, notifications, launcher,
  tooltip and polkit card are translucent, so Hyprland's blur shows the
  wallpaper through them. The `background-alpha` values in `shell.toml` run
  higher than the dark theme's so dark text stays legible over a light
  wallpaper.
- Four still wallpapers, recoloured from Catppuccin Frost:
  - **1-totoro** — light lavender ground, pastel bloom, dark Totoro on a
    pastel lavender medallion.
  - **2-waves** — ink-like mauve-to-blue wave lines on light lavender.
  - **3-blue-eye** — pale blue radial lines and mandala on light lavender.
  - **omarchy** — Latte blue wordmark on `#eff1f5`.
- Animated backgrounds, recoloured with the same transforms as the stills:
  matching intros for `1-totoro`, `2-waves` and `3-blue-eye`, plus a looping
  `1-totoro`.

The lock screen stays almost opaque on purpose, so a locked session does not
show the windows behind it.

### Glass

The frosting needs Hyprland blur and Omarchy's glassy modes:

```sh
omarchy hyprland window transparency glassy
omarchy bar background glassy
```

To make the surfaces more or less frosty, edit the `background-alpha` values in
`shell.toml` and re-apply the theme with `omarchy theme set "Catppuccin Frost Light"`.

| Surface | Alpha |
| --- | --- |
| Bar | 0.55 |
| Popups | 0.68 |
| Notifications | 0.70 |
| Menu | 0.70 |
| Launcher | 0.62 |
| Tooltip | 0.82 |
| Polkit | 0.86 |
| Lock | 0.94 |

## Palette

| Role | Colour |
| --- | --- |
| Background | `#eff1f5` |
| Foreground | `#4c4f69` |
| Accent | `#1e66f5` |
| Red | `#d20f39` |
| Orange | `#d84e2b` |
| Yellow | `#b56f0b` |
| Green | `#378420` |
| Cyan | `#179299` |
| Magenta | `#cc52b0` |
| Mauve (icons) | `#8839ef` |

## Wallpaper

The wallpapers and animated backgrounds are light recolours of the artwork
bundled with Omarchy's stock Catppuccin theme and Catppuccin Frost. The
underlying artwork belongs to its original authors and is **not** covered by
this theme's MIT license — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
If you are an author and would like it removed, open an issue.

## License

[MIT](LICENSE) © 2026 wicky14
