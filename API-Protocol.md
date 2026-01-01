# pygls Protocol API

**Module:** `pygls.protocol`

## Overview

The protocol module handles JSON-RPC communication between language servers and clients.

## Classes

### JsonRPCProtocol

Base protocol class implementing JSON-RPC 2.0.

**Key Methods:**

| Method | Description |
|--------|-------------|
| `get_message_type(method)` | Get type for a method |
| `notify(method, params)` | Send notification |
| `send_request(method, params, callback)` | Send request |
| `send_response(request_id, result)` | Send response |
| `send_error(request_id, error)` | Send error response |
| `register_feature(method, handler)` | Register feature handler |

### LanguageServerProtocol

Extends `JsonRPCProtocol` with LSP-specific functionality.

## Message Types

### Request

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "textDocument/completion",
    "params": { ... }
}
```

### Response

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": { ... }
}
```

### Notification

```json
{
    "jsonrpc": "2.0",
    "method": "textDocument/didOpen",
    "params": { ... }
}
```

### Error Response

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "error": {
        "code": -32600,
        "message": "Invalid Request"
    }
}
```

## Error Codes

| Code | Meaning |
|------|---------|
| -32700 | Parse error |
| -32600 | Invalid request |
| -32601 | Method not found |
| -32602 | Invalid params |
| -32603 | Internal error |
| -32002 | Server not initialized |
| -32001 | Unknown error code |
| -32800 | Request cancelled |

## Message Handling

### Request Handling Flow

1. Protocol receives JSON message
2. Message parsed and validated
3. Handler lookup by method name
4. Handler invoked with params
5. Result serialized and sent back

### Notification Handling Flow

1. Protocol receives JSON message
2. Message parsed and validated
3. Handler lookup by method name
4. Handler invoked with params
5. No response sent

## Custom Protocol Extension

```python
from pygls.protocol import JsonRPCProtocol

class MyProtocol(JsonRPCProtocol):
    def handle_request(self, message):
        # Custom request handling
        return super().handle_request(message)
    
    def handle_notification(self, message):
        # Custom notification handling
        return super().handle_notification(message)

# Use in server
server = JsonRPCServer(protocol_cls=MyProtocol)
```

## References

- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [LSP Specification](https://microsoft.github.io/language-server-protocol/)
