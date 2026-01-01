# LSP Document Formatting

Guide to implementing code formatting for CK3 mod files.

## Overview

Document formatting allows users to auto-format their code:

- **Format Document**: Format entire file (Shift+Alt+F)
- **Format Selection**: Format selected text
- **Format on Type**: Format as you type

## Implementation

### Full Document Formatting

```python
from lsprotocol import types

@server.feature(types.TEXT_DOCUMENT_FORMATTING)
def formatting(params: types.DocumentFormattingParams):
    uri = params.text_document.uri
    options = params.options
    
    doc = server.workspace.get_text_document(uri)
    
    # Format the document
    formatted = format_ck3_document(doc.source, options)
    
    # Return edit covering entire document
    return [types.TextEdit(
        range=types.Range(
            start=types.Position(line=0, character=0),
            end=types.Position(line=len(doc.lines), character=0)
        ),
        new_text=formatted
    )]
```

### Range Formatting

```python
@server.feature(types.TEXT_DOCUMENT_RANGE_FORMATTING)
def range_formatting(params: types.DocumentRangeFormattingParams):
    uri = params.text_document.uri
    range_ = params.range
    options = params.options
    
    doc = server.workspace.get_text_document(uri)
    
    # Extract text in range
    text = extract_range(doc, range_)
    
    # Format the selection
    formatted = format_ck3_block(text, options)
    
    return [types.TextEdit(range=range_, new_text=formatted)]
```

### On-Type Formatting

```python
@server.feature(
    types.TEXT_DOCUMENT_ON_TYPE_FORMATTING,
    types.DocumentOnTypeFormattingOptions(
        first_trigger_character="}",
        more_trigger_character=["\n"]
    )
)
def on_type_formatting(params: types.DocumentOnTypeFormattingParams):
    if params.ch == "}":
        # Auto-indent closing brace
        return format_closing_brace(params)
    elif params.ch == "\n":
        # Auto-indent new line
        return format_newline(params)
    return []
```

## CK3 Formatting Rules

### Indentation

```python
def format_ck3_document(source: str, options: types.FormattingOptions):
    """Format CK3 script file."""
    lines = source.split('\n')
    result = []
    indent_level = 0
    
    # Use tabs or spaces based on options
    indent_char = '\t' if options.insert_spaces is False else ' ' * options.tab_size
    
    for line in lines:
        stripped = line.strip()
        
        # Decrease indent for closing braces
        if stripped.startswith('}'):
            indent_level = max(0, indent_level - 1)
        
        # Add line with proper indentation
        if stripped:
            result.append(indent_char * indent_level + stripped)
        else:
            result.append('')
        
        # Increase indent after opening braces
        if stripped.endswith('{'):
            indent_level += 1
    
    return '\n'.join(result)
```

### Spacing Rules

```python
def format_spacing(line: str) -> str:
    """Apply spacing rules to a line."""
    # Space after operators
    line = re.sub(r'([=<>!]+)(?=\S)', r'\1 ', line)
    
    # Space before operators  
    line = re.sub(r'(?<=\S)([=<>!]+)', r' \1', line)
    
    # Space after opening brace
    line = re.sub(r'\{(?=\S)', '{ ', line)
    
    # Space before closing brace
    line = re.sub(r'(?<=\S)\}', ' }', line)
    
    return line
```

### Block Alignment

```python
def align_block(lines: list) -> list:
    """Align = signs in a block."""
    # Find max key length
    max_key_len = 0
    for line in lines:
        if '=' in line:
            key = line.split('=')[0].strip()
            max_key_len = max(max_key_len, len(key))
    
    # Align
    result = []
    for line in lines:
        if '=' in line:
            parts = line.split('=', 1)
            key = parts[0].strip()
            value = parts[1].strip()
            aligned = f"{key.ljust(max_key_len)} = {value}"
            result.append(aligned)
        else:
            result.append(line)
    
    return result
```

## Full Formatter Example

```python
class CK3Formatter:
    def __init__(self, options: types.FormattingOptions):
        self.tab_size = options.tab_size
        self.use_spaces = options.insert_spaces
        self.indent = ' ' * self.tab_size if self.use_spaces else '\t'
    
    def format(self, source: str) -> str:
        lines = source.split('\n')
        result = []
        indent_level = 0
        
        for line in lines:
            stripped = line.strip()
            
            # Handle empty lines
            if not stripped:
                result.append('')
                continue
            
            # Handle comments
            if stripped.startswith('#'):
                result.append(self.indent * indent_level + stripped)
                continue
            
            # Adjust indent for closing brace
            if stripped.startswith('}'):
                indent_level = max(0, indent_level - 1)
            
            # Format and indent
            formatted = self.format_line(stripped)
            result.append(self.indent * indent_level + formatted)
            
            # Adjust indent after opening brace
            if stripped.endswith('{') and not stripped.startswith('#'):
                indent_level += 1
        
        return '\n'.join(result)
    
    def format_line(self, line: str) -> str:
        # Normalize spacing around =
        line = re.sub(r'\s*=\s*', ' = ', line)
        
        # Normalize spacing around braces
        line = re.sub(r'\s*\{\s*', ' { ', line)
        line = re.sub(r'\s*\}\s*', ' } ', line)
        
        # Clean up extra spaces
        line = re.sub(r' +', ' ', line)
        line = line.strip()
        
        # Fix trailing brace
        if line.endswith(' {'):
            line = line[:-2] + ' {'
        
        return line
```

## Registration Options

```python
@server.feature(
    types.TEXT_DOCUMENT_FORMATTING,
    types.DocumentFormattingOptions()
)
def formatting(params):
    # ...
```

## References

- [LSP Formatting](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_formatting)
- [LSP Range Formatting](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_rangeFormatting)
