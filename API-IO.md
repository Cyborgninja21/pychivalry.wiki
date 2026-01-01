# pygls IO API

**Module:** `pygls.io_`

## Overview

The IO module handles input/output streams for JSON-RPC communication.

## Transport Types

### Standard IO (stdio)

Most common transport for language servers:

```python
server.start_io()
```

Communication via:

- `stdin` for receiving messages
- `stdout` for sending messages

### TCP

Network-based transport:

```python
server.start_tcp("localhost", 8080)
```

### WebSocket

Web-based transport:

```python
server.start_ws("localhost", 8080)
```

## Message Format

### Content Header

LSP messages use HTTP-style headers:

```
Content-Length: 52\r\n
\r\n
{"jsonrpc":"2.0","method":"initialize","params":{}}
```

Required headers:

- `Content-Length` - Length of JSON content in bytes

Optional headers:

- `Content-Type` - Usually `application/vscode-jsonrpc; charset=utf-8`

## Async IO

pygls uses asyncio for asynchronous IO:

```python
import asyncio

async def main():
    # Server runs in event loop
    await server.start_io_async()

asyncio.run(main())
```

## Custom IO

### Custom stdin/stdout

```python
import sys
from io import BytesIO

custom_stdin = BytesIO(b'...')
custom_stdout = BytesIO()

server.start_io(stdin=custom_stdin, stdout=custom_stdout)
```

### File-based IO (for testing)

```python
with open('input.txt', 'rb') as stdin:
    with open('output.txt', 'wb') as stdout:
        server.start_io(stdin=stdin, stdout=stdout)
```

## Debugging IO

### Log all messages

```python
import logging

logging.basicConfig(level=logging.DEBUG)

# pygls will log all incoming/outgoing messages
```

### Message inspection

```python
from pygls.protocol import JsonRPCProtocol

class DebugProtocol(JsonRPCProtocol):
    def data_received(self, data):
        print(f"Received: {data}")
        super().data_received(data)
    
    def _send_data(self, data):
        print(f"Sending: {data}")
        super()._send_data(data)

# Use in server
server = LanguageServer(protocol_cls=DebugProtocol)
```

## Buffer Handling

pygls manages message buffering automatically:

1. Reads incoming data
2. Buffers until complete message received
3. Parses Content-Length header
4. Extracts JSON payload
5. Dispatches to handler

## Error Handling

### Connection Errors

```python
try:
    server.start_io()
except ConnectionError as e:
    print(f"Connection failed: {e}")
```

### Parse Errors

Invalid JSON is handled internally and returns JSON-RPC error response.

## References

- [LSP Base Protocol](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#baseProtocol)
- [JSON-RPC 2.0](https://www.jsonrpc.org/specification)
