# pygls Workspace API

**Module:** `pygls.workspace`

## Overview

The workspace module manages documents, workspace folders, and configuration.

## Classes

### Workspace

Manages the workspace state.

```python
from pygls.workspace import Workspace

workspace = Workspace(root_uri="file:///my-project")
```

**Properties:**

| Property | Description |
|----------|-------------|
| `root_uri` | Root URI of the workspace |
| `root_path` | Root path (deprecated, use root_uri) |
| `folders` | List of workspace folders |
| `text_documents` | Dictionary of open documents |

**Methods:**

| Method | Description |
|--------|-------------|
| `get_text_document(uri)` | Get document by URI |
| `put_text_document(doc)` | Add document to workspace |
| `remove_text_document(uri)` | Remove document from workspace |
| `update_text_document(params)` | Apply changes to document |

### TextDocument

Represents an open text document.

```python
from pygls.workspace import TextDocument

doc = TextDocument(uri="file:///example.txt", source="content")
```

**Properties:**

| Property | Description |
|----------|-------------|
| `uri` | Document URI |
| `version` | Document version |
| `source` | Full document content |
| `lines` | List of lines |
| `language_id` | Language identifier |

**Methods:**

| Method | Description |
|--------|-------------|
| `word_at_position(position)` | Get word at position |
| `lines_count` | Number of lines |
| `position_codec` | Position encoding |

## Usage Examples

### Getting Document Content

```python
@server.feature('textDocument/hover')
def hover(ls: LanguageServer, params: HoverParams):
    # Get the document
    doc = ls.workspace.get_text_document(params.text_document.uri)
    
    # Access content
    full_text = doc.source
    lines = doc.lines
    line_count = doc.lines_count
    
    # Get word at cursor
    word = doc.word_at_position(params.position)
    
    return Hover(...)
```

### Working with Positions

```python
@server.feature('textDocument/definition')
def definition(ls: LanguageServer, params: DefinitionParams):
    doc = ls.workspace.get_text_document(params.text_document.uri)
    
    # Get specific line
    line_num = params.position.line
    if line_num < len(doc.lines):
        line = doc.lines[line_num]
        
        # Get character position
        char_pos = params.position.character
        # ... process line at position
```

### Handling Document Changes

```python
@server.feature('textDocument/didChange')
def did_change(ls: LanguageServer, params: DidChangeTextDocumentParams):
    # Workspace automatically updates the document
    # You can access the updated content:
    doc = ls.workspace.get_text_document(params.text_document.uri)
    
    # Re-analyze the document
    diagnostics = analyze(doc.source)
    
    # Publish new diagnostics
    ls.publish_diagnostics(params.text_document.uri, diagnostics)
```

### Multiple Workspace Folders

```python
@server.feature('workspace/didChangeWorkspaceFolders')
def workspace_folders_changed(ls: LanguageServer, params):
    for added in params.event.added:
        print(f"Added folder: {added.uri}")
        # Index new folder
    
    for removed in params.event.removed:
        print(f"Removed folder: {removed.uri}")
        # Clean up removed folder
```

### Iterating All Documents

```python
def analyze_all_documents(ls: LanguageServer):
    for uri, doc in ls.workspace.text_documents.items():
        diagnostics = analyze(doc.source)
        ls.publish_diagnostics(uri, diagnostics)
```

## Document Lifecycle

### 1. Document Opened

```python
@server.feature('textDocument/didOpen')
def did_open(ls: LanguageServer, params: DidOpenTextDocumentParams):
    # Document added to workspace automatically
    doc = ls.workspace.get_text_document(params.text_document.uri)
    
    # Initial analysis
    diagnostics = analyze(doc.source)
    ls.publish_diagnostics(params.text_document.uri, diagnostics)
```

### 2. Document Changed

```python
@server.feature('textDocument/didChange')
def did_change(ls: LanguageServer, params: DidChangeTextDocumentParams):
    # Document updated automatically
    # Re-analyze with new content
    doc = ls.workspace.get_text_document(params.text_document.uri)
    diagnostics = analyze(doc.source)
    ls.publish_diagnostics(params.text_document.uri, diagnostics)
```

### 3. Document Saved

```python
@server.feature('textDocument/didSave')
def did_save(ls: LanguageServer, params: DidSaveTextDocumentParams):
    # Optional: Do something on save
    pass
```

### 4. Document Closed

```python
@server.feature('textDocument/didClose')
def did_close(ls: LanguageServer, params: DidCloseTextDocumentParams):
    # Document removed from workspace automatically
    # Optional: Clear diagnostics
    ls.publish_diagnostics(params.text_document.uri, [])
```

## Position Encoding

pygls handles position encoding automatically based on client capabilities:

- UTF-16 (default)
- UTF-32
- UTF-8

```python
# Access position codec
doc = ls.workspace.get_text_document(uri)
codec = doc.position_codec

# Convert positions if needed
# (Usually not necessary - pygls handles this)
```

## References

- [pygls Documentation](https://pygls.readthedocs.io/)
- [LSP Text Document Sync](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_synchronization)
