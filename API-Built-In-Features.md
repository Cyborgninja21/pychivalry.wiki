# pygls Built-In Features

## Overview

pygls provides several built-in features and utilities to help implement common LSP functionality.

## Workspace Features

### Document Management

pygls automatically handles document synchronization:

```python
# Documents are automatically tracked
@server.feature('textDocument/didOpen')
def did_open(ls, params):
    # Document already in workspace
    doc = ls.workspace.get_text_document(params.text_document.uri)
    print(f"Opened: {doc.uri}")
```

### Configuration

Request configuration from client:

```python
async def get_config(ls: LanguageServer):
    config = await ls.workspace_configuration_async(
        types.ConfigurationParams(items=[
            types.ConfigurationItem(
                scope_uri="file:///project",
                section="myExtension"
            )
        ])
    )
    return config
```

### Workspace Folders

Access workspace folders:

```python
@server.feature('initialize')
def initialize(ls, params):
    if params.workspace_folders:
        for folder in params.workspace_folders:
            print(f"Workspace: {folder.uri}")
```

## Progress Reporting

### Work Done Progress

```python
@server.feature('myFeature')
async def my_feature(ls: LanguageServer, params):
    token = "my-progress"
    
    # Create progress
    await ls.work_done_progress.create_async(token)
    
    # Begin progress
    ls.work_done_progress.begin(
        token,
        types.WorkDoneProgressBegin(
            title="Processing",
            cancellable=True,
            percentage=0
        )
    )
    
    # Report progress
    for i in range(10):
        ls.work_done_progress.report(
            token,
            types.WorkDoneProgressReport(
                message=f"Step {i+1}/10",
                percentage=(i+1) * 10
            )
        )
        await asyncio.sleep(0.1)
    
    # End progress
    ls.work_done_progress.end(
        token,
        types.WorkDoneProgressEnd(message="Done!")
    )
```

### Partial Results

For large results, send incrementally:

```python
@server.feature(
    types.TEXT_DOCUMENT_DOCUMENT_SYMBOL,
    types.DocumentSymbolOptions(work_done_progress=True)
)
async def symbols(ls, params, partial_result_token):
    symbols = []
    
    for batch in compute_symbols_batches():
        symbols.extend(batch)
        
        # Send partial result
        if partial_result_token:
            ls.send_partial_result(partial_result_token, batch)
    
    return symbols
```

## Window Messages

### Show Message

```python
# Information popup
ls.window_show_message(
    types.ShowMessageParams(
        type=types.MessageType.Info,
        message="Hello from the server!"
    )
)

# Warning
ls.window_show_message(
    types.ShowMessageParams(
        type=types.MessageType.Warning,
        message="Something might be wrong"
    )
)
```

### Log Message

```python
ls.window_log_message(
    types.LogMessageParams(
        type=types.MessageType.Log,
        message="Debug information"
    )
)
```

### Message Request

```python
response = await ls.window_show_message_request_async(
    types.ShowMessageRequestParams(
        type=types.MessageType.Info,
        message="Choose an option:",
        actions=[
            types.MessageActionItem(title="Option A"),
            types.MessageActionItem(title="Option B")
        ]
    )
)

if response:
    print(f"User chose: {response.title}")
```

## Diagnostics

### Publish Diagnostics

```python
def publish_diagnostics(ls: LanguageServer, uri: str, diagnostics: list):
    ls.publish_diagnostics(uri, diagnostics)

# Example usage
diagnostics = [
    types.Diagnostic(
        range=types.Range(
            start=types.Position(line=0, character=0),
            end=types.Position(line=0, character=5)
        ),
        message="Error message",
        severity=types.DiagnosticSeverity.Error,
        source="my-lsp"
    )
]
publish_diagnostics(ls, "file:///example.txt", diagnostics)
```

### Clear Diagnostics

```python
# Publish empty list to clear
ls.publish_diagnostics(uri, [])
```

## Capabilities

### Client Capabilities

Check what the client supports:

```python
@server.feature('initialize')
def initialize(ls, params):
    caps = params.capabilities
    
    # Check completion support
    if caps.text_document and caps.text_document.completion:
        if caps.text_document.completion.completion_item:
            if caps.text_document.completion.completion_item.snippet_support:
                print("Client supports snippets!")
    
    # Check workspace capabilities
    if caps.workspace and caps.workspace.workspace_edit:
        print("Client supports workspace edits")
```

### Server Capabilities

Declare what the server supports:

```python
@server.feature('initialize')
def initialize(ls, params):
    return types.InitializeResult(
        capabilities=types.ServerCapabilities(
            text_document_sync=types.TextDocumentSyncOptions(
                open_close=True,
                change=types.TextDocumentSyncKind.Incremental
            ),
            completion_provider=types.CompletionOptions(
                trigger_characters=["."]
            ),
            hover_provider=True,
            definition_provider=True
        )
    )
```

## Threading

### Thread Pool

Long-running operations in thread pool:

```python
@server.thread()
@server.feature(types.TEXT_DOCUMENT_FORMATTING)
def formatting(ls, params):
    # Runs in thread pool, doesn't block event loop
    result = expensive_operation()
    return result
```

### Custom Thread Pool Size

```python
server = LanguageServer("my-server", "v1.0", max_workers=4)
```

## References

- [pygls Documentation](https://pygls.readthedocs.io/)
- [LSP Specification](https://microsoft.github.io/language-server-protocol/)
