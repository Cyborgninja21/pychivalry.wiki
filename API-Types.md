# pygls Types API

**Module:** `lsprotocol.types`

## Overview

Types are defined in the `lsprotocol` package (separate from pygls). This module provides all LSP data structures.

## Installation

```bash
pip install lsprotocol
```

## Common Types

### Text Document Types

```python
from lsprotocol import types

# Document identifier
doc_id = types.TextDocumentIdentifier(uri="file:///example.txt")

# Versioned identifier
versioned = types.VersionedTextDocumentIdentifier(
    uri="file:///example.txt",
    version=1
)

# Full document item
item = types.TextDocumentItem(
    uri="file:///example.txt",
    language_id="python",
    version=1,
    text="print('hello')"
)
```

### Position and Range

```python
# Position (0-indexed line and character)
pos = types.Position(line=5, character=10)

# Range (start and end positions)
range_ = types.Range(
    start=types.Position(line=5, character=0),
    end=types.Position(line=5, character=20)
)
```

### Location

```python
# Location in a document
location = types.Location(
    uri="file:///example.txt",
    range=types.Range(
        start=types.Position(line=0, character=0),
        end=types.Position(line=0, character=10)
    )
)

# Location with origin range
link = types.LocationLink(
    origin_selection_range=source_range,
    target_uri="file:///target.txt",
    target_range=target_range,
    target_selection_range=target_selection
)
```

### Diagnostics

```python
diagnostic = types.Diagnostic(
    range=types.Range(
        start=types.Position(line=0, character=0),
        end=types.Position(line=0, character=5)
    ),
    message="Undefined variable",
    severity=types.DiagnosticSeverity.Error,
    source="my-lsp",
    code="E001"
)
```

### Completion

```python
# Completion item
item = types.CompletionItem(
    label="my_function",
    kind=types.CompletionItemKind.Function,
    detail="def my_function(x, y)",
    documentation="Function description",
    insert_text="my_function($1, $2)$0",
    insert_text_format=types.InsertTextFormat.Snippet
)

# Completion list
completion_list = types.CompletionList(
    is_incomplete=False,
    items=[item]
)
```

### Hover

```python
hover = types.Hover(
    contents=types.MarkupContent(
        kind=types.MarkupKind.Markdown,
        value="**Function**: my_function\n\nDescription here"
    ),
    range=types.Range(...)
)
```

### Code Actions

```python
action = types.CodeAction(
    title="Extract to function",
    kind=types.CodeActionKind.RefactorExtract,
    edit=types.WorkspaceEdit(
        changes={
            "file:///example.txt": [
                types.TextEdit(range=..., new_text="...")
            ]
        }
    )
)
```

## Enumerations

### DiagnosticSeverity

```python
types.DiagnosticSeverity.Error     # 1
types.DiagnosticSeverity.Warning   # 2
types.DiagnosticSeverity.Information  # 3
types.DiagnosticSeverity.Hint      # 4
```

### CompletionItemKind

```python
types.CompletionItemKind.Text      # 1
types.CompletionItemKind.Method    # 2
types.CompletionItemKind.Function  # 3
types.CompletionItemKind.Constructor  # 4
types.CompletionItemKind.Field     # 5
types.CompletionItemKind.Variable  # 6
types.CompletionItemKind.Class     # 7
types.CompletionItemKind.Interface # 8
types.CompletionItemKind.Module    # 9
types.CompletionItemKind.Property  # 10
# ... and more
```

### SymbolKind

```python
types.SymbolKind.File         # 1
types.SymbolKind.Module       # 2
types.SymbolKind.Namespace    # 3
types.SymbolKind.Package      # 4
types.SymbolKind.Class        # 5
types.SymbolKind.Method       # 6
types.SymbolKind.Property     # 7
types.SymbolKind.Field        # 8
types.SymbolKind.Constructor  # 9
types.SymbolKind.Function     # 12
types.SymbolKind.Variable     # 13
# ... and more
```

### MessageType

```python
types.MessageType.Error    # 1
types.MessageType.Warning  # 2
types.MessageType.Info     # 3
types.MessageType.Log      # 4
```

## LSP Methods (Constants)

```python
# Common method identifiers
types.TEXT_DOCUMENT_DID_OPEN
types.TEXT_DOCUMENT_DID_CHANGE
types.TEXT_DOCUMENT_DID_SAVE
types.TEXT_DOCUMENT_DID_CLOSE
types.TEXT_DOCUMENT_COMPLETION
types.TEXT_DOCUMENT_HOVER
types.TEXT_DOCUMENT_DEFINITION
types.TEXT_DOCUMENT_REFERENCES
types.TEXT_DOCUMENT_DOCUMENT_SYMBOL
types.TEXT_DOCUMENT_FORMATTING
types.TEXT_DOCUMENT_CODE_ACTION
types.TEXT_DOCUMENT_RENAME
```

## Parameter Types

```python
# Common parameter types
types.InitializeParams
types.DidOpenTextDocumentParams
types.DidChangeTextDocumentParams
types.CompletionParams
types.HoverParams
types.DefinitionParams
types.ReferenceParams
types.DocumentSymbolParams
types.DocumentFormattingParams
types.CodeActionParams
types.RenameParams
```

## References

- [lsprotocol GitHub](https://github.com/microsoft/lsprotocol)
- [LSP Specification](https://microsoft.github.io/language-server-protocol/)
