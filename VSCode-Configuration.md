# VS Code Configuration

Recommended VS Code settings for CK3 modding with pychivalry.

---

## Extension Settings

### Available Settings

Access via `Ctrl+,` (Settings) or add to your `settings.json`:

```json
{
  "ck3LanguageServer.enable": true,
  "ck3LanguageServer.pythonPath": "python",
  "ck3LanguageServer.args": [],
  "ck3LanguageServer.trace.server": "off",
  "ck3LanguageServer.logLevel": "info"
}
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `ck3LanguageServer.enable` | boolean | `true` | Enable or disable the language server |
| `ck3LanguageServer.pythonPath` | string | `"python"` | Path to Python executable |
| `ck3LanguageServer.args` | array | `[]` | Additional command-line arguments |
| `ck3LanguageServer.trace.server` | string | `"off"` | Logging level: `"off"`, `"messages"`, `"verbose"` |
| `ck3LanguageServer.logLevel` | string | `"info"` | Server log level: `"debug"`, `"info"`, `"warning"`, `"error"` |

### Formatting Settings

```json
{
  "ck3LanguageServer.formatting.enabled": true,
  "ck3LanguageServer.formatting.insertSpaces": false,
  "ck3LanguageServer.formatting.tabSize": 4
}
```

### Inlay Hints Settings

```json
{
  "ck3LanguageServer.inlayHints.enabled": true,
  "ck3LanguageServer.inlayHints.showScopeTypes": true,
  "ck3LanguageServer.inlayHints.showChainTypes": true,
  "ck3LanguageServer.inlayHints.showIteratorTypes": true
}
```

### Debug Settings

For troubleshooting, enable detailed logging:

```json
{
  "ck3LanguageServer.logLevel": "debug",
  "ck3LanguageServer.trace.server": "verbose"
}
```

---

## Available Commands

Access via Command Palette (`Ctrl+Shift+P`):

| Command | Description |
|---------|-------------|
| `CK3: Restart Language Server` | Restart the server (after config changes) |
| `CK3: Show Output Channel` | Open the server output log |
| `CK3: Open CK3 Modding Documentation` | Open the official CK3 modding wiki |

---

## Workspace Settings

Create `.vscode/settings.json` in your CK3 mod workspace:

```json
{
  // CK3 Language Server
  "ck3LanguageServer.pythonPath": "python",
  "ck3LanguageServer.trace.server": "off",

  // File Associations
  "files.associations": {
    "*.txt": "ck3",
    "*.gui": "ck3",
    "*.gfx": "ck3",
    "*.asset": "ck3"
  },

  // Editor Settings for CK3 Files
  "[ck3]": {
    "editor.tabSize": 4,
    "editor.insertSpaces": false,
    "editor.detectIndentation": false,
    "editor.formatOnSave": true
  },

  // Exclude from search (large binary folders)
  "search.exclude": {
    "**/gfx/**": true,
    "**/music/**": true,
    "**/sound/**": true
  },

  // Hide from explorer
  "files.exclude": {
    "**/.git": true,
    "**/.DS_Store": true,
    "**/*.dds": true
  }
}
```

---

## Keyboard Shortcuts

Default keybindings for language server features:

| Feature | Shortcut | Description |
|---------|----------|-------------|
| **Auto-complete** | `Ctrl+Space` | Trigger completions |
| **Go to Definition** | `F12` | Navigate to definition |
| **Find References** | `Shift+F12` | Find all usages |
| **Rename Symbol** | `F2` | Rename across workspace |
| **Format Document** | `Shift+Alt+F` | Format entire file |
| **Format Selection** | `Ctrl+K Ctrl+F` | Format selected code |
| **Document Outline** | `Ctrl+Shift+O` | Show symbols in file |
| **Workspace Search** | `Ctrl+T` | Search all symbols |
| **Fold Code** | `Ctrl+Shift+[` | Collapse block |
| **Unfold Code** | `Ctrl+Shift+]` | Expand block |
| **Hover Documentation** | Hover mouse | Show tooltip |
| **Quick Fix** | `Ctrl+.` | Show code actions |

---

## Recommended Extensions

For a complete CK3 modding setup:

| Extension | Purpose |
|-----------|---------|
| **Python** | Python language support (Microsoft) |
| **Pylance** | Enhanced Python IntelliSense |
| **Material Icon Theme** | Better file icons |
| **GitLens** | Git integration |
| **Error Lens** | Inline error display |
| **Bracket Pair Colorizer 2** | Bracket visualization |

---

## Multi-Root Workspace

For working with multiple mods:

Create a `my-mods.code-workspace` file:

```json
{
  "folders": [
    { "path": "MyMod1", "name": "My Mod 1" },
    { "path": "MyMod2", "name": "My Mod 2" },
    { "path": "../CK3/game", "name": "CK3 Game Files (Reference)" }
  ],
  "settings": {
    "ck3LanguageServer.enable": true,
    "files.associations": {
      "*.txt": "ck3"
    }
  }
}
```

---

## Typical CK3 Mod Structure

```
my_ck3_mod/
├── common/
│   ├── decisions/
│   ├── events/
│   ├── traits/
│   └── ...
├── events/
├── gfx/
├── localization/
│   └── english/
└── descriptor.mod
```

---

## Tips

- **Use tabs for indentation** (CK3 convention)
- **Enable format on save** for consistent style
- **Exclude gfx/music/sound** from search for speed
- **Use workspace trust** to enable full extension features
- **Set Python path explicitly** if using virtual environments

---

*Last updated: 2025-12-31*
