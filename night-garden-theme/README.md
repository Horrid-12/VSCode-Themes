# Night Garden for Visual Studio Code

A dark VS Code theme built around a deep plum workspace, mint-green focus states, soft mint text, and lavender syntax accents.

## Palette

| Role | Colour | Hex |
|---|---|---|
| Editor background | Deep Plum | `#21102B` |
| Panels and surfaces | Purple | `#350F4A` |
| Accent / focus | Mint Green | `#45C491` |
| Primary text | Soft Mint | `#C8F7E5` |
| Secondary syntax | Lavender | `#BFA2DB` |

## Install from source

1. Download or clone this repository.
2. Open the folder in VS Code.
3. Press `F5` to launch the Extension Development Host.
4. Open the Command Palette and choose **Preferences: Color Theme**.
5. Select **Night Garden**.

## Install the packaged extension

Use **Extensions: Install from VSIX...** in the Command Palette and select `night-garden-theme-1.0.0.vsix`.

## Design notes

- Deep plum keeps the editor canvas low-glare.
- Mint is reserved for focus, active states, keywords, functions, and successful actions.
- Soft mint is the main reading colour for code and interface text.
- Lavender handles comments, types, metadata, and quiet secondary UI.
- No unrelated accent colours are introduced; transparency variants are used for selection and borders.

## Development

The theme is defined in `themes/night-garden-color-theme.json`. VS Code reloads the theme when the Extension Development Host is restarted.

## License

MIT. See [LICENSE](LICENSE).
