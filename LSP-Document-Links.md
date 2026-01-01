# LSP Document Links

Guide to implementing document links - clickable links in source code.

## Overview

Document links make paths and references clickable:

- **File paths**: Click to open referenced files
- **URLs**: Click to open in browser
- **Custom references**: Event IDs, localization keys, etc.

## Implementation

### Find Document Links

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_DOCUMENT_LINK)
def document_links(params: types.DocumentLinkParams):
    uri = params.text_document.uri
    doc = server.workspace.get_text_document(uri)
    
    links = []
    
    # Find all linkable references
    for link_match in find_links(doc.source):
        link = types.DocumentLink(
            range=types.Range(
                start=types.Position(line=link_match.line, character=link_match.start),
                end=types.Position(line=link_match.line, character=link_match.end)
            ),
            target=link_match.target_uri,
            tooltip=link_match.tooltip
        )
        links.append(link)
    
    return links
```

### Resolve Links (Lazy Loading)

```python
@server.feature(types.DOCUMENT_LINK_RESOLVE)
def document_link_resolve(link: types.DocumentLink):
    if link.data:
        # Resolve target URI
        target = resolve_link_target(link.data)
        link.target = target
        link.tooltip = f"Open {target}"
    
    return link
```

## CK3 Link Types

### Event References

```python
def find_event_links(source: str, base_uri: str):
    """Find trigger_event references."""
    links = []
    
    # Pattern: trigger_event = { id = event_namespace.event_id }
    pattern = r'trigger_event\s*=\s*\{\s*id\s*=\s*([\w.]+)'
    
    for match in re.finditer(pattern, source):
        event_id = match.group(1)
        
        # Find the event definition file
        target_uri = find_event_file(event_id)
        
        if target_uri:
            links.append(LinkMatch(
                line=source[:match.start(1)].count('\n'),
                start=len(source[:match.start(1)].rsplit('\n', 1)[-1]),
                end=len(source[:match.end(1)].rsplit('\n', 1)[-1]),
                target_uri=target_uri,
                tooltip=f"Go to event {event_id}"
            ))
    
    return links
```

### Scripted Effect/Trigger References

```python
def find_scripted_block_links(source: str, base_uri: str):
    """Find references to scripted effects and triggers."""
    links = []
    
    # Pattern: my_scripted_effect = yes
    for name in known_scripted_effects:
        pattern = rf'\b{name}\s*=\s*yes'
        for match in re.finditer(pattern, source):
            target_uri = get_scripted_effect_uri(name)
            
            if target_uri:
                links.append(LinkMatch(
                    line=source[:match.start()].count('\n'),
                    start=len(source[:match.start()].rsplit('\n', 1)[-1]),
                    end=len(source[:match.start()].rsplit('\n', 1)[-1]) + len(name),
                    target_uri=target_uri,
                    tooltip=f"Go to scripted effect: {name}"
                ))
    
    return links
```

### File Path References

```python
def find_file_path_links(source: str, base_uri: str):
    """Find file path references."""
    links = []
    
    # Pattern: "gfx/interface/icons/..."
    pattern = r'"((?:gfx|common|events|localization)/[^"]+)"'
    
    for match in re.finditer(pattern, source):
        relative_path = match.group(1)
        
        # Convert to absolute URI
        base_path = to_fs_path(base_uri)
        mod_root = find_mod_root(base_path)
        target_path = os.path.join(mod_root, relative_path)
        
        if os.path.exists(target_path):
            links.append(LinkMatch(
                line=source[:match.start(1)].count('\n'),
                start=len(source[:match.start(1)].rsplit('\n', 1)[-1]),
                end=len(source[:match.end(1)].rsplit('\n', 1)[-1]),
                target_uri=from_fs_path(target_path),
                tooltip=f"Open {relative_path}"
            ))
    
    return links
```

### Localization Key References

```python
def find_localization_links(source: str, base_uri: str):
    """Find localization key references."""
    links = []
    
    # Pattern: title = namespace.event.title
    loc_patterns = [
        r'title\s*=\s*([\w.]+)',
        r'desc\s*=\s*([\w.]+)',
        r'name\s*=\s*([\w.]+)',
    ]
    
    for pattern in loc_patterns:
        for match in re.finditer(pattern, source):
            loc_key = match.group(1)
            
            # Find localization file
            loc_file = find_localization_file(loc_key)
            
            if loc_file:
                links.append(LinkMatch(
                    line=source[:match.start(1)].count('\n'),
                    start=len(source[:match.start(1)].rsplit('\n', 1)[-1]),
                    end=len(source[:match.end(1)].rsplit('\n', 1)[-1]),
                    target_uri=loc_file.uri + f"#L{loc_file.line}",
                    tooltip=f"Go to localization: {loc_key}"
                ))
    
    return links
```

## Full Implementation

```python
@server.feature(
    types.TEXT_DOCUMENT_DOCUMENT_LINK,
    types.DocumentLinkOptions(resolve_provider=True)
)
def document_links(params: types.DocumentLinkParams):
    uri = params.text_document.uri
    doc = server.workspace.get_text_document(uri)
    source = doc.source
    
    links = []
    
    # Collect all link types
    links.extend(find_event_links(source, uri))
    links.extend(find_scripted_block_links(source, uri))
    links.extend(find_file_path_links(source, uri))
    links.extend(find_localization_links(source, uri))
    
    return links
```

## Opening Links

By default, clicking a document link opens the target file. For special handling:

```python
# Target with line number
link.target = "file:///path/to/file.txt#L42"

# External URL (opens in browser)
link.target = "https://ck3.paradoxwikis.com/Event_modding"

# Custom scheme (handled by client extension)
link.target = "ck3-wiki://events/trigger_event"
```

## References

- [LSP Document Link](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentLink)
