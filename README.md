# VSCode Themes

A curated collection of handcrafted color themes for Visual Studio Code.

- **Author:** [Horrid-12](https://github.com/Horrid-12)
- **Version:** `1.0.0`
- **Publisher:** `horrid12`
- **License:** [MIT](LICENSE)

---

## Index of Themes

| Icon | Theme | Type | Core Palette | Package |
| :---: | :--- | :---: | :--- | :--- |
| <img src="./charcoal-burgundy/icon.svg" alt="Charcoal &amp; Burgundy icon" width="56" height="56" /> | **[Charcoal & Burgundy](./charcoal-burgundy/README.md)**<br /><sub>Deep muted dark theme with coral accents, ochre warmth, and mint highlights.</sub> | Dark | `#292426` `#3A3335` `#480A1E` `#F0544F` `#9C6A07` `#C6D8D3` | [`charcoal-burgundy-1.0.0.vsix`](./charcoal-burgundy-1.0.0.vsix) |
| <img src="./lavender-veil/icon.svg" alt="Lavender Veil icon" width="56" height="56" /> | **[Lavender Veil](./lavender-veil/README.md)**<br /><sub>Soft, mauve-tinted pastel light theme built for low-glare daytime coding.</sub> | Light | `#F3E0EC` `#EAD5E6` `#F2BEFC` `#CA9CE1` `#9563B5` `#685F74` | [`lavender-veil-1.0.0.vsix`](./lavender-veil-1.0.0.vsix) |
| <img src="./night-garden-theme/icon.svg" alt="Night Garden icon" width="56" height="56" /> | **[Night Garden](./night-garden-theme/README.md)**<br /><sub>Deep plum workspace with mint-green focus states, soft mint text, and lavender syntax.</sub> | Dark | `#21102B` `#350F4A` `#45C491` `#C8F7E5` `#BFA2DB` | [`night-garden-theme-1.0.0.vsix`](./night-garden-theme-1.0.0.vsix) |

---

## Theme Details

### Charcoal & Burgundy

- **Folder:** [`charcoal-burgundy/`](./charcoal-burgundy)
- **Icon:** [`charcoal-burgundy/icon.svg`](./charcoal-burgundy/icon.svg) (packaged as [`icon.png`](./charcoal-burgundy/icon.png) for VS Code compatibility)
- **Highlights:** `#292426` editor canvas, `#3A3335` sidebars, `#480A1E` burgundy activity/status bars, `#F0544F` coral focus/cursor, `#9C6A07` / `#D6A64A` ochre accents, and `#C6D8D3` mint strings & highlights.

### Lavender Veil

- **Folder:** [`lavender-veil/`](./lavender-veil)
- **Icon:** [`lavender-veil/icon.svg`](./lavender-veil/icon.svg) (packaged as [`icon.png`](./lavender-veil/icon.png) for VS Code compatibility)
- **Highlights:** `#F3E0EC` editor canvas, `#EAD5E6` panels and title bar, `#F2BEFC` mauve selections, `#CA9CE1` wisteria focus borders, `#9563B5` violet cursor/links, and `#685F74` dusty lavender bars.

### Night Garden

- **Folder:** [`night-garden-theme/`](./night-garden-theme)
- **Icon:** [`night-garden-theme/icon.svg`](./night-garden-theme/icon.svg) (packaged as [`icon.png`](./night-garden-theme/icon.png) for VS Code compatibility)
- **Highlights:** `#21102B` deep plum editor canvas, `#350F4A` panels and surfaces, `#45C491` mint-green active/keyword highlights, `#C8F7E5` soft mint primary reading text, and `#BFA2DB` lavender comments & metadata.

---

## Installation

### Option 1: Install from `.vsix`

Download any `.vsix` file from the [v1.0.0 Release](https://github.com/Horrid-12/VSCode-Themes/releases/tag/v1.0.0) (or clone this repository) and install via VS Code UI or CLI:

1. Open **Visual Studio Code**.
2. Open the Extensions view (`Ctrl+Shift+X`), click `...` -> **Install from VSIX...**, and select the `.vsix` file.
3. Run **Preferences: Color Theme** (`Ctrl+K Ctrl+T`) and pick your theme.

Or via terminal:

```powershell
code --install-extension .\charcoal-burgundy-1.0.0.vsix
code --install-extension .\lavender-veil-1.0.0.vsix
code --install-extension .\night-garden-theme-1.0.0.vsix
```

### Option 2: Run from Source

1. Clone this repository:
   ```bash
   git clone https://github.com/Horrid-12/VSCode-Themes.git
   ```
2. Open any theme subfolder (e.g. `charcoal-burgundy`, `lavender-veil`, or `night-garden-theme`) in VS Code.
3. Press `F5` to launch an Extension Development Host window.

---

## Repository Structure

```text
VSCode-Themes/
├── README.md
├── LICENSE
├── charcoal-burgundy-1.0.0.vsix
├── lavender-veil-1.0.0.vsix
├── night-garden-theme-1.0.0.vsix
├── charcoal-burgundy/
│   ├── icon.svg
│   ├── icon.png
│   ├── LICENSE
│   ├── package.json
│   ├── README.md
│   └── themes/charcoal-burgundy-color-theme.json
├── lavender-veil/
│   ├── icon.svg
│   ├── icon.png
│   ├── LICENSE
│   ├── package.json
│   ├── README.md
│   └── themes/lavender-veil-color-theme.json
└── night-garden-theme/
    ├── icon.svg
    ├── icon.png
    ├── LICENSE
    ├── package.json
    ├── README.md
    └── themes/night-garden-color-theme.json
```

---

## License

MIT. See [LICENSE](LICENSE).
