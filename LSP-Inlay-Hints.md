# LSP Inlay Hints

Guide to implementing inlay hints - inline type annotations and parameter names.

## Overview

Inlay hints display contextual information inline with code:

- **Type hints**: Show inferred types
- **Parameter names**: Show parameter names at call sites
- **Designators**: Show array indices or keys

## Implementation

### Basic Inlay Hints

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_INLAY_HINT)
def inlay_hints(params: types.InlayHintParams):
    uri = params.text_document.uri
    range_ = params.range
    
    doc = server.workspace.get_text_document(uri)
    hints = []
    
    # Analyze document in range
    ast = parse_document(doc.source)
    
    for node in find_nodes_in_range(ast, range_):
        hint = create_hint(node)
        if hint:
            hints.append(hint)
    
    return hints
```

## CK3 Inlay Hint Examples

### Scope Type Hints

```python
def get_scope_hints(ast, range_):
    """Show inferred scope types."""
    hints = []
    
    for scope_ref in find_scope_references(ast, range_):
        if scope_ref.inferred_type:
            hints.append(types.InlayHint(
                position=types.Position(
                    line=scope_ref.line,
                    character=scope_ref.end_char
                ),
                label=f": {scope_ref.inferred_type}",
                kind=types.InlayHintKind.Type,
                padding_left=False
            ))
    
    return hints
```

**Example output:**

```
root: Character = { save_scope_as = target }
scope:target: Character = { add_gold = 100 }
```

### Parameter Name Hints

```python
def get_parameter_hints(ast, range_):
    """Show parameter names for effects."""
    hints = []
    
    for effect_call in find_effect_calls(ast, range_):
        if effect_call.name == "trigger_event":
            for param in effect_call.params:
                if param.key == "id" and not param.has_label:
                    hints.append(types.InlayHint(
                        position=types.Position(
                            line=param.line,
                            character=param.start_char
                        ),
                        label="id:",
                        kind=types.InlayHintKind.Parameter,
                        padding_right=True
                    ))
    
    return hints
```

**Example output:**

```
trigger_event = { id: my_event.001 }
```

### Value Previews

```python
def get_value_hints(ast, range_):
    """Show computed values for script_values."""
    hints = []
    
    for value_ref in find_value_references(ast, range_):
        computed = compute_value(value_ref.name)
        if computed is not None:
            hints.append(types.InlayHint(
                position=types.Position(
                    line=value_ref.line,
                    character=value_ref.end_char
                ),
                label=f"= {computed}",
                kind=types.InlayHintKind.Type,
                padding_left=True
            ))
    
    return hints
```

**Example output:**

```
add_gold = my_gold_value = 150
```

## Full Implementation

```python
@server.feature(
    types.TEXT_DOCUMENT_INLAY_HINT,
    types.InlayHintOptions(resolve_provider=True)
)
def inlay_hints(params: types.InlayHintParams):
    uri = params.text_document.uri
    range_ = params.range
    
    doc = server.workspace.get_text_document(uri)
    ast = parse_document(doc.source)
    
    hints = []
    
    # Collect different hint types
    hints.extend(get_scope_hints(ast, range_))
    hints.extend(get_parameter_hints(ast, range_))
    hints.extend(get_value_hints(ast, range_))
    
    return hints
```

## Resolve Inlay Hints

For expensive computations:

```python
@server.feature(types.INLAY_HINT_RESOLVE)
def inlay_hint_resolve(hint: types.InlayHint):
    if hint.data:
        # Add tooltip
        hint.tooltip = types.MarkupContent(
            kind=types.MarkupKind.Markdown,
            value=f"**Type**: {hint.data.get('type_name')}\n\n{hint.data.get('docs')}"
        )
    
    return hint
```

## Hint Parts (Complex Labels)

```python
hint = types.InlayHint(
    position=pos,
    label=[
        types.InlayHintLabelPart(
            value="Character",
            tooltip="The character scope type"
        ),
        types.InlayHintLabelPart(
            value="?",
            tooltip="May be null",
            command=types.Command(
                title="Show null check",
                command="myServer.showNullCheck"
            )
        )
    ]
)
```

## Configuration

Allow users to toggle hint types:

```python
class HintConfig:
    show_scope_types: bool = True
    show_parameter_names: bool = True
    show_value_previews: bool = False

@server.feature(types.TEXT_DOCUMENT_INLAY_HINT)
def inlay_hints(params):
    config = get_config()
    hints = []
    
    if config.show_scope_types:
        hints.extend(get_scope_hints(...))
    
    if config.show_parameter_names:
        hints.extend(get_parameter_hints(...))
    
    if config.show_value_previews:
        hints.extend(get_value_hints(...))
    
    return hints
```

## References

- [LSP Inlay Hints](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_inlayHint)
