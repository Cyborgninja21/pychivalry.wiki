# pygls Message Handlers

## Overview

Message handlers are functions that respond to LSP requests and notifications from the client.

## Decorators

### @server.feature

Register a handler for an LSP feature:

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_HOVER)
def hover(ls, params: types.HoverParams):
    return types.Hover(...)
```

### @server.command

Register a handler for a custom command:

```python
@server.command("myServer.doSomething")
def my_command(ls, args):
    # Handle command
    return result
```

### @server.thread

Execute handler in a thread:

```python
@server.thread()
@server.feature(types.TEXT_DOCUMENT_FORMATTING)
def formatting(ls, params):
    # Long-running operation
    return []
```

## Handler Signatures

### With Server Access

```python
@server.feature(types.TEXT_DOCUMENT_COMPLETION)
def completions(ls: LanguageServer, params: types.CompletionParams):
    # Access workspace
    doc = ls.workspace.get_text_document(params.text_document.uri)
    
    # Publish messages
    ls.window_log_message(types.LogMessageParams(...))
    
    return types.CompletionList(...)
```

### Without Server Access

```python
@server.feature(types.TEXT_DOCUMENT_HOVER)
def hover(params: types.HoverParams):
    # Params only - no server access
    return types.Hover(...)
```

### Async Handlers

```python
@server.feature(types.TEXT_DOCUMENT_DEFINITION)
async def definition(ls, params):
    result = await async_lookup()
    return result
```

## Request vs Notification

### Request Handlers

Requests expect a response:

```python
# Client sends request, waits for response
@server.feature(types.TEXT_DOCUMENT_COMPLETION)
def completions(params):
    return types.CompletionList(items=[])  # Must return something
```

### Notification Handlers

Notifications don't expect a response:

```python
# Client sends notification, doesn't wait
@server.feature(types.TEXT_DOCUMENT_DID_OPEN)
def did_open(ls, params):
    # Process but don't return
    pass
```

## Common Handler Patterns

### Document Sync

```python
@server.feature(types.TEXT_DOCUMENT_DID_OPEN)
def did_open(ls: LanguageServer, params: types.DidOpenTextDocumentParams):
    doc = ls.workspace.get_text_document(params.text_document.uri)
    diagnostics = analyze(doc.source)
    ls.publish_diagnostics(params.text_document.uri, diagnostics)

@server.feature(types.TEXT_DOCUMENT_DID_CHANGE)
def did_change(ls: LanguageServer, params: types.DidChangeTextDocumentParams):
    doc = ls.workspace.get_text_document(params.text_document.uri)
    diagnostics = analyze(doc.source)
    ls.publish_diagnostics(params.text_document.uri, diagnostics)

@server.feature(types.TEXT_DOCUMENT_DID_CLOSE)
def did_close(ls: LanguageServer, params: types.DidCloseTextDocumentParams):
    ls.publish_diagnostics(params.text_document.uri, [])
```

### Position-Based

```python
@server.feature(types.TEXT_DOCUMENT_HOVER)
def hover(ls: LanguageServer, params: types.HoverParams):
    doc = ls.workspace.get_text_document(params.text_document.uri)
    line = params.position.line
    char = params.position.character
    
    word = doc.word_at_position(params.position)
    
    if word:
        return types.Hover(
            contents=types.MarkupContent(
                kind=types.MarkupKind.Markdown,
                value=f"**{word}**"
            )
        )
    return None
```

### Range-Based

```python
@server.feature(types.TEXT_DOCUMENT_FORMATTING)
def formatting(ls: LanguageServer, params: types.DocumentFormattingParams):
    doc = ls.workspace.get_text_document(params.text_document.uri)
    
    formatted = format_code(doc.source)
    
    # Return edits covering entire document
    return [types.TextEdit(
        range=types.Range(
            start=types.Position(line=0, character=0),
            end=types.Position(line=len(doc.lines), character=0)
        ),
        new_text=formatted
    )]
```

## Feature Options

### Static Registration

```python
@server.feature(
    types.TEXT_DOCUMENT_COMPLETION,
    types.CompletionOptions(
        trigger_characters=["."],
        resolve_provider=True
    )
)
def completions(params):
    return types.CompletionList(...)
```

### Dynamic Registration

```python
# In initialize handler
async def register_completion():
    await ls.register_capability_async(
        types.RegistrationParams(
            registrations=[
                types.Registration(
                    id="completion-registration",
                    method="textDocument/completion",
                    register_options=types.CompletionRegistrationOptions(
                        document_selector=[
                            types.DocumentFilter(pattern="**/*.py")
                        ],
                        trigger_characters=["."]
                    )
                )
            ]
        )
    )
```

## Error Handling

```python
from pygls.exceptions import JsonRpcException

@server.feature(types.TEXT_DOCUMENT_RENAME)
def rename(ls, params):
    try:
        return do_rename(params)
    except ValueError as e:
        # Return error to client
        raise JsonRpcException(
            code=-32600,
            message=str(e)
        )
```

## References

- [LSP Specification](https://microsoft.github.io/language-server-protocol/)
- [pygls Documentation](https://pygls.readthedocs.io/)
