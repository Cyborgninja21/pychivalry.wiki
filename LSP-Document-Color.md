# LSP Document Color

Guide to implementing document color - color pickers and previews in code.

## Overview

Document color provides:

- **Color decorators**: Small color swatches next to color values
- **Color picker**: Interactive color picker when clicking the swatch
- **Color presentations**: Different ways to represent the same color

## Implementation

### Find Document Colors

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_DOCUMENT_COLOR)
def document_color(params: types.DocumentColorParams):
    uri = params.text_document.uri
    doc = server.workspace.get_text_document(uri)
    
    colors = []
    
    # Find color values in document
    for match in find_color_values(doc.source):
        color = parse_color(match.value)
        if color:
            colors.append(types.ColorInformation(
                range=types.Range(
                    start=types.Position(line=match.line, character=match.start),
                    end=types.Position(line=match.line, character=match.end)
                ),
                color=types.Color(
                    red=color.r,
                    green=color.g,
                    blue=color.b,
                    alpha=color.a
                )
            ))
    
    return colors
```

### Color Presentations

```python
@server.feature(types.TEXT_DOCUMENT_COLOR_PRESENTATION)
def color_presentation(params: types.ColorPresentationParams):
    color = params.color
    
    # Convert to different formats
    presentations = []
    
    # RGB format (CK3 style)
    presentations.append(types.ColorPresentation(
        label=f"{{ {int(color.red * 255)} {int(color.green * 255)} {int(color.blue * 255)} }}",
        text_edit=types.TextEdit(
            range=params.range,
            new_text=f"{{ {int(color.red * 255)} {int(color.green * 255)} {int(color.blue * 255)} }}"
        )
    ))
    
    # Normalized format (0-1 range)
    presentations.append(types.ColorPresentation(
        label=f"{{ {color.red:.2f} {color.green:.2f} {color.blue:.2f} }}",
        text_edit=types.TextEdit(
            range=params.range,
            new_text=f"{{ {color.red:.2f} {color.green:.2f} {color.blue:.2f} }}"
        )
    ))
    
    # HSV format
    h, s, v = rgb_to_hsv(color.red, color.green, color.blue)
    presentations.append(types.ColorPresentation(
        label=f"hsv {{ {h:.0f} {s:.2f} {v:.2f} }}",
        text_edit=types.TextEdit(
            range=params.range,
            new_text=f"hsv {{ {h:.0f} {s:.2f} {v:.2f} }}"
        )
    ))
    
    return presentations
```

## CK3 Color Formats

CK3 uses several color formats:

### RGB (0-255)

```pdx
color = { 128 64 192 }
```

### Normalized RGB (0-1)

```pdx
color = { 0.5 0.25 0.75 }
```

### HSV

```pdx
color = hsv { 270 0.67 0.75 }
```

### Named Colors

```pdx
color = red
color = blue
```

## Color Parser

```python
import re

def find_color_values(source: str):
    """Find all color values in CK3 source."""
    patterns = [
        # RGB braces: { R G B }
        (r'color\s*=\s*\{\s*(\d+)\s+(\d+)\s+(\d+)\s*\}', 'rgb255'),
        (r'color\s*=\s*\{\s*([\d.]+)\s+([\d.]+)\s+([\d.]+)\s*\}', 'rgb_norm'),
        # HSV: hsv { H S V }
        (r'color\s*=\s*hsv\s*\{\s*([\d.]+)\s+([\d.]+)\s+([\d.]+)\s*\}', 'hsv'),
        # Named colors
        (r'color\s*=\s*(red|green|blue|yellow|cyan|magenta|white|black)', 'named'),
    ]
    
    matches = []
    for pattern, color_type in patterns:
        for match in re.finditer(pattern, source):
            matches.append(ColorMatch(
                value=match.group(0),
                type=color_type,
                groups=match.groups(),
                line=source[:match.start()].count('\n'),
                start=match.start() - source.rfind('\n', 0, match.start()) - 1,
                end=match.end() - source.rfind('\n', 0, match.start()) - 1
            ))
    
    return matches

def parse_color(match):
    """Parse color match to RGBA values."""
    if match.type == 'rgb255':
        r, g, b = [int(x) / 255 for x in match.groups]
        return Color(r, g, b, 1.0)
    
    elif match.type == 'rgb_norm':
        r, g, b = [float(x) for x in match.groups]
        return Color(r, g, b, 1.0)
    
    elif match.type == 'hsv':
        h, s, v = [float(x) for x in match.groups]
        r, g, b = hsv_to_rgb(h, s, v)
        return Color(r, g, b, 1.0)
    
    elif match.type == 'named':
        return NAMED_COLORS.get(match.groups[0])
    
    return None

NAMED_COLORS = {
    'red': Color(1, 0, 0, 1),
    'green': Color(0, 1, 0, 1),
    'blue': Color(0, 0, 1, 1),
    'yellow': Color(1, 1, 0, 1),
    'cyan': Color(0, 1, 1, 1),
    'magenta': Color(1, 0, 1, 1),
    'white': Color(1, 1, 1, 1),
    'black': Color(0, 0, 0, 1),
}
```

## Color Conversion Utilities

```python
def rgb_to_hsv(r, g, b):
    """Convert RGB (0-1) to HSV."""
    max_c = max(r, g, b)
    min_c = min(r, g, b)
    diff = max_c - min_c
    
    if diff == 0:
        h = 0
    elif max_c == r:
        h = (60 * ((g - b) / diff) + 360) % 360
    elif max_c == g:
        h = (60 * ((b - r) / diff) + 120) % 360
    else:
        h = (60 * ((r - g) / diff) + 240) % 360
    
    s = 0 if max_c == 0 else diff / max_c
    v = max_c
    
    return h, s, v

def hsv_to_rgb(h, s, v):
    """Convert HSV to RGB (0-1)."""
    c = v * s
    x = c * (1 - abs((h / 60) % 2 - 1))
    m = v - c
    
    if h < 60:
        r, g, b = c, x, 0
    elif h < 120:
        r, g, b = x, c, 0
    elif h < 180:
        r, g, b = 0, c, x
    elif h < 240:
        r, g, b = 0, x, c
    elif h < 300:
        r, g, b = x, 0, c
    else:
        r, g, b = c, 0, x
    
    return r + m, g + m, b + m
```

## References

- [LSP Document Color](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_documentColor)
- [LSP Color Presentation](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_colorPresentation)
