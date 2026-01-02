# LSP Feature Matrix

Comprehensive feature matrix showing all Language Server Protocol features implemented in pychivalry.

This document tracks the **implementation status** of every LSP handler.

---

## Overview

pychivalry implements the Language Server Protocol for CK3 modding with:

- **24 Document Features** - File-level operations
- **11 Workspace Commands** - Extension commands
- **35 Total Handlers** - Complete LSP coverage
- **70+ Diagnostic Codes** - Comprehensive validation
  - **13 Event Validation Checks** (Phase 1 - Jan 2026)
  - **24 Story Cycle Diagnostics** - Story cycle validation
  - **10+ Style Checks** - Code formatting
  - **5 Scope Timing Checks** - "Golden Rule" validation

---

## Document Features (24)

### Lifecycle & Synchronization

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Initialize** | `initialize` | ✅ Complete | Server capabilities declaration |
| **Shutdown** | `shutdown` | ✅ Complete | Clean server shutdown |
| **Exit** | `exit` | ✅ Complete | Process termination |
| **Did Open** | `textDocument/didOpen` | ✅ Complete | Document opened |
| **Did Change** | `textDocument/didChange` | ✅ Complete | Incremental sync, 150ms debounce |
| **Did Close** | `textDocument/didClose` | ✅ Complete | Document closed |
| **Did Save** | `textDocument/didSave` | ✅ Complete | Document saved |

### Completion

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Completions** | `textDocument/completion` | ✅ Complete | Context-aware, 150+ items |
| **Completion Resolve** | `completionItem/resolve` | ✅ Complete | Documentation on demand |

### Navigation

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Go to Definition** | `textDocument/definition` | ✅ Complete | Events, effects, triggers, scopes |
| **Find References** | `textDocument/references` | ✅ Complete | Workspace-wide search |
| **Document Highlight** | `textDocument/documentHighlight` | ✅ Complete | Highlight all occurrences |
| **Document Links** | `textDocument/documentLink` | ✅ Complete | Clickable paths, URLs, event IDs |

### Symbols

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Document Symbols** | `textDocument/documentSymbol` | ✅ Complete | Hierarchical outline (Ctrl+Shift+O) |
| **Workspace Symbols** | `workspace/symbol` | ✅ Complete | Cross-file search (Ctrl+T) |

### Diagnostics

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Publish Diagnostics** | `textDocument/publishDiagnostics` | ✅ Complete | Real-time error reporting |
| **Pull Diagnostics** | `textDocument/diagnostic` | ✅ Complete | On-demand validation |

### Documentation

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Hover** | `textDocument/hover` | ✅ Complete | Rich Markdown tooltips |
| **Signature Help** | `textDocument/signatureHelp` | ✅ Complete | Parameter hints for 25+ effects |

### Editing

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Code Actions** | `textDocument/codeAction` | ✅ Complete | Quick fixes, refactorings |
| **Rename** | `textDocument/rename` | ✅ Complete | Workspace-wide symbol renaming |
| **Prepare Rename** | `textDocument/prepareRename` | ✅ Complete | Validate rename before starting |
| **Formatting** | `textDocument/formatting` | ✅ Complete | Full document formatting |
| **Range Formatting** | `textDocument/rangeFormatting` | ✅ Complete | Selection formatting |

### Visual Enhancements

| Feature | Handler | Status | Notes |
|---------|---------|--------|-------|
| **Semantic Tokens** | `textDocument/semanticTokens/full` | ✅ Complete | Rich syntax highlighting |
| **Inlay Hints** | `textDocument/inlayHint` | ✅ Complete | Inline type annotations |
| **Code Lens** | `textDocument/codeLens` | ✅ Complete | Reference counts |
| **Folding Ranges** | `textDocument/foldingRange` | ✅ Complete | Code folding |

---

## Workspace Commands (11)

| Command | ID | Description |
|---------|-----|-------------|
| **Restart Server** | `ck3.restartServer` | Restart the language server |
| **Show Output** | `ck3.showOutput` | Open output channel selector |
| **Validate File** | `ck3.validateFile` | Run full validation on current file |
| **Validate Workspace** | `ck3.validateWorkspace` | Validate all CK3 files |
| **Rescan Workspace** | `ck3.rescanWorkspace` | Rebuild symbol index |
| **Clear Diagnostics** | `ck3.clearDiagnostics` | Clear all diagnostics |
| **Show Statistics** | `ck3.showStatistics` | Display server statistics |
| **Generate Localization** | `ck3.generateLocalization` | Generate loc keys for event |
| **Extract Effect** | `ck3.extractScriptedEffect` | Extract to scripted effect |
| **Extract Trigger** | `ck3.extractScriptedTrigger` | Extract to scripted trigger |
| **Open Documentation** | `ck3.openDocs` | Open CK3 modding wiki |

---

## Feature Details

### Completions (textDocument/completion)

**Context-Aware Filtering:**

| Context | Completions Offered |
|---------|---------------------|
| Top-level | `namespace`, event types, scripted blocks |
| After `=` | Value completions based on key |
| In trigger block | Triggers only (no effects) |
| In effect block | Effects only (no triggers) |
| After scope (`.`) | Scope links for current type |
| After `scope:` | Saved scope names |
| In `has_trait =` | Known trait names |
| In `trigger_event =` | Event IDs from workspace |

**Item Count:** 150+ completion items

### Diagnostics (70+ Codes)

**Five-Layer Validation:**

