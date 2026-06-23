# Jarvis — WezTerm Color Scheme

A JARVIS / Stark Industries inspired dark theme for [WezTerm](https://wezfurlong.org/wezterm/). Electric cyan and neon blue on near-black navy, like a HUD display.

## Colors

| Role | Hex |
|---|---|
| Background | `#04111d` |
| Foreground | `#a8e9ff` |
| Cursor | `#22d3ee` |
| Selection | `#0e5a82` |

## Installation

### Option 1 — Clone + symlink (recommended)

```sh
git clone https://github.com/CesarGuilherme/wezterm-jarvis ~/.config/wezterm-themes/jarvis
mkdir -p ~/.config/wezterm/colors
ln -sf ~/.config/wezterm-themes/jarvis/jarvis.toml ~/.config/wezterm/colors/jarvis.toml
```

### Option 2 — Direct download

```sh
mkdir -p ~/.config/wezterm/colors
curl -o ~/.config/wezterm/colors/jarvis.toml \
  https://raw.githubusercontent.com/CesarGuilherme/wezterm-jarvis/main/jarvis.toml
```

### Activate in `wezterm.lua`

```lua
config.color_scheme = 'Jarvis'
```

## License

MIT
