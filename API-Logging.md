# pygls Logging API

## Overview

pygls provides logging utilities for debugging and monitoring language servers.

## Basic Configuration

```python
import logging

# Enable debug logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

## Logger Names

pygls uses these logger names:

| Logger | Purpose |
|--------|---------|
| `pygls` | Main pygls logger |
| `pygls.protocol` | Protocol messages |
| `pygls.feature_manager` | Feature registration |

## Log Levels

| Level | When to Use |
|-------|-------------|
| `DEBUG` | Detailed message tracing |
| `INFO` | General operational info |
| `WARNING` | Recoverable issues |
| `ERROR` | Failed operations |
| `CRITICAL` | Server failures |

## Client Logging

Send log messages to the client:

```python
from lsprotocol import types

@server.feature('textDocument/hover')
def hover(ls, params):
    # Log to client window
    ls.window_log_message(
        types.LogMessageParams(
            type=types.MessageType.Info,
            message="Processing hover request"
        )
    )
    
    # Show message to user
    ls.window_show_message(
        types.ShowMessageParams(
            type=types.MessageType.Warning,
            message="Feature not fully implemented"
        )
    )
```

## File Logging

```python
import logging

# Create file handler
handler = logging.FileHandler('server.log')
handler.setLevel(logging.DEBUG)
handler.setFormatter(logging.Formatter(
    '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
))

# Add to pygls logger
logging.getLogger('pygls').addHandler(handler)
```

## Debugging Tips

### Log incoming requests

```python
@server.feature('textDocument/completion')
def completions(ls, params):
    logging.debug(f"Completion request: {params.text_document.uri}")
    logging.debug(f"Position: {params.position}")
    # ...
```

### Log timing

```python
import time
import logging

@server.feature('textDocument/documentSymbol')
def symbols(ls, params):
    start = time.time()
    
    result = compute_symbols(params)
    
    elapsed = time.time() - start
    logging.info(f"Symbols computed in {elapsed:.3f}s")
    
    return result
```

### Log errors with context

```python
import logging
import traceback

@server.feature('textDocument/hover')
def hover(ls, params):
    try:
        return compute_hover(params)
    except Exception as e:
        logging.error(f"Hover failed: {e}")
        logging.debug(traceback.format_exc())
        return None
```

## VS Code Integration

In VS Code, view server logs via:

1. Command Palette → "Output: Show Output Channels"
2. Select your language server name

## Production Configuration

```python
import logging
import sys

def configure_logging(debug: bool = False):
    level = logging.DEBUG if debug else logging.WARNING
    
    # Console handler (stderr)
    console = logging.StreamHandler(sys.stderr)
    console.setLevel(level)
    console.setFormatter(logging.Formatter(
        '%(levelname)s - %(message)s'
    ))
    
    # Configure root logger
    root = logging.getLogger()
    root.setLevel(level)
    root.addHandler(console)
    
    # Reduce noise from other libraries
    logging.getLogger('asyncio').setLevel(logging.WARNING)

# Use in server startup
if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('--debug', action='store_true')
    args = parser.parse_args()
    
    configure_logging(debug=args.debug)
    server.start_io()
```

## References

- [Python logging documentation](https://docs.python.org/3/library/logging.html)
- [LSP Window Notifications](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#window_showMessage)
