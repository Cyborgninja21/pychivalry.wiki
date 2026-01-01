# LSP Code Lens

Guide to implementing code lens - inline, actionable information above code.

## Overview

Code lens displays contextual information directly in the editor:

- **Reference counts**: "3 references"
- **Run/Debug actions**: "▶ Run Test"
- **Last modified**: "John Doe, 2 days ago"
- **Custom actions**: Any clickable command

## Implementation

### Basic Code Lens

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_CODE_LENS)
def code_lens(params: types.CodeLensParams):
    uri = params.text_document.uri
    doc = server.workspace.get_text_document(uri)
    
    lenses = []
    ast = parse_document(doc.source)
    
    for node in ast:
        if is_event_definition(node):
            # Add reference count lens
            ref_count = count_references(node.name)
            lenses.append(types.CodeLens(
                range=types.Range(
                    start=types.Position(line=node.line, character=0),
                    end=types.Position(line=node.line, character=len(node.name))
                ),
                command=types.Command(
                    title=f"{ref_count} references",
                    command="myServer.showReferences",
                    arguments=[uri, node.name]
                )
            ))
    
    return lenses
```

### Resolve Code Lens (Lazy Loading)

```python
@server.feature(types.CODE_LENS_RESOLVE)
def code_lens_resolve(lens: types.CodeLens):
    # Compute expensive data here
    if lens.data:
        symbol_name = lens.data.get("symbol")
        ref_count = count_references(symbol_name)
        
        lens.command = types.Command(
            title=f"{ref_count} references",
            command="myServer.showReferences",
            arguments=[symbol_name]
        )
    
    return lens
```

## CK3 Code Lens Examples

### Event Reference Counter

```python
def get_event_lenses(doc, ast):
    lenses = []
    
    for event in find_events(ast):
        # Count trigger_event = this_event.id
        usage_count = count_event_usages(event.id)
        
        lenses.append(types.CodeLens(
            range=get_name_range(event),
            command=types.Command(
                title=f"⚡ {usage_count} triggers",
                command="ck3.showEventUsages",
                arguments=[event.id]
            )
        ))
    
    return lenses
```

### Scripted Effect/Trigger Lens

```python
def get_scripted_block_lenses(doc, ast):
    lenses = []
    
    for block in find_scripted_blocks(ast):
        usage_count = count_block_usages(block.name)
        
        lenses.append(types.CodeLens(
            range=get_name_range(block),
            command=types.Command(
                title=f"📎 {usage_count} usages",
                command="ck3.showBlockUsages",
                arguments=[block.name, block.type]
            )
        ))
    
    return lenses
```

### Test Event Lens

```python
def get_test_event_lenses(doc, ast):
    lenses = []
    
    for event in find_events(ast):
        # Add "Run Event" lens
        lenses.append(types.CodeLens(
            range=get_name_range(event),
            command=types.Command(
                title="▶ Test Event",
                command="ck3.testEvent",
                arguments=[event.id]
            )
        ))
    
    return lenses
```

## Registration Options

```python
@server.feature(
    types.TEXT_DOCUMENT_CODE_LENS,
    types.CodeLensOptions(resolve_provider=True)
)
def code_lens(params):
    # ...
```

## Command Implementation

Register the commands that code lenses trigger:

```python
@server.command("ck3.showEventUsages")
def show_event_usages(ls, args):
    event_id = args[0]
    # Show references in UI
    ls.window_show_message(
        types.ShowMessageParams(
            type=types.MessageType.Info,
            message=f"Finding usages of {event_id}..."
        )
    )
```

## Data Pattern for Resolve

For expensive computations, use data + resolve:

```python
@server.feature(types.TEXT_DOCUMENT_CODE_LENS)
def code_lens(params):
    lenses = []
    
    for event in find_events(ast):
        # Don't compute reference count yet
        lenses.append(types.CodeLens(
            range=get_name_range(event),
            data={"type": "references", "symbol": event.id}
            # No command - will be resolved later
        ))
    
    return lenses

@server.feature(types.CODE_LENS_RESOLVE)
def code_lens_resolve(lens):
    if lens.data.get("type") == "references":
        symbol = lens.data["symbol"]
        count = count_references(symbol)  # Expensive computation
        
        lens.command = types.Command(
            title=f"{count} references",
            command="myServer.showReferences",
            arguments=[symbol]
        )
    
    return lens
```

## Visual Example

```
  1 references | ▶ Test Event
my_event.001 = {
    type = character_event
    ...
}

  5 references | ▶ Test Event  
my_event.002 = {
    ...
}
```

## References

- [LSP Code Lens](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_codeLens)
