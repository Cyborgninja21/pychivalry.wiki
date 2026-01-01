# Installation Guide

Complete guide to installing pychivalry, the CK3 Language Server.

---

## Prerequisites

Before installing pychivalry, ensure you have:

| Requirement | Version | Download Link |
|-------------|---------|---------------|
| **Python** | 3.9 or higher | [python.org/downloads](https://www.python.org/downloads/) |
| **VS Code** | 1.75+ | [code.visualstudio.com](https://code.visualstudio.com/) |
| **Node.js** | 18+ (for extension dev) | [nodejs.org](https://nodejs.org/) |

### Verify Prerequisites

```bash
# Check Python version (must be 3.9+)
python --version

# Check pip is available
pip --version

# Check Node.js (only needed for extension development)
node --version
npm --version
```

---

## Installation Options

### Option 1: Install from PyPI (Recommended)

The simplest way to install:

```bash
pip install pychivalry
```

With development dependencies:

```bash
pip install pychivalry[dev]
```

### Option 2: Install from Source

For the latest features or contributing:

```bash
# Clone the repository
git clone https://github.com/Cyborgninja21/pychivalry.git
cd pychivalry

# Install in editable mode
pip install -e .

# Or with development dependencies
pip install -e ".[dev]"
```

### Option 3: Install VS Code Extension

#### From VSIX File (Pre-release)

1. Download `ck3-language-support-1.0.0.vsix` from [releases](https://github.com/Cyborgninja21/pychivalry/releases)
2. Open VS Code
3. Press `Ctrl+Shift+P` → "Extensions: Install from VSIX"
4. Select the downloaded `.vsix` file
5. Reload VS Code when prompted

#### From VS Code Marketplace (Coming Soon)

1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X`)
3. Search for "Crusader Kings 3 Language Support"
4. Click "Install"

#### Build from Source

```bash
# 1. Install the Python package first
cd pychivalry
pip install -e .

# 2. Build the VS Code extension
cd vscode-extension
npm install
npm run compile

# 3. Package it
npm install -g @vscode/vsce
vsce package

# 4. Install the generated .vsix file
code --install-extension ck3-language-support-1.0.0.vsix
```

---

## Using Virtual Environments (Recommended)

For isolation, use a Python virtual environment:

```bash
# Create virtual environment
cd pychivalry
python -m venv .venv

# Activate (Windows)
.\.venv\Scripts\activate

# Activate (Linux/macOS)
source .venv/bin/activate

# Install pychivalry
pip install -e .
```

Then configure VS Code to use the virtual environment's Python:

```json
{
  "ck3LanguageServer.pythonPath": "${workspaceFolder}/.venv/Scripts/python.exe"
}
```

---

## Verification

### Verify Python Package

```bash
# Check if the command is available
pychivalry --help

# Or test in Python
python -c "import pychivalry; print('Success!')"

# Check version
pip show pychivalry
```

### Verify VS Code Extension

1. Open VS Code
2. Create a new file with `.txt` extension
3. Type `namespace` - you should see auto-completion
4. Check Output panel for "CK3 Language Server is active!"

### Run Tests

```bash
cd pychivalry
pytest tests/ -v
```

All 1,142 tests should pass.

---

## Configuration

See [[VSCode-Configuration]] for detailed settings.

### Quick Settings

Add to your `settings.json`:

```json
{
  "ck3LanguageServer.enable": true,
  "ck3LanguageServer.pythonPath": "python",
  "ck3LanguageServer.trace.server": "off",
  "ck3LanguageServer.logLevel": "info"
}
```

---

## Troubleshooting

### "Python not found" Error

The extension needs Python to run the language server:

1. Open Settings (`Ctrl+,`)
2. Search for "ck3"
3. Set **Ck3 Language Server: Python Path** to your Python executable:
   - Windows: `C:\Users\YourName\AppData\Local\Programs\Python\Python311\python.exe`
   - Or virtual env: `path\to\pychivalry\.venv\Scripts\python.exe`

### "pychivalry module not installed" Error

Python is found but the package isn't installed:

```bash
# Use the same Python the extension is configured to use
pip install pychivalry
```

### Language Server Not Starting

1. **Check Python is accessible:**
   ```bash
   python --version
   ```

2. **Verify pychivalry is installed:**
   ```bash
   pip list | grep pychivalry
   ```

3. **Test the server manually:**
   ```bash
   python -m pychivalry.server
   # Should show "Starting CK3 Language Server..."
   ```

4. **Check VS Code output:**
   - Go to **View → Output** (`Ctrl+Shift+U`)
   - Select **"CK3 Language Server"** from the dropdown
   - Look for error messages

### Extension Not Activating

1. **Verify file extension:** Only `.txt`, `.gui`, `.gfx`, and `.asset` files activate the server
2. **Check the extension is compiled:**
   ```bash
   cd vscode-extension
   npm run compile
   ```
3. **Trust the workspace:** VS Code must trust the workspace
4. **Reload VS Code:** Press `Ctrl+Shift+P` → "Reload Window"

### Import Errors

```bash
# Ensure package is installed
pip list | grep pychivalry

# If not installed
pip install pychivalry

# If in wrong Python environment
which python  # or 'where python' on Windows
```

### Performance Issues

For large files (>1000 lines):

```json
{
  "files.maxMemoryForLargeFilesMB": 4096
}
```

---

## Getting Help

If you encounter issues:

1. **Check Documentation:** [[Home]], [[Testing-Guide]]
2. **Search Issues:** [GitHub Issues](https://github.com/Cyborgninja21/pychivalry/issues)
3. **Ask Questions:** Open a new issue with the `question` label
4. **Report Bugs:** Open a new issue with the `bug` label

Include:
- Python version (`python --version`)
- VS Code version (Help > About)
- pychivalry version (`pip show pychivalry`)
- Operating system
- Relevant log output from VS Code Output panel

---

## Next Steps

Once installed:

1. **Try Examples:** Open files in `examples/` folder
2. **Configure VS Code:** See [[VSCode-Configuration]]
3. **Learn Features:** See [[CK3-Language-Features]]
4. **Start Modding:** Create your first CK3 event with auto-completion!

---

*Last updated: 2025-12-31*
