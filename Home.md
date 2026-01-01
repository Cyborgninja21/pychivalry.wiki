# pychivalry Language Server Wiki

Welcome to the **pychivalry** Language Server documentation! This wiki provides comprehensive documentation for the CK3 modding language server.

## 🚀 Quick Start

pychivalry is a full-featured Language Server Protocol (LSP) implementation for **Crusader Kings 3 (CK3)** modding. It provides intelligent code assistance, validation, and navigation features for CK3 script files.

### Installation

```bash
pip install pychivalry
```

For detailed setup instructions, see the **[[Installation]]** guide.

### VS Code Extension

Install the VS Code extension from the marketplace. For configuration options, see **[[VSCode-Configuration]]**.

### For Developers

Contributing to pychivalry? See the **[[Developer-Quick-Start]]** guide to get your development environment running in minutes.

---

## 📚 Documentation Overview

### Core Modules

The language server is built on these foundational modules:

| Module | Description |
|--------|-------------|
| [[Overview]] | Complete system architecture and feature list |
| [[Parser]] | Script parsing and AST generation |
| [[Scopes]] | CK3 scope system and validation |
| [[Lists]] | List iterators (any_, every_, random_, ordered_) |
| [[Script-Values]] | Script values and formulas |
| [[Variables]] | Variable system (local, character, global) |

### LSP Integration Guides

Learn how to implement Language Server Protocol features:

| Guide | LSP Feature | Description |
|-------|-------------|-------------|
| [[LSP-Hover]] | `textDocument/hover` | Hover documentation |
| [[LSP-Code-Actions]] | `textDocument/codeAction` | Quick fixes & refactoring |
| [[LSP-Completions]] | `textDocument/completion` | Code completion |
| [[LSP-Diagnostics-Push]] | `textDocument/publishDiagnostics` | Server-pushed diagnostics |
| [[LSP-Diagnostics-Pull]] | `textDocument/diagnostic` | Client-requested diagnostics |
| [[LSP-Navigation]] | `textDocument/definition` | Go to definition & references |
| [[LSP-Symbols]] | `textDocument/documentSymbol` | Document outline & search |
| [[LSP-Rename]] | `textDocument/rename` | Symbol renaming |
| [[LSP-Formatting]] | `textDocument/formatting` | Code formatting |
| [[LSP-Code-Lens]] | `textDocument/codeLens` | Inline annotations |
| [[LSP-Inlay-Hints]] | `textDocument/inlayHint` | Inline type hints |
| [[LSP-Semantic-Tokens]] | `textDocument/semanticTokens` | Syntax highlighting |
| [[LSP-Document-Color]] | `textDocument/documentColor` | Color picker |
| [[LSP-Document-Links]] | `textDocument/documentLink` | Clickable links |
| [[LSP-Threading]] | Threading | Non-blocking operations |

### Python API Reference

| Module | Description |
|--------|-------------|
| [[API-Overview]] | Python API introduction |
| [[API-Servers]] | Language server implementation |
| [[API-Clients]] | Language client implementation |
| [[API-Protocol]] | JSON-RPC protocol |
| [[API-Types]] | Protocol types and data structures |
| [[API-Workspace]] | Workspace management |
| [[API-IO]] | Input/output handling |
| [[API-URIs]] | URI handling utilities |
| [[API-Logging]] | Logging configuration |
| [[API-Message-Handlers]] | LSP message handlers |
| [[API-Built-In-Features]] | Built-in server features |
| [[Semantic-Tokens-Encoding]] | Semantic token encoding/decoding |

### Testing & Development

| Guide | Description |
|-------|-------------|
| [[Testing-Guide]] | Complete testing guide |
| [[Test-Implementation-Notes]] | Test API alignment notes |

---

## ✅ Features

### Core Parsing & Validation

- **Full CK3 script parsing** with error recovery
- **Three-layer validation**: Syntax, Semantic, Scope
- **Data-driven scope system** with YAML definitions
- **Real-time diagnostics** with LSP severity levels

### Intelligent Code Assistance

- **Context-aware completions** filtered by block type
- **Rich hover documentation** with Markdown formatting
- **Scope-aware suggestions** after dot notation
- **Snippet templates** for common patterns

### Navigation & Search

- **Go to definition** for events, scripted blocks, saved scopes
- **Find references** with declaration filtering
- **Document outline** with hierarchical symbols
- **Workspace search** with partial matching

### Code Quality Tools

- **Quick fixes** for typos with "Did you mean?" suggestions
- **Auto-fix** for missing namespace declarations
- **Refactorings**: Extract scripted effect/trigger
- **Generate localization keys** for events

### Visual Enhancements

- **Semantic tokens** for accurate syntax highlighting
- **Inlay hints** showing scope types
- **Code lens** with reference counts
- **Action buttons** for quick navigation

---

## 📊 Implementation Statistics

- **1126+ tests** with 100% pass rate
- **19 modules** implementing all features
- **~13,200 lines** of production code
- **100%** deployment plan coverage

---

## 🔗 External Resources

- [GitHub Repository](https://github.com/Cyborgninja21/pychivalry)
- [pygls Documentation](https://pygls.readthedocs.io/)
- [LSP Specification](https://microsoft.github.io/language-server-protocol/specification.html)
- [CK3 Modding Wiki](https://ck3.paradoxwikis.com/Modding)

---

## License

See [LICENSE](https://github.com/Cyborgninja21/pychivalry/blob/main/LICENSE) for details.
