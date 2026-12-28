# ☕ Kape for Btop

Kape is a warm, dark color scheme for **Btop++** (resource monitor), rooted in coffee, earth, and amber tones.

## Installation

### Option 1: Manual Installation

1. Create the btop themes directory if it doesn't exist:
   ```bash
   mkdir -p ~/.config/btop/themes
   ```

2. Copy the theme file:
   ```bash
   cp kape.theme ~/.config/btop/themes/
   ```

3. Enable the theme:
   - Open `btop`
   - Press `ESC` to enter the menu
   - Navigate to `OPTIONS`
   - Find and select `color_theme`
   - Choose `kape` from the list
   - Press `ESC` to save and exit

### Option 2: Using Git (Recommended for Updates)

1. Navigate to your btop themes directory:
   ```bash
   cd ~/.config/btop/themes
   ```

2. Clone this repository:
   ```bash
   git clone https://github.com/kape-theme/btop.git kape-btop
   ```

3. Open btop and set the theme to `kape-btop` as described above

4. To update in the future:
   ```bash
   cd ~/.config/btop/themes/kape-btop
   git pull
   ```

### Option 3: Via Configuration File

You can also edit `~/.config/btop/btoprc` directly:

```bash
# Find the color_theme line and set it to:
color_theme="kape"
```

## Color Palette

| Element | Color | Hex |
|---------|-------|-----|
| Background | Main | `#0d0c0b` |
| Foreground | Main | `#d4be98` |
| Accent | Yellow | `#e7bb5c` |
| Selection | Dim | `#24221f` |
| Highlight | Orange | `#c87941` |
| CPU Usage Start | Green | `#b4c76e` |
| CPU Usage Mid | Yellow | `#e7bb5c` |
| CPU Usage End | Red | `#b53535` |

See the main [Kape repository](https://github.com/kape-theme/kape) for the complete palette with RGB and HSL values.

## Features

- **CPU Temperature Gradient**: Green → Yellow → Red
- **Memory Usage Gradient**: Green → Yellow → Red  
- **Network Usage Gradient**: Green → Yellow → Red
- **Smooth Color Transitions**: All metrics use smooth color transitions

## Customization

Edit `~/.config/btop/themes/kape.theme` to customize colors. Each line is formatted as:

```
theme[element]="color_value"
```

## Troubleshooting

- **Theme not showing up**: Make sure the file is in `~/.config/btop/themes/` with the correct name
- **Theme not applying**: Restart btop after changing the theme
- **Color issues**: Check that btop supports 24-bit true color in your terminal

## Contributing

Found an issue or have a suggestion? Open an issue or PR on the [main Kape repository](https://github.com/kape-theme/kape).

## License

MIT © gabiuz
