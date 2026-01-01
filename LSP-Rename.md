# LSP Rename Symbol

Guide to implementing rename symbol functionality.

## Overview

Rename allows users to rename a symbol and all its references across the workspace:

- **Trigger**: F2 key or right-click → Rename Symbol
- **Preview**: Shows all changes before applying
- **Scope**: Can span multiple files

## Implementation

### Basic Rename

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_RENAME)
def rename(params: types.RenameParams):
    uri = params.text_document.uri
    position = params.position
    new_name = params.new_name
    
    # Find the symbol at position
    symbol = find_symbol_at_position(uri, position)
    if not symbol:
        return None
    
    # Find all references
    references = find_all_references(symbol)
    
    # Build workspace edit
    changes = {}
    for ref in references:
        if ref.uri not in changes:
            changes[ref.uri] = []
        
        changes[ref.uri].append(
            types.TextEdit(
                range=ref.range,
                new_text=new_name
            )
        )
    
    return types.WorkspaceEdit(changes=changes)
```

### Prepare Rename (Validation)

```python
@server.feature(types.TEXT_DOCUMENT_PREPARE_RENAME)
def prepare_rename(params: types.PrepareRenameParams):
    uri = params.text_document.uri
    position = params.position
    
    # Find symbol at position
    symbol = find_symbol_at_position(uri, position)
    
    if not symbol:
        # Can't rename at this position
        return None
    
    if symbol.is_builtin:
        # Built-in symbols can't be renamed
        raise Exception("Cannot rename built-in symbol")
    
    # Return the range and placeholder text
    return types.PrepareRenameResult(
        range=symbol.range,
        placeholder=symbol.name
    )
```

## CK3 Rename Example

```python
def rename_ck3_symbol(params: types.RenameParams):
    """Rename CK3 scripted values, effects, or triggers."""
    doc = server.workspace.get_text_document(params.text_document.uri)
    position = params.position
    new_name = params.new_name
    
    # Find word at position
    word = doc.word_at_position(position)
    if not word:
        return None
    
    # Determine symbol type
    symbol_type = identify_symbol_type(doc, position, word)
    
    if symbol_type not in ["scripted_value", "scripted_effect", "scripted_trigger"]:
        return None  # Can't rename this
    
    # Find definition
    definition = find_definition(word, symbol_type)
    if not definition:
        return None
    
    # Find all usages
    usages = find_all_usages(word, symbol_type)
    
    # Build edits
    changes = {}
    
    # Add definition edit
    add_edit(changes, definition.uri, definition.range, new_name)
    
    # Add usage edits
    for usage in usages:
        add_edit(changes, usage.uri, usage.range, new_name)
    
    return types.WorkspaceEdit(changes=changes)

def add_edit(changes, uri, range, new_text):
    if uri not in changes:
        changes[uri] = []
    changes[uri].append(types.TextEdit(range=range, new_text=new_text))
```

## Handling Different Symbol Types

### Scripted Values

```python
# Definition: common/script_values/my_values.txt
my_value = { ... }

# Usages: events/my_events.txt
add_gold = my_value
```

### Scripted Effects

```python
# Definition: common/scripted_effects/my_effects.txt
my_effect = { ... }

# Usages: events/my_events.txt
my_effect = yes
```

### Event IDs

```python
# Definition: events/my_events.txt
my_event.001 = { ... }

# Usages:
trigger_event = my_event.001
```

## Registration Options

```python
@server.feature(
    types.TEXT_DOCUMENT_RENAME,
    types.RenameOptions(
        prepare_provider=True
    )
)
def rename(params):
    # ...
```

## Validation Rules

Before renaming, validate:

```python
def validate_rename(old_name, new_name, symbol_type):
    errors = []
    
    # Check valid identifier
    if not is_valid_identifier(new_name):
        errors.append("Invalid identifier name")
    
    # Check for conflicts
    if symbol_exists(new_name, symbol_type):
        errors.append(f"Symbol '{new_name}' already exists")
    
    # Check naming conventions
    if symbol_type == "scripted_effect" and not new_name.endswith("_effect"):
        errors.append("Scripted effects should end with '_effect'")
    
    return errors
```

## Multi-File Rename

For workspace-wide renames:

```python
def find_all_usages_workspace(symbol_name, symbol_type):
    """Find all usages across the workspace."""
    usages = []
    
    for uri, doc in server.workspace.text_documents.items():
        file_usages = find_usages_in_document(doc, symbol_name, symbol_type)
        usages.extend(file_usages)
    
    return usages
```

## References

- [LSP Rename](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_rename)
- [LSP Prepare Rename](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_prepareRename)
