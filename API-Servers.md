# pygls Servers API

**Module:** `pygls.server`

## Classes

### JsonRPCServer

Base server class for JSON-RPC communication.

**Parameters:**

- `protocol_cls` - Protocol implementation that should derive from `JsonRPCProtocol`
- `converter_factory` - Factory function to use when constructing a cattrs converter
- `max_workers` - Maximum number of workers for `ThreadPoolExecutor`

**Methods:**

| Method | Description |
|--------|-------------|
| `command(command_name)` | Decorator to register custom commands |
| `feature(feature_name, options)` | Decorator to register LSP features |
| `report_server_error(error, source)` | Default error reporter |
| `shutdown()` | Shutdown server |
| `start_io(stdin, stdout)` | Start an IO server |
| `start_tcp(host, port)` | Start TCP server |
| `start_ws(host, port)` | Start WebSocket server |
| `thread()` | Decorator to execute function in a thread |

### LanguageServer

Extended server class with LSP-specific functionality.

```python
from pygls.lsp.server import LanguageServer

server = LanguageServer("my-server", "v1.0")
```

**Additional Methods:**

| Method | Description |
|--------|-------------|
| `workspace` | Access to workspace management |
| `work_done_progress` | Progress reporting |
| `text_document_publish_diagnostics(params)` | Publish diagnostics |
| `workspace_configuration(params)` | Request configuration |
| `workspace_configuration_async(params)` | Async configuration request |
| `client_register_capability_async(params)` | Dynamic capability registration |
| `client_unregister_capability_async(params)` | Dynamic capability unregistration |
| `window_show_message(params)` | Show message to user |
| `window_log_message(params)` | Log message |

## Feature Registration

### Basic Feature

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_HOVER)
def hover(ls: LanguageServer, params: types.HoverParams):
    return types.Hover(contents=types.MarkupContent(...))
```

### Feature with Options

```python
@server.feature(
    types.TEXT_DOCUMENT_COMPLETION,
    types.CompletionOptions(trigger_characters=["."])
)
def completions(params: types.CompletionParams):
    return types.CompletionList(...)
```

### Async Feature

```python
@server.feature(types.TEXT_DOCUMENT_DEFINITION)
async def definition(ls, params):
    result = await async_lookup()
    return result
```

### Threaded Feature

```python
@server.thread()
@server.feature(types.TEXT_DOCUMENT_FORMATTING)
def formatting(ls, params):
    # Long-running operation
    return format_document()
```

## Custom Commands

```python
@server.command("myServer.customCommand")
def custom_command(ls: LanguageServer, args):
    # Handle command
    return result
```

## Starting the Server

### Standard IO (most common)

```python
if __name__ == "__main__":
    server.start_io()
```

### TCP

```python
server.start_tcp("localhost", 8080)
```

### WebSocket

```python
server.start_ws("localhost", 8080)
```

## Progress Reporting

```python
@server.feature("myFeature")
async def my_feature(ls: LanguageServer, params):
    token = "my-progress-token"
    
    # Create progress
    await ls.work_done_progress.create_async(token)
    
    # Begin
    ls.work_done_progress.begin(
        token,
        types.WorkDoneProgressBegin(
            title="Processing",
            percentage=0,
            cancellable=True
        )
    )
    
    # Report progress
    for i in range(10):
        if ls.work_done_progress.tokens[token].cancelled():
            return  # Handle cancellation
        
        ls.work_done_progress.report(
            token,
            types.WorkDoneProgressReport(
                message=f"Step {i+1}/10",
                percentage=(i+1) * 10
            )
        )
    
    # End
    ls.work_done_progress.end(
        token,
        types.WorkDoneProgressEnd(message="Complete!")
    )
```

## Accessing Workspace

```python
@server.feature(types.TEXT_DOCUMENT_HOVER)
def hover(ls: LanguageServer, params: types.HoverParams):
    # Get document
    document = ls.workspace.get_text_document(params.text_document.uri)
    
    # Access content
    lines = document.lines
    word = document.word_at_position(params.position)
    
    return types.Hover(...)
```

## Error Handling

```python
from pygls.exceptions import JsonRpcException

@server.feature(types.TEXT_DOCUMENT_HOVER)
def hover(ls, params):
    try:
        # Operation that might fail
        result = process(params)
        return result
    except Exception as e:
        ls.window_log_message(
            types.LogMessageParams(
                type=types.MessageType.Error,
                message=f"Error: {e}"
            )
        )
        return None
```

## References

- [pygls Documentation](https://pygls.readthedocs.io/)
- [LSP Specification](https://microsoft.github.io/language-server-protocol/)
