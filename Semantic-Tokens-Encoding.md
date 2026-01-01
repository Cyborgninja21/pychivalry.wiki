# Semantic Tokens Encoding Guide

## Overview

Semantic tokens provide rich syntax highlighting information to editors. This guide explains how tokens are encoded in the LSP protocol.

## Token Structure

Each token is represented by 5 integers:

| Index | Field | Description |
|-------|-------|-------------|
| 0 | deltaLine | Line offset from previous token |
| 1 | deltaStart | Character offset from start of line (or previous token if same line) |
| 2 | length | Token length in characters |
| 3 | tokenType | Index into token types legend |
| 4 | tokenModifiers | Bit flags for modifiers |

## Encoding Example

### Source Code

```
const foo = 1;
let bar = "hello";
```

### Tokens

| Token | Line | Start | Length | Type | Modifiers |
|-------|------|-------|--------|------|-----------|
| `const` | 0 | 0 | 5 | keyword | - |
| `foo` | 0 | 6 | 3 | variable | declaration |
| `1` | 0 | 12 | 1 | number | - |
| `let` | 1 | 0 | 3 | keyword | - |
| `bar` | 1 | 4 | 3 | variable | declaration |
| `"hello"` | 1 | 10 | 7 | string | - |

### Encoded as Deltas

| Token | deltaLine | deltaStart | length | tokenType | tokenModifiers |
|-------|-----------|------------|--------|-----------|----------------|
| `const` | 0 | 0 | 5 | 0 | 0 |
| `foo` | 0 | 6 | 3 | 1 | 1 |
| `1` | 0 | 6 | 1 | 2 | 0 |
| `let` | 1 | 0 | 3 | 0 | 0 |
| `bar` | 0 | 4 | 3 | 1 | 1 |
| `"hello"` | 0 | 6 | 7 | 3 | 0 |

### Final Array

```
[0, 0, 5, 0, 0,   // const
 0, 6, 3, 1, 1,   // foo
 0, 6, 1, 2, 0,   // 1
 1, 0, 3, 0, 0,   // let
 0, 4, 3, 1, 1,   // bar
 0, 6, 7, 3, 0]   // "hello"
```

## Token Types Legend

Define your token types:

```python
TOKEN_TYPES = [
    "keyword",      # 0
    "variable",     # 1
    "number",       # 2
    "string",       # 3
    "function",     # 4
    "class",        # 5
    "comment",      # 6
]
```

## Token Modifiers Legend

Define your modifiers (bit flags):

```python
TOKEN_MODIFIERS = [
    "declaration",  # bit 0 (value 1)
    "definition",   # bit 1 (value 2)
    "readonly",     # bit 2 (value 4)
    "static",       # bit 3 (value 8)
    "deprecated",   # bit 4 (value 16)
]
```

## Modifier Encoding

Modifiers are bit flags:

```python
# No modifiers
modifiers = 0  # 0b00000

# declaration only
modifiers = 1  # 0b00001

# declaration + readonly
modifiers = 5  # 0b00101

# definition + static + deprecated
modifiers = 26  # 0b11010
```

## Python Implementation

### Encoding

```python
def encode_tokens(tokens):
    """Encode tokens to LSP format."""
    data = []
    prev_line = 0
    prev_start = 0
    
    for token in sorted(tokens, key=lambda t: (t.line, t.start)):
        # Calculate deltas
        delta_line = token.line - prev_line
        
        if delta_line == 0:
            delta_start = token.start - prev_start
        else:
            delta_start = token.start
        
        # Add to data array
        data.extend([
            delta_line,
            delta_start,
            token.length,
            token.type_index,
            token.modifiers
        ])
        
        # Update previous position
        prev_line = token.line
        prev_start = token.start
    
    return data
```

### Decoding

```python
def decode_tokens(data):
    """Decode LSP tokens to list of token objects."""
    tokens = []
    line = 0
    start = 0
    
    for i in range(0, len(data), 5):
        delta_line = data[i]
        delta_start = data[i + 1]
        length = data[i + 2]
        type_index = data[i + 3]
        modifiers = data[i + 4]
        
        # Calculate absolute position
        if delta_line == 0:
            start += delta_start
        else:
            line += delta_line
            start = delta_start
        
        tokens.append({
            "line": line,
            "start": start,
            "length": length,
            "type": type_index,
            "modifiers": modifiers
        })
    
    return tokens
```

## LSP Registration

```python
from lsprotocol import types

@server.feature(
    types.TEXT_DOCUMENT_SEMANTIC_TOKENS_FULL,
    types.SemanticTokensOptions(
        legend=types.SemanticTokensLegend(
            token_types=TOKEN_TYPES,
            token_modifiers=TOKEN_MODIFIERS
        ),
        full=True,
        range=True
    )
)
def semantic_tokens_full(params: types.SemanticTokensParams):
    # Get document
    doc = server.workspace.get_text_document(params.text_document.uri)
    
    # Compute tokens
    tokens = compute_tokens(doc.source)
    
    # Encode
    data = encode_tokens(tokens)
    
    return types.SemanticTokens(data=data)
```

## Standard Token Types

LSP defines standard token types:

| Type | Description |
|------|-------------|
| `namespace` | Namespace identifier |
| `type` | Type identifier |
| `class` | Class identifier |
| `enum` | Enum identifier |
| `interface` | Interface identifier |
| `struct` | Struct identifier |
| `typeParameter` | Type parameter |
| `parameter` | Function parameter |
| `variable` | Variable |
| `property` | Property |
| `enumMember` | Enum member |
| `event` | Event |
| `function` | Function |
| `method` | Method |
| `macro` | Macro |
| `keyword` | Keyword |
| `modifier` | Modifier |
| `comment` | Comment |
| `string` | String literal |
| `number` | Number literal |
| `regexp` | Regular expression |
| `operator` | Operator |

## Standard Modifiers

| Modifier | Description |
|----------|-------------|
| `declaration` | Symbol declaration |
| `definition` | Symbol definition |
| `readonly` | Read-only symbol |
| `static` | Static member |
| `deprecated` | Deprecated symbol |
| `abstract` | Abstract member |
| `async` | Async function |
| `modification` | Variable modification |
| `documentation` | Documentation comment |
| `defaultLibrary` | Standard library symbol |

## References

- [LSP Semantic Tokens](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_semanticTokens)
