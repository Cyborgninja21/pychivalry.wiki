# pygls Clients API

**Module:** `pygls.lsp.client`

## Classes

### JsonRPCClient

Base client class for JSON-RPC communication.

**Parameters:**

- `protocol_cls` - Protocol implementation class
- `converter_factory` - Factory function for cattrs converter

**Methods:**

| Method | Description |
|--------|-------------|
| `connect_stdio(cmd)` | Connect via stdio |
| `connect_tcp(host, port)` | Connect via TCP |
| `connect_ws(url)` | Connect via WebSocket |

### LanguageClient

Extended client class with LSP-specific functionality.

```python
from pygls.lsp.client import LanguageClient

client = LanguageClient("my-client", "v1.0")
```

## Basic Usage

### Connect to Server

```python
import asyncio
from pygls.lsp.client import LanguageClient

async def main():
    client = LanguageClient("my-client", "v1.0")
    
    # Start server process and connect via stdio
    await client.connect_stdio(["python", "my_server.py"])
    
    # Initialize
    result = await client.initialize_async(InitializeParams(...))
    
    # Notify initialized
    client.initialized(InitializedParams())
    
    # ... use client ...
    
    # Shutdown
    await client.shutdown_async()
    client.exit()

asyncio.run(main())
```

### Make Requests

```python
# Sync request (blocking)
result = client.hover(HoverParams(...))

# Async request
result = await client.hover_async(HoverParams(...))
```

### Send Notifications

```python
# Document opened
client.text_document_did_open(DidOpenTextDocumentParams(
    text_document=TextDocumentItem(
        uri="file:///example.txt",
        language_id="plaintext",
        version=1,
        text="Hello world"
    )
))

# Document changed
client.text_document_did_change(DidChangeTextDocumentParams(
    text_document=VersionedTextDocumentIdentifier(
        uri="file:///example.txt",
        version=2
    ),
    content_changes=[TextDocumentContentChangeEvent(
        text="Updated content"
    )]
))
```

## Handling Responses

### Server Requests

```python
@client.feature('window/showMessageRequest')
def show_message_request(params: ShowMessageRequestParams):
    # Handle server request
    return MessageActionItem(title="OK")
```

### Server Notifications

```python
@client.feature('textDocument/publishDiagnostics')
def on_diagnostics(params: PublishDiagnosticsParams):
    for diagnostic in params.diagnostics:
        print(f"[{diagnostic.severity}] {diagnostic.message}")
```

## Full Example

```python
import asyncio
from lsprotocol import types
from pygls.lsp.client import LanguageClient

async def run_client():
    client = LanguageClient("test-client", "v1.0")
    
    # Track diagnostics
    diagnostics = []
    
    @client.feature('textDocument/publishDiagnostics')
    def on_diagnostics(params):
        diagnostics.extend(params.diagnostics)
    
    # Connect to server
    await client.connect_stdio(["python", "server.py"])
    
    # Initialize
    init_result = await client.initialize_async(
        types.InitializeParams(
            capabilities=types.ClientCapabilities(),
            root_uri="file:///workspace"
        )
    )
    
    print(f"Server: {init_result.server_info.name}")
    client.initialized(types.InitializedParams())
    
    # Open document
    client.text_document_did_open(
        types.DidOpenTextDocumentParams(
            text_document=types.TextDocumentItem(
                uri="file:///workspace/test.txt",
                language_id="plaintext",
                version=1,
                text="test content"
            )
        )
    )
    
    # Wait for diagnostics
    await asyncio.sleep(0.5)
    print(f"Received {len(diagnostics)} diagnostics")
    
    # Get hover
    hover = await client.text_document_hover_async(
        types.HoverParams(
            text_document=types.TextDocumentIdentifier(
                uri="file:///workspace/test.txt"
            ),
            position=types.Position(line=0, character=0)
        )
    )
    
    if hover:
        print(f"Hover: {hover.contents}")
    
    # Shutdown
    await client.shutdown_async()
    client.exit()

asyncio.run(run_client())
```

## References

- [pygls Documentation](https://pygls.readthedocs.io/)
- [LSP Specification](https://microsoft.github.io/language-server-protocol/)
