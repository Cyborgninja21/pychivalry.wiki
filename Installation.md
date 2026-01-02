# Installation Guide

Complete guide to installing pychivalry, the CK3 Language Server.

---

## Quick Install Summary

| Method | Command |
|--------|---------|

| **Source** | `git clone ... && pip install -e .` |
| **VS Code** | Install VSIX from [releases](https://github.com/Cyborgninja21/pychivalry/releases) |

---

## Linux Installation

### Step 1: Install Prerequisites

#### Ubuntu/Debian

```bash
# Update package list
sudo apt update

# Install Python 3.9+ and pip
sudo apt install python3 python3-pip python3-venv

# Install VS Code (if not installed)
sudo snap install code --classic

# Install Node.js 18+ (only for extension development)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs

# Install Git
sudo apt install git
```

#### Fedora/RHEL

```bash
# Install Python 3.9+ and pip
sudo dnf install python3 python3-pip

# Install VS Code
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'
sudo dnf install code

# Install Node.js 18+ (only for extension development)
sudo dnf install nodejs

# Install Git
sudo dnf install git
```

#### Arch Linux

```bash
# Install Python and pip
sudo pacman -S python python-pip

# Install VS Code
yay -S visual-studio-code-bin  # or code from AUR

# Install Node.js (only for extension development)
sudo pacman -S nodejs npm

# Install Git
sudo pacman -S git
```

#### Verify Prerequisites

```bash
# Check Python version (must be 3.9+)
python3 --version

# Check pip is available
pip3 --version

# Check VS Code
code --version

# Check Node.js (only needed for extension development)
node --version
npm --version
```

### Step 2: Install pychivalry

```bash
# Clone the repository
git clone https://github.com/Cyborgninja21/pychivalry.git
cd pychivalry

# Create virtual environment (recommended)
python3 -m venv .venv
source .venv/bin/activate

# Install in editable mode
pip install -e .

# Or with development dependencies
pip install -e ".[dev]"
```

### Step 3: Install VS Code Extension

> **⚠️ Important:** You must complete **Step 2** first! The VS Code extension requires the `pychivalry` Python package to be installed (`pip install -e .`). Without it, you'll see the error: *"pychivalry language server not installed"*

#### Option A: Build from Source (Development Mode)

```bash
# Navigate to extension directory
cd pychivalry/vscode-extension

# Install dependencies
npm install
```

Then in VS Code:

1. Open the `pychivalry` folder in VS Code
2. Press `F5` or go to **Run → Start Debugging**
3. Select **"Debug Extension (Watch Mode)"** from the dropdown
4. VS Code will automatically compile the TypeScript and open a new Extension Host window
5. Test the extension by opening a `.txt` file in the new window

> **Tip:** The "Watch Mode" configuration automatically recompiles when you save changes to TypeScript files. Just reload the Extension Host window (`Ctrl+R`) to see your changes.

#### Option B: From VSIX File

```bash
# Download the latest release
wget https://github.com/Cyborgninja21/pychivalry/releases/download/v1.0.0/ck3-language-support-1.0.0.vsix

# Install the extension
code --install-extension ck3-language-support-1.0.0.vsix
```

Or manually in VS Code:
1. Press `Ctrl+Shift+P` → "Extensions: Install from VSIX"
2. Select the downloaded `.vsix` file
3. Reload VS Code when prompted

### Step 4: Configure VS Code (Linux)

Create or edit `~/.config/Code/User/settings.json`:

```json
{
  "ck3LanguageServer.enable": true,
  "ck3LanguageServer.pythonPath": "python3",
  "ck3LanguageServer.trace.server": "off",
  "ck3LanguageServer.logLevel": "info"
}
```

If using a virtual environment:

```json
{
  "ck3LanguageServer.pythonPath": "/path/to/pychivalry/.venv/bin/python"
}
```

### Step 5: Verify Installation (Linux)

```bash
# Test the Python package
python3 -c "import pychivalry; print('pychivalry loaded successfully!')"

# Check version
pip3 show pychivalry

# Test the server manually
python3 -m pychivalry.server
# Should show "Starting CK3 Language Server..."
# Press Ctrl+C to stop

# Run tests (if installed from source)
cd pychivalry
pytest tests/ -v
```

In VS Code:
1. Open a `.txt` file
2. Type `namespace` — auto-completion should appear
3. Check **View → Output** → "CK3 Language Server"

---

## Windows Installation

### Step 1: Install Prerequisites

#### Install Python 3.9+

1. Download Python from [python.org/downloads](https://www.python.org/downloads/)
2. Run the installer
3. **IMPORTANT:** Check ✅ "Add Python to PATH" at the bottom of the installer
4. Click "Install Now"
5. Verify installation:
   ```powershell
   python --version
   pip --version
   ```

#### Install VS Code

1. Download VS Code from [code.visualstudio.com](https://code.visualstudio.com/)
2. Run the installer with default options
3. Verify:
   ```powershell
   code --version
   ```

#### Install Git

1. Download Git from [git-scm.com](https://git-scm.com/download/win)
2. Run the installer (default options are fine)
3. Verify:
   ```powershell
   git --version
   ```

#### Install Node.js (Extension Development Only)

1. Download Node.js LTS from [nodejs.org](https://nodejs.org/)
2. Run the installer
3. Verify:
   ```powershell
   node --version
   npm --version
   ```

#### Verify All Prerequisites

```powershell
# Run in PowerShell or Command Prompt
python --version      # Should be 3.9+
pip --version
code --version
git --version
node --version        # Only needed for extension development
npm --version         # Only needed for extension development
```

### Step 2: Install pychivalry

```powershell
# Clone the repository
git clone https://github.com/Cyborgninja21/pychivalry.git
cd pychivalry

# Create virtual environment (recommended)
python -m venv .venv

# Activate virtual environment
.\.venv\Scripts\Activate.ps1

# If you get an execution policy error, run:
# Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Install in editable mode
pip install -e .

# Or with development dependencies
pip install -e ".[dev]"
```

### Step 3: Install VS Code Extension

> **⚠️ Important:** You must complete **Step 2** first! The VS Code extension requires the `pychivalry` Python package to be installed (`pip install -e .`). Without it, you'll see the error: *"pychivalry language server not installed"*

#### Option A: Build from Source (Development Mode)

```powershell
# Navigate to extension directory
cd pychivalry\vscode-extension

# Install dependencies
npm install
```

Then in VS Code:

1. Open the `pychivalry` folder in VS Code
2. Press `F5` or go to **Run → Start Debugging**
3. Select **"Debug Extension (Watch Mode)"** from the dropdown
4. VS Code will automatically compile the TypeScript and open a new Extension Host window
5. Test the extension by opening a `.txt` file in the new window

> **Tip:** The "Watch Mode" configuration automatically recompiles when you save changes to TypeScript files. Just reload the Extension Host window (`Ctrl+R`) to see your changes.

#### Option B: From VSIX File

1. Download `ck3-language-support-1.0.0.vsix` from [releases](https://github.com/Cyborgninja21/pychivalry/releases)
2. Open VS Code
3. Press `Ctrl+Shift+P` → type "Extensions: Install from VSIX"
4. Navigate to and select the downloaded `.vsix` file
5. Click "Reload" when prompted

Or via command line:
```powershell
# Download (using PowerShell)
Invoke-WebRequest -Uri "https://github.com/Cyborgninja21/pychivalry/releases/download/v1.0.0/ck3-language-support-1.0.0.vsix" -OutFile "ck3-language-support-1.0.0.vsix"

# Install
code --install-extension ck3-language-support-1.0.0.vsix
```

### Step 4: Configure VS Code (Windows)

Open VS Code settings:
1. Press `Ctrl+,` to open Settings
2. Click the `{}` icon (top right) to open `settings.json`
3. Add:

```json
{
  "ck3LanguageServer.enable": true,
  "ck3LanguageServer.pythonPath": "python",
  "ck3LanguageServer.trace.server": "off",
  "ck3LanguageServer.logLevel": "info"
}
```

If using a virtual environment:

```json
{
  "ck3LanguageServer.pythonPath": "C:\\path\\to\\pychivalry\\.venv\\Scripts\\python.exe"
}
```

**Tip:** Use forward slashes `/` or double backslashes `\\` in paths.

### Step 5: Verify Installation (Windows)

```powershell
# Test the Python package
python -c "import pychivalry; print('pychivalry loaded successfully!')"

# Check version
pip show pychivalry

# Test the server manually
python -m pychivalry.server
# Should show "Starting CK3 Language Server..."
# Press Ctrl+C to stop

# Run tests (if installed from source)
cd pychivalry
pytest tests/ -v
```

In VS Code:
1. Open a `.txt` file
2. Type `namespace` — auto-completion should appear
3. Check **View → Output** → "CK3 Language Server"

---

## Troubleshooting

### Linux-Specific Issues

#### "python: command not found"

On many Linux systems, use `python3` instead of `python`:

```bash
# Check if python3 exists
which python3

# Create alias (add to ~/.bashrc for persistence)
alias python=python3
alias pip=pip3
```

#### Permission Denied Installing Packages

```bash
# Option 1: Use --user flag
pip3 install --user pychivalry

# Option 2: Use virtual environment (recommended)
python3 -m venv .venv
source .venv/bin/activate
pip install pychivalry
```

#### VS Code Can't Find Python in Virtual Environment

```bash
# Get the full path
which python  # while venv is activated

# Use that path in settings.json
```

### Windows-Specific Issues

#### "python is not recognized"

Python wasn't added to PATH during installation:

1. **Reinstall Python** and check ✅ "Add Python to PATH"
2. **Or manually add to PATH:**
   - Search "Environment Variables" in Start Menu
   - Edit "Path" under User variables
   - Add: `C:\Users\YourName\AppData\Local\Programs\Python\Python311\`
   - Add: `C:\Users\YourName\AppData\Local\Programs\Python\Python311\Scripts\`
   - Restart PowerShell/Command Prompt

#### PowerShell Execution Policy Error

```powershell
# Allow scripts to run (for current user only)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### "Access Denied" Installing Packages

```powershell
# Option 1: Use --user flag
pip install --user pychivalry

# Option 2: Run PowerShell as Administrator
# Right-click PowerShell → "Run as administrator"
```

### Common Issues (All Platforms)

#### "pychivalry module not installed" Error

Make sure you have cloned the repository and installed it:

```bash
# Clone if you haven't already
git clone https://github.com/Cyborgninja21/pychivalry.git
cd pychivalry

# Install in editable mode
pip install -e .

# Check it's installed
pip show pychivalry
```

#### Language Server Not Starting

1. **Check Python is accessible:**
   ```bash
   # Linux
   python3 --version
   
   # Windows
   python --version
   ```

2. **Verify pychivalry is installed:**
   ```bash
   # Linux
   pip3 list | grep pychivalry
   
   # Windows
   pip list | findstr pychivalry
   ```

3. **Test the server manually:**
   ```bash
   # Linux
   python3 -m pychivalry.server
   
   # Windows
   python -m pychivalry.server
   ```

4. **Check VS Code output:**
   - Go to **View → Output** (`Ctrl+Shift+U`)
   - Select **"CK3 Language Server"** from the dropdown
   - Look for error messages

#### Extension Not Activating

1. **Verify file extension:** Only `.txt`, `.gui`, `.gfx`, and `.asset` files activate the server
2. **Check the extension is compiled:**
   ```bash
   cd vscode-extension
   npm run compile
   ```
3. **Trust the workspace:** VS Code must trust the workspace
4. **Reload VS Code:** Press `Ctrl+Shift+P` → "Reload Window"

#### Performance Issues

For large files (>1000 lines), add to `settings.json`:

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
- Python version (`python --version` or `python3 --version`)
- VS Code version (Help → About)
- pychivalry version (`pip show pychivalry`)
- Operating system and version
- Relevant log output from VS Code Output panel

---

## Next Steps

Once installed:

1. **Try Examples:** Open files in the `examples/` folder
2. **Configure VS Code:** See [[VSCode-Configuration]]
3. **Learn Features:** See [[CK3-Language-Features]]
4. **Start Modding:** Create your first CK3 event with auto-completion!

---

*Last updated: 2025-12-31*
