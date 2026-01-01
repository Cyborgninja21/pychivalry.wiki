# Developer Quick Start

Get the development environment running in minutes.

This guide walks you through **setting up, building, and testing** the pychivalry language server for development.

---

## VS Code Automated Setup (Recommended)

The fastest way to get started using built-in VS Code tasks.

### One-Click Setup After Cloning

1. **Clone and open the repository:**
   ```bash
   git clone https://github.com/Cyborgninja21/pychivalry.git
   code pychivalry
   ```

2. **Install Recommended Extensions** - VS Code will prompt you to install recommended extensions (Python, Pylance, Black, etc.). Click "Install All".

3. **Run the Setup Task:**
   - Press `Ctrl+Shift+P` → type "Tasks: Run Task" → Enter
   - Select **"Setup Project (After Clone)"**
   - This automatically:
     - Creates the Python virtual environment
     - Installs Python dependencies (including dev tools)
     - Installs Node.js dependencies for the VS Code extension

4. **Start Debugging:**
   - Press `F5` to launch the extension in debug mode
   - A new VS Code window opens with the extension loaded

---

## Available VS Code Tasks

Access via `Ctrl+Shift+P` → "Tasks: Run Task":

| Task | Description |
|------|-------------|
| **Setup Project (After Clone)** | Complete one-time setup - creates venv, installs all dependencies |
| **Install All Dependencies** | Reinstall Python + Node deps (runs in parallel) |
| **Build Extension** | Compile the VS Code extension (`Ctrl+Shift+B`) |
| **Watch Extension** | Auto-rebuild extension on file changes |
| **Package Extension** | Build production `.vsix` file |
| **Run All Tests** | Run pytest → flake8 → mypy in sequence |
| **Run Python Tests** | Run pytest only |
| **Lint Python** | Check code style with flake8 |
| **Type Check Python** | Run mypy type checking |
| **Format Python** | Auto-format code with black |

---

## Debug Configurations

Press `F5` or go to **Run and Debug** (`Ctrl+Shift+D`):

| Configuration | Description |
|---------------|-------------|
| **Run VS Code Extension** | Build and launch extension in debug mode |
| **Run VS Code Extension (No Build)** | Launch without rebuilding (use with Watch task) |
| **Python: Debug Server** | Debug the Python language server directly |

---

## VS Code Testing Sidebar

The project is configured for VS Code's built-in test explorer:

1. Click the **Testing** icon in the sidebar (beaker/flask icon)
2. You'll see all tests from the `tests/` folder
3. Click the play button to run individual tests or all tests
4. Test results appear inline and in the Test Results panel

---

## Manual Setup

If you prefer manual setup or the automated tasks don't work:

### Step 1: Install the Language Server

```bash
# Clone the repository
git clone https://github.com/Cyborgninja21/pychivalry.git
cd pychivalry

# Create a virtual environment
python -m venv .venv

# Activate the environment
# On Linux/macOS:
source ./.venv/bin/activate
# On Windows:
.\.venv\Scripts\activate

# Install the Python package with dev dependencies
pip install -e ".[dev]"

# Verify installation
pychivalry --help
```

### Step 2: Test the Server Standalone

```bash
# Start the server (waits for LSP JSON-RPC input)
python -m pychivalry.server
```

You should see:
```
2025-12-30 07:00:00,000 - pychivalry.server - INFO - Starting CK3 Language Server...
```

Press `Ctrl+C` to stop.

### Step 3: Build the VS Code Extension

```bash
cd vscode-extension

# Install dependencies
npm install

# Build (development mode)
npm run compile

# Or build for production
npm run package
```

### Step 4: Launch in VS Code

1. Open `vscode-extension` folder in VS Code
2. Press `F5` to start debugging
3. In the Extension Development Host window:
   - Open any folder
   - Create a `.txt` file
   - The extension should activate

---

## Verifying the Extension

### Check the Output Panel

1. Go to **View > Output** (`Ctrl+Shift+U`)
2. Select **"CK3 Language Server"** from the dropdown
3. You should see:
   ```
   CK3 Language Server is active!
   Using Python: python
   ```

### Test with Sample Content

Create `hello_ck3.txt`:

```pdx
namespace = hello_world

hello_world.0001 = {
    type = character_event
    title = hello_world.0001.t
    desc = hello_world.0001.desc
    
    immediate = {
        add_gold = 100
    }
    
    option = {
        name = hello_world.0001.a
        add_prestige = 50
    }
}
```

Verify:
- File is recognized as CK3 language
- Output panel shows `Document opened: file:///path/to/hello_ck3.txt`
- Auto-completion works (`Ctrl+Space`)

---

## Debugging Tips

| Issue | What to Check |
|-------|---------------|
| Extension not loading | Check "Extension Host" output channel |
| Server crashes | Check "CK3 Language Server" output for Python errors |
| No syntax highlighting | Verify file extension is `.txt`, `.gui`, `.gfx`, or `.asset` |
| Commands not working | Press `Ctrl+Shift+P` and search for "CK3" |

### Common Issues

#### "Python not found" Error

Set the Python path in settings:
```json
{
  "ck3LanguageServer.pythonPath": "C:\\path\\to\\.venv\\Scripts\\python.exe"
}
```

#### Server Not Responding

```bash
# Verify pychivalry is installed
pip list | grep pychivalry

# Test server manually
python -m pychivalry.server
```

#### Extension Host Crashes

- Check the **Debug Console** in the original VS Code window
- Look for JavaScript/TypeScript errors

---

## Running Tests

### From Command Line

```bash
# All tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=pychivalry --cov-report=html

# Specific test file
pytest tests/test_parser.py -v

# Specific test
pytest tests/test_parser.py::test_parse_event -v
```

### From VS Code

1. Open Testing sidebar
2. Click Run All Tests button
3. Or right-click specific tests

---

## Project Structure

```
pychivalry/
├── pychivalry/              # Main Python package
│   ├── __init__.py
│   ├── server.py            # LSP server
│   ├── parser.py            # CK3 script parser
│   ├── diagnostics.py       # Validation
│   ├── completions.py       # Auto-completion
│   ├── hover.py             # Hover documentation
│   └── ...
├── vscode-extension/        # VS Code extension
│   ├── src/
│   │   └── extension.ts     # Extension entry point
│   ├── package.json         # Extension manifest
│   └── tsconfig.json
├── tests/                   # Test suite
│   ├── test_*.py            # Unit tests
│   ├── integration/         # Integration tests
│   ├── performance/         # Benchmarks
│   └── fixtures/            # Test data
├── examples/                # Sample CK3 scripts
├── pyproject.toml           # Python package config
└── README.md
```

---

## Quick Commands Reference

```bash
# Python Server
pip install -e ".[dev]"       # Install with dev deps
python -m pychivalry.server   # Run server
pytest tests/ -v              # Run tests
black pychivalry/             # Format code
flake8 pychivalry/            # Lint code
mypy pychivalry/              # Type check

# VS Code Extension
cd vscode-extension
npm install                   # Install dependencies
npm run compile               # Build (development)
npm run watch                 # Auto-rebuild
npm run package               # Build production .vsix
npm run lint                  # Check code quality
```

---

## Next Steps

- **Read the Architecture:** See [[Overview]]
- **Understand the Parser:** See [[Parser]]
- **Learn LSP Integration:** See [[LSP-Hover]], [[LSP-Completions]]
- **Run Full Test Suite:** See [[Testing-Guide]]
- **Contribute:** See [CONTRIBUTING.md](https://github.com/Cyborgninja21/pychivalry/blob/main/CONTRIBUTING.md)

---

*Last updated: 2025-12-31*
