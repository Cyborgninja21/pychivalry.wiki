# LSP Threaded Handlers

Guide to running long-running operations in background threads.

## Overview

Some operations are too slow for the main event loop:

- **Large file parsing**: Parsing thousands of lines
- **Cross-file analysis**: Scanning entire workspace
- **External tool calls**: Running linters or formatters

## The @server.thread() Decorator

### Basic Usage

```python
from pygls.server import LanguageServer

server = LanguageServer("my-server", "v1.0")

@server.thread()
@server.feature("textDocument/formatting")
def formatting(ls: LanguageServer, params):
    # This runs in a thread pool
    result = expensive_operation()
    return result
```

### How It Works

1. Request arrives on main event loop
2. Handler dispatched to thread pool
3. Main loop continues handling other requests
4. Thread completes and returns result
5. Result sent back to client

## When to Use Threading

### ✅ Good Candidates

```python
# Large file processing
@server.thread()
@server.feature("textDocument/documentSymbol")
def symbols(ls, params):
    # Parsing 10,000+ line files
    return compute_symbols(params)

# Workspace-wide operations
@server.thread()
@server.feature("workspace/symbol")
def workspace_symbols(ls, params):
    # Scanning all files
    return search_workspace(params)

# External tools
@server.thread()
@server.feature("textDocument/formatting")
def formatting(ls, params):
    # Calling external formatter
    return run_formatter(params)
```

### ❌ Bad Candidates

```python
# Quick operations - don't need threading
@server.feature("textDocument/hover")  # No @thread()
def hover(ls, params):
    # Fast lookup
    return get_hover_info(params)

# Already async operations
@server.feature("textDocument/completion")  # Use async instead
async def completions(ls, params):
    result = await async_operation()
    return result
```

## Thread Safety

### Accessing Workspace

The workspace is thread-safe for reading:

```python
@server.thread()
@server.feature("textDocument/definition")
def definition(ls: LanguageServer, params):
    # Safe: reading from workspace
    doc = ls.workspace.get_text_document(params.text_document.uri)
    return find_definition(doc.source)
```

### Modifying Shared State

Use locks for shared mutable state:

```python
import threading

index_lock = threading.Lock()
document_index = {}

@server.thread()
@server.feature("textDocument/documentSymbol")
def symbols(ls, params):
    # Compute symbols
    symbols = compute_symbols(params)
    
    # Update shared index safely
    with index_lock:
        document_index[params.text_document.uri] = symbols
    
    return symbols
```

### Using Queues

For producer-consumer patterns:

```python
import queue
import threading

work_queue = queue.Queue()

def background_worker():
    while True:
        item = work_queue.get()
        if item is None:
            break
        process(item)
        work_queue.task_done()

worker_thread = threading.Thread(target=background_worker, daemon=True)
worker_thread.start()

@server.thread()
@server.feature("textDocument/didSave")
def did_save(ls, params):
    # Queue work for background processing
    work_queue.put(params.text_document.uri)
```

## Thread Pool Configuration

### Custom Pool Size

```python
# Default is 2 workers
server = LanguageServer("my-server", "v1.0", max_workers=4)
```

### Monitoring Thread Usage

```python
import concurrent.futures

@server.feature("custom/status")
def status(ls: LanguageServer, params):
    pool = ls._thread_pool
    return {
        "workers": pool._max_workers,
        "pending": pool._work_queue.qsize()
    }
```

## Async vs Threading

### When to Use Async

```python
# I/O bound operations that support async
@server.feature("textDocument/hover")
async def hover(ls, params):
    # Async database query
    result = await db.fetch(query)
    return result
```

### When to Use Threading

```python
# CPU bound operations
@server.thread()
@server.feature("textDocument/documentSymbol")
def symbols(ls, params):
    # CPU intensive parsing
    return parse_large_file(params)
```

## Progress Reporting from Threads

```python
@server.thread()
@server.feature("workspace/executeCommand")
def execute_command(ls: LanguageServer, params):
    token = params.work_done_token
    
    if token:
        ls.progress.begin(token, "Processing...")
    
    for i, item in enumerate(items):
        process(item)
        
        if token:
            ls.progress.report(
                token,
                message=f"Step {i+1}/{len(items)}",
                percentage=int((i+1) / len(items) * 100)
            )
    
    if token:
        ls.progress.end(token, "Complete!")
    
    return result
```

## Error Handling

```python
@server.thread()
@server.feature("textDocument/formatting")
def formatting(ls: LanguageServer, params):
    try:
        return format_document(params)
    except Exception as e:
        # Log error
        ls.window_log_message(
            types.LogMessageParams(
                type=types.MessageType.Error,
                message=f"Formatting failed: {e}"
            )
        )
        # Return empty result
        return []
```

## References

- [pygls Documentation](https://pygls.readthedocs.io/)
- [Python threading module](https://docs.python.org/3/library/threading.html)
- [Python concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html)