| Layer | Checks | Code Count | Severity |
|-------|--------|------------|----------|
| **Syntax** | Bracket matching, structure | 2 | Error |
| **Semantic** | Unknown effects/triggers, context violations | 3 | Error/Warning |
| **Scope** | Invalid scope chains, undefined saved scopes | 3 | Warning |
| **Event Validation** | Structure, options, portraits, themes (Phase 1) | 13 | Error/Warning/Info |
| **Scope Timing** | "Golden Rule" validation | 5 | Error/Warning |
| **Story Cycles** | Timing, lifecycle hooks, effect groups | 24 | Error/Warning/Hint |
| **Style** | Formatting, whitespace, conventions | 10+ | Warning/Hint |

See [LSP Diagnostic Codes](LSP-Diagnostic-Codes.md) for complete reference.

### Navigation (textDocument/definition)

**Supported Targets:**

| Symbol Type | Navigation |
|-------------|------------|
| Event IDs | Jump to event definition |
| Scripted effects | Jump to effect definition |
| Scripted triggers | Jump to trigger definition |
| Saved scopes | Jump to `save_scope_as` |
| Localization keys | Jump to `.yml` file |
| Modifiers | Jump to modifier definition |
| On-actions | Jump to on-action definition |
| Flags | Jump to `add_*_flag` |

### Rename (textDocument/rename)

**Supported Renames:**

| Symbol Type | Scope | Notes |
|-------------|-------|-------|
| Event IDs | Workspace | Also updates localization keys |
| Saved scopes | File | Updates all references |
| Variables | File | All three variable types |
| Character flags | Workspace | has/add/remove variants |
| Global flags | Workspace | has/set/remove variants |
| Scripted effects | Workspace | Definition + usages |
| Scripted triggers | Workspace | Definition + usages |

### Formatting (textDocument/formatting)

**Formatting Rules:**

| Rule | Before | After |
|------|--------|-------|
| Indentation | spaces/mixed | tabs only |
| Brace placement | varies | same line |
| Operator spacing | `key=value` | `key = value` |
| Block separation | none | blank lines between |
| Trailing whitespace | present | removed |

### Semantic Tokens

**Token Types:**

| Type | Example | Color |
|------|---------|-------|
| `namespace` | `namespace = x` | Purple |
| `keyword` | `if`, `trigger` | Blue |
| `function` | `add_gold`, `has_trait` | Yellow |
| `variable` | `var:my_var` | Cyan |
| `string` | `"text"` | Green |
| `number` | `100`, `1.5` | Orange |
| `comment` | `# comment` | Gray |
| `operator` | `=`, `>=` | White |

### Inlay Hints

**Hint Types:**

| Hint | Example | Shows |
|------|---------|-------|
| Scope type | `scope:friend` | `: character` |
| Chain type | `root.primary_title` | `: landed_title` |
| Iterator type | `every_vassal` | `→ character` |

### Code Actions

**Quick Fixes:**

| Issue | Action |
|-------|--------|
| Unknown effect (typo) | "Did you mean X?" |
| Missing namespace | "Add namespace declaration" |
| Unused saved scope | "Remove save_scope_as" |
| Missing localization | "Generate localization keys" |

**Refactorings:**

| Action | Description |
|--------|-------------|
| Extract scripted effect | Move selection to new file |
| Extract scripted trigger | Move selection to new file |
| Inline scripted block | Replace usage with definition |

---

## Performance Characteristics

| Operation | Target Latency | Actual |
|-----------|---------------|--------|
| Completion | <50ms | ~30ms |
| Hover | <30ms | ~15ms |
| Diagnostics | <100ms | ~60ms |
| Go to Definition | <50ms | ~25ms |
| Find References | <200ms | ~100ms |
| Workspace Symbols | <300ms | ~150ms |
| Formatting | <100ms | ~50ms |
| Rename | <500ms | ~200ms |

---

## Threading Model

| Handler | Thread | Reason |
|---------|--------|--------|
| `didChange` | Main (async) | Fast, debounced |
| `completion` | Main | Needs current state |
| `hover` | Main | Fast lookup |
| `definition` | Main | Fast lookup |
| `references` | Thread Pool | Workspace scan |
| `workspaceSymbol` | Thread Pool | Workspace scan |
| `semanticTokens` | Thread Pool | Full file scan |
| `formatting` | Thread Pool | Full file transform |
| `rename` | Thread Pool | Workspace-wide edit |
| `codeLens` | Thread Pool | Reference counting |
| `inlayHint` | Thread Pool | Full file analysis |
| `foldingRange` | Thread Pool | Full file scan |

---

## Capability Declaration

Server capabilities sent during `initialize`:

```json
{
  "textDocumentSync": {
    "openClose": true,
    "change": 2,
    "save": { "includeText": true }
  },
  "completionProvider": {
    "triggerCharacters": [".", ":", "=", "_", " "],
    "resolveProvider": true
  },
  "hoverProvider": true,
  "definitionProvider": true,
  "referencesProvider": true,
  "documentHighlightProvider": true,
  "documentSymbolProvider": true,
  "workspaceSymbolProvider": true,
  "codeActionProvider": true,
  "renameProvider": { "prepareProvider": true },
  "documentFormattingProvider": true,
  "documentRangeFormattingProvider": true,
  "foldingRangeProvider": true,
  "documentLinkProvider": { "resolveProvider": false },
  "codeLensProvider": { "resolveProvider": true },
  "inlayHintProvider": true,
  "semanticTokensProvider": {
    "legend": { ... },
    "full": true
  },
  "signatureHelpProvider": {
    "triggerCharacters": ["{", "=", " "]
  }
}
```

---

*Last updated: 2025-12-31*
