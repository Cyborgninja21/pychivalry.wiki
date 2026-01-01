# pygls URIs API

**Module:** `pygls.uris`

## Overview

The URIs module provides utilities for working with file URIs in the Language Server Protocol.

## Functions

### from_fs_path

Convert filesystem path to URI:

```python
from pygls.uris import from_fs_path

uri = from_fs_path("/home/user/project/file.py")
# Returns: "file:///home/user/project/file.py"

# Windows
uri = from_fs_path("C:\\Users\\user\\project\\file.py")
# Returns: "file:///c%3A/Users/user/project/file.py"
```

### to_fs_path

Convert URI to filesystem path:

```python
from pygls.uris import to_fs_path

path = to_fs_path("file:///home/user/project/file.py")
# Returns: "/home/user/project/file.py"

# Windows
path = to_fs_path("file:///c%3A/Users/user/project/file.py")
# Returns: "C:\\Users\\user\\project\\file.py"
```

### uri_with

Create a new URI with modified components:

```python
from pygls.uris import uri_with

# Change file extension
new_uri = uri_with("file:///project/file.py", path="/project/file.txt")

# Change scheme
new_uri = uri_with("file:///project/file.py", scheme="untitled")
```

### uri_scheme

Get the scheme of a URI:

```python
from pygls.uris import uri_scheme

scheme = uri_scheme("file:///project/file.py")
# Returns: "file"

scheme = uri_scheme("untitled:Untitled-1")
# Returns: "untitled"
```

## Common Patterns

### Normalize paths to URIs

```python
from pygls.uris import from_fs_path, to_fs_path

def normalize_uri(uri_or_path: str) -> str:
    """Ensure we have a valid file URI."""
    if uri_or_path.startswith("file://"):
        return uri_or_path
    return from_fs_path(uri_or_path)
```

### Get filename from URI

```python
from pygls.uris import to_fs_path
import os

def get_filename(uri: str) -> str:
    """Get filename from URI."""
    path = to_fs_path(uri)
    return os.path.basename(path)
```

### Check if URI is file

```python
from pygls.uris import uri_scheme

def is_file_uri(uri: str) -> bool:
    """Check if URI is a file URI."""
    return uri_scheme(uri) == "file"
```

### Join URI with relative path

```python
from pygls.uris import to_fs_path, from_fs_path
import os

def join_uri(base_uri: str, relative_path: str) -> str:
    """Join base URI with relative path."""
    base_path = to_fs_path(base_uri)
    base_dir = os.path.dirname(base_path)
    full_path = os.path.join(base_dir, relative_path)
    return from_fs_path(os.path.normpath(full_path))
```

## URI Components

A file URI has these components:

```
file:///path/to/file.py
│     │ │
│     │ └── Path (URL encoded)
│     └── Authority (empty for local files)
└── Scheme
```

## Special URIs

### Untitled Documents

```python
# VS Code untitled documents
uri = "untitled:Untitled-1"
uri = "untitled:Untitled-2.py"
```

### Virtual Documents

```python
# Read-only virtual documents
uri = "git:/path/to/file.py?ref=HEAD"
uri = "vscode-notebook-cell:/path/notebook.ipynb#cell1"
```

## Platform Handling

pygls handles platform differences automatically:

### Unix

```python
from_fs_path("/home/user/file.py")
# "file:///home/user/file.py"
```

### Windows

```python
from_fs_path("C:\\Users\\user\\file.py")
# "file:///c%3A/Users/user/file.py"

from_fs_path("\\\\server\\share\\file.py")
# "file://server/share/file.py"
```

## URL Encoding

URIs are automatically URL-encoded:

```python
from_fs_path("/path/with spaces/file.py")
# "file:///path/with%20spaces/file.py"

from_fs_path("/path/with#hash/file.py")
# "file:///path/with%23hash/file.py"
```

## References

- [RFC 3986 - URI Generic Syntax](https://tools.ietf.org/html/rfc3986)
- [File URI Scheme](https://en.wikipedia.org/wiki/File_URI_scheme)
