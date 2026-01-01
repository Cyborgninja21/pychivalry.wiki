# LSP Completions Implementation

> Based on pygls JSON server example

## Overview

This implements the [textDocument/completion](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_completion) request.

Code completion provides intelligent suggestions as users type, helping them write code faster and with fewer errors.

## Complete Code Example

```python
from lsprotocol import types

from pygls.cli import start_server
from pygls.lsp.server import LanguageServer


server = LanguageServer("completion-server", "v0.1")


@server.feature(
    types.TEXT_DOCUMENT_COMPLETION,
    types.CompletionOptions(trigger_characters=[",", "."], all_commit_characters=[":"]),
)
def completions(params: types.CompletionParams) -> types.CompletionList:
    """Returns completion items."""
    document = server.workspace.get_text_document(params.text_document.uri)
    position = params.position
    
    # Get context (what's on the line before cursor)
    line = document.lines[position.line]
    line_before_cursor = line[:position.character]
    
    items = []
    
    # Add keyword completions
    keywords = ["trigger", "effect", "option", "immediate", "desc"]
    for keyword in keywords:
        items.append(
            types.CompletionItem(
                label=keyword,
                kind=types.CompletionItemKind.Keyword,
                detail=f"CK3 {keyword} block",
                insert_text=f"{keyword} = {{\n\t$0\n}}",
                insert_text_format=types.InsertTextFormat.Snippet,
            )
        )
    
    # Add scope completions after dot
    if line_before_cursor.rstrip().endswith("."):
        scope_items = ["liege", "spouse", "primary_title", "capital_county"]
        items = [
            types.CompletionItem(
                label=scope,
                kind=types.CompletionItemKind.Property,
                detail="Scope link",
            )
            for scope in scope_items
        ]
    
    return types.CompletionList(is_incomplete=False, items=items)


if __name__ == "__main__":
    start_server(server)
```

## Key Concepts

### 1. CompletionOptions

Configure when completions are triggered:

```python
@server.feature(
    types.TEXT_DOCUMENT_COMPLETION,
    types.CompletionOptions(
        trigger_characters=[",", "."],      # Trigger on these characters
        all_commit_characters=[":"],         # Accept completion with these
        resolve_provider=True,               # Support completion/resolve
    ),
)
def completions(params):
    ...
```

### 2. CompletionItem

Create completion items with various properties:

```python
types.CompletionItem(
    label="my_function",                    # Display text
    kind=types.CompletionItemKind.Function, # Icon type
    detail="(param1, param2) -> str",       # Secondary display text
    documentation="Description...",          # Popup documentation
    insert_text="my_function($1, $2)$0",    # Text to insert
    insert_text_format=types.InsertTextFormat.Snippet,
)
```

### 3. CompletionItemKind

Common completion item kinds:

```python
types.CompletionItemKind.Text
types.CompletionItemKind.Method
types.CompletionItemKind.Function
types.CompletionItemKind.Constructor
types.CompletionItemKind.Field
types.CompletionItemKind.Variable
types.CompletionItemKind.Class
types.CompletionItemKind.Interface
types.CompletionItemKind.Module
types.CompletionItemKind.Property
types.CompletionItemKind.Unit
types.CompletionItemKind.Value
types.CompletionItemKind.Enum
types.CompletionItemKind.Keyword
types.CompletionItemKind.Snippet
types.CompletionItemKind.Color
types.CompletionItemKind.File
types.CompletionItemKind.Reference
types.CompletionItemKind.Folder
types.CompletionItemKind.EnumMember
types.CompletionItemKind.Constant
types.CompletionItemKind.Struct
types.CompletionItemKind.Event
types.CompletionItemKind.Operator
types.CompletionItemKind.TypeParameter
```

### 4. Snippets

Use placeholders in snippets:

```python
# $1, $2, etc. - Tab stops
# ${1:default} - Tab stop with default value
# $0 - Final cursor position

insert_text="trigger = {\n\t${1:condition} = ${2:yes}\n}$0"
```

### 5. CompletionList

Return a list of completion items:

```python
return types.CompletionList(
    is_incomplete=False,  # True if more results available
    items=items,
)
```

## Context-Aware Completions

```python
def completions(params: types.CompletionParams):
    document = server.workspace.get_text_document(params.text_document.uri)
    position = params.position
    
    # Get line content
    line = document.lines[position.line]
    line_before_cursor = line[:position.character]
    
    # Check context
    if "trigger" in line_before_cursor:
        # Return trigger-specific completions
        return trigger_completions()
    elif "effect" in line_before_cursor:
        # Return effect-specific completions
        return effect_completions()
    else:
        # Return general completions
        return general_completions()
```

## Completion Resolve

For expensive operations, defer to resolve:

```python
@server.feature(types.TEXT_DOCUMENT_COMPLETION)
def completions(params):
    # Return items without documentation
    return types.CompletionList(
        items=[
            types.CompletionItem(
                label="expensive_item",
                data={"id": "123"},  # Store data for resolve
            )
        ]
    )

@server.feature(types.COMPLETION_ITEM_RESOLVE)
def completion_resolve(item: types.CompletionItem):
    # Load expensive documentation
    item.documentation = load_documentation(item.data["id"])
    return item
```

## CompletionItem Properties

| Property | Type | Description |
|----------|------|-------------|
| `label` | `str` | Primary display text |
| `kind` | `CompletionItemKind` | Icon type |
| `detail` | `str` | Secondary info (signature, type) |
| `documentation` | `str` or `MarkupContent` | Full documentation |
| `deprecated` | `bool` | Strike-through appearance |
| `preselect` | `bool` | Pre-select this item |
| `sort_text` | `str` | Custom sort order |
| `filter_text` | `str` | Custom filter text |
| `insert_text` | `str` | Text to insert |
| `insert_text_format` | `InsertTextFormat` | PlainText or Snippet |
| `text_edit` | `TextEdit` | Precise edit with range |
| `additional_text_edits` | `List[TextEdit]` | Auto-imports, etc. |
| `commit_characters` | `List[str]` | Accept completion characters |
| `command` | `Command` | Command after insertion |
| `data` | `Any` | Custom data for resolve |

## References

- [LSP Specification - textDocument/completion](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_completion)
- [LSP Specification - completionItem/resolve](https://microsoft.github.io/language-server-protocol/specification.html#completionItem_resolve)
