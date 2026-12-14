# lost in a city

A soft, dark cyberpunk aesthetic-inspired theme for VS Code: the colors you'd see at night in a futuristic city.

A deep violet-black background lit by soft neon: **light pink**, **light blue** and **light purple**, with warm apricot strings. Nothing glares, so the code stays easy to read for hours.

## Palette

### Accent colors

| Color | Hex | Used for |
|---|---|---|
| Light pink | `#ff9ed8` | Keywords, tags, cursor, active tab, badges |
| Light blue | `#8fd6ff` | Functions and methods, links, modified files |
| Light purple | `#c9a8ff` | Numbers, constants, booleans, buttons, panel titles |

### Supporting colors

| Color | Hex | Used for |
|---|---|---|
| Apricot | `#ffc68a` | Strings, CSS values |
| Periwinkle | `#a8b4ff` | Types, classes, interfaces |
| Pale pink | `#f2c4e4` | Object properties |
| Orchid | `#e6a6de` | Operators |
| Sage | `#7fc4ad` | Added files, diff insertions, terminal green |
| Rose | `#ff6b8b` | Errors, deleted lines |
| Pale yellow | `#f5d98a` | Warnings |

### Backgrounds and text

| Color | Hex | Used for |
|---|---|---|
| Night | `#08070e` | Activity bar, title bar, status bar |
| Side street | `#0d0b15` | Side bar, panels, terminal |
| Editor | `#110e1a` | Editor background |
| Main text | `#f0ecff` | Code and variables |
| Comments | `#7f77a3` | Comments, inactive tabs |

Bracket pairs cycle through pink, blue and purple.

## Install

### From a `.vsix` file

```sh
npx @vscode/vsce package
code --install-extension lost-in-a-city-0.0.1.vsix
```

Then open the Command Palette, run **Preferences: Color Theme** (`Cmd+K Cmd+T` on macOS, `Ctrl+K Ctrl+T` on Windows and Linux) and choose **lost in a city**.

### Try it without installing

1. Open this folder in VS Code.
2. Press `F5`. A new window opens with the theme loaded.
3. In that window, choose **lost in a city** from **Preferences: Color Theme**.

## Develop

The whole theme lives in [`themes/lost in a city-color-theme.json`](themes/lost%20in%20a%20city-color-theme.json):

- `colors` styles the VS Code interface.
- `tokenColors` styles code using TextMate scopes.
- `semanticTokenColors` styles code when a language server provides semantic highlighting.

After editing it, run **Developer: Reload Window** in the test window to see the changes. **Developer: Inspect Editor Tokens and Scopes** shows which scope colors a piece of code.
