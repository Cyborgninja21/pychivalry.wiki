# LSP Document Symbols

Guide to implementing document symbols for outline views and breadcrumbs.

## Overview

Document symbols provide a structural outline of a document, enabling:

- **Outline view** in the sidebar
- **Breadcrumb navigation** at the top of the editor
- **Go to Symbol** command (Ctrl+Shift+O)

## Implementation

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_DOCUMENT_SYMBOL)
def document_symbols(params: types.DocumentSymbolParams):
    uri = params.text_document.uri
    doc = server.workspace.get_text_document(uri)
    
    symbols = []
    
    # Parse document and extract symbols
    ast = parse_document(doc.source)
    
    for node in ast:
        symbol = create_symbol(node)
        if symbol:
            symbols.append(symbol)
    
    return symbols
```

## Symbol Kinds

Common symbol kinds for CK3 modding:

| Kind | Usage | Example |
|------|-------|---------|
| `File` | File-level container | - |
| `Namespace` | Event namespace | `namespace = my_events` |
| `Class` | Event definition | `my_event.001 = { }` |
| `Method` | Effect/trigger blocks | `effect = { }` |
| `Property` | Key-value pairs | `id = test.001` |
| `Variable` | Scripted values | `my_value = { }` |
| `Function` | Scripted effects | `my_effect = { }` |

## Creating Symbols

### Flat Symbol List

```python
def create_symbol(node):
    return types.SymbolInformation(
        name=node.name,
        kind=types.SymbolKind.Function,
        location=types.Location(
            uri=document_uri,
            range=types.Range(
                start=types.Position(line=node.start_line, character=0),
                end=types.Position(line=node.end_line, character=0)
            )
        )
    )
```

### Hierarchical Symbols (Recommended)

```python
def create_document_symbol(node):
    children = []
    for child in node.children:
        child_symbol = create_document_symbol(child)
        if child_symbol:
            children.append(child_symbol)
    
    return types.DocumentSymbol(
        name=node.name,
        kind=get_symbol_kind(node),
        range=types.Range(
            start=types.Position(line=node.start_line, character=0),
            end=types.Position(line=node.end_line, character=0)
        ),
        selection_range=types.Range(
            start=types.Position(line=node.name_line, character=node.name_start),
            end=types.Position(line=node.name_line, character=node.name_end)
        ),
        children=children if children else None
    )
```

## CK3 Event Symbol Example

```python
def extract_event_symbols(ast):
    symbols = []
    
    for node in ast:
        if node.key == "namespace":
            # Namespace declaration
            symbols.append(types.DocumentSymbol(
                name=f"namespace: {node.value}",
                kind=types.SymbolKind.Namespace,
                range=get_range(node),
                selection_range=get_selection_range(node)
            ))
        
        elif "." in str(node.key):
            # Event definition (e.g., my_event.001)
            event_symbol = types.DocumentSymbol(
                name=node.key,
                kind=types.SymbolKind.Class,
                range=get_range(node),
                selection_range=get_selection_range(node),
                children=[]
            )
            
            # Add child symbols for event blocks
            for child in node.children:
                if child.key in ["trigger", "immediate", "option"]:
                    event_symbol.children.append(
                        types.DocumentSymbol(
                            name=child.key,
                            kind=types.SymbolKind.Method,
                            range=get_range(child),
                            selection_range=get_selection_range(child)
                        )
                    )
            
            symbols.append(event_symbol)
    
    return symbols
```

## Result Structure

Example outline for an event file:

```
📁 my_events.txt
├── 📦 namespace: my_events
├── 🔷 my_events.001
│   ├── ⚡ trigger
│   ├── ⚡ immediate
│   ├── ⚡ option
│   └── ⚡ option
└── 🔷 my_events.002
    ├── ⚡ trigger
    ├── ⚡ immediate
    └── ⚡ option
```

## Registration Options

```python
@server.feature(
    types.TEXT_DOCUMENT_DOCUMENT_SYMBOL,
    types.DocumentSymbolOptions(
        label="CK3 Symbols"
    )
)
def document_symbols(params):
    # ...
```

## References

- [LSP Document Symbols](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentSymbol)
- [VS Code Outline View](https://code.visualstudio.com/docs/getstarted/userinterface#_outline-view)
