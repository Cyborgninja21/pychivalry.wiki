# LSP Semantic Tokens

Guide to implementing semantic tokens for rich syntax highlighting.

## Overview

Semantic tokens provide language-aware syntax highlighting beyond what TextMate grammars can offer:

- **Context-aware coloring**: Same token colored differently based on usage
- **Type-based highlighting**: Variables colored by their type
- **Custom token types**: Define your own token categories

## Implementation

### Define Token Legend

```python
from lsprotocol import types

TOKEN_TYPES = [
    "namespace",    # 0: Event namespace
    "class",        # 1: Event definition
    "function",     # 2: Scripted effects/triggers
    "variable",     # 3: Variables and scopes
    "property",     # 4: Keys in blocks
    "keyword",      # 5: CK3 keywords
    "string",       # 6: String literals
    "number",       # 7: Numeric values
    "operator",     # 8: Operators (=, <, >, etc.)
    "comment",      # 9: Comments
    "type",         # 10: Type references
]

TOKEN_MODIFIERS = [
    "declaration",  # 0: Symbol declaration
    "definition",   # 1: Symbol definition
    "readonly",     # 2: Read-only value
    "deprecated",   # 3: Deprecated symbol
    "documentation", # 4: Documentation
]
```

### Register Feature

```python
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
    uri = params.text_document.uri
    doc = server.workspace.get_text_document(uri)
    
    tokens = compute_tokens(doc.source)
    data = encode_tokens(tokens)
    
    return types.SemanticTokens(data=data)
```

## CK3 Token Classification

### Token Types

```python
def classify_token(node, context):
    """Classify a CK3 script token."""
    
    # Namespace declarations
    if node.key == "namespace":
        return ("namespace", ["declaration"])
    
    # Event definitions (e.g., my_event.001)
    if "." in str(node.key) and is_event_definition(node):
        return ("class", ["definition"])
    
    # Scripted effects
    if is_scripted_effect(node.key):
        return ("function", [])
    
    # Scripted triggers
    if is_scripted_trigger(node.key):
        return ("function", ["readonly"])
    
    # Scope references
    if node.key.startswith("scope:"):
        return ("variable", [])
    
    # Keywords (trigger, immediate, option, etc.)
    if node.key in CK3_KEYWORDS:
        return ("keyword", [])
    
    # Properties
    return ("property", [])
```

### Full Tokenizer

```python
class CK3Tokenizer:
    def __init__(self):
        self.tokens = []
    
    def tokenize(self, source: str) -> list:
        self.tokens = []
        ast = parse_document(source)
        
        for node in ast:
            self.process_node(node, [])
        
        return self.tokens
    
    def process_node(self, node, context):
        # Classify and add token for key
        token_type, modifiers = classify_token(node, context)
        
        self.tokens.append({
            "line": node.key_line,
            "start": node.key_start,
            "length": len(str(node.key)),
            "type": TOKEN_TYPES.index(token_type),
            "modifiers": encode_modifiers(modifiers)
        })
        
        # Process value if present
        if node.value is not None:
            self.process_value(node.value, node.value_line, node.value_start)
        
        # Process children
        new_context = context + [node.key]
        for child in node.children:
            self.process_node(child, new_context)
    
    def process_value(self, value, line, start):
        if isinstance(value, str):
            if value.startswith('"'):
                token_type = "string"
            elif value.isdigit() or value.replace('.', '').isdigit():
                token_type = "number"
            else:
                token_type = "variable"
            
            self.tokens.append({
                "line": line,
                "start": start,
                "length": len(value),
                "type": TOKEN_TYPES.index(token_type),
                "modifiers": 0
            })
```

## Encoding

See [[Semantic-Tokens-Encoding]] for detailed encoding information.

```python
def encode_tokens(tokens):
    """Encode tokens to LSP format."""
    data = []
    prev_line = 0
    prev_start = 0
    
    # Sort by position
    sorted_tokens = sorted(tokens, key=lambda t: (t["line"], t["start"]))
    
    for token in sorted_tokens:
        delta_line = token["line"] - prev_line
        
        if delta_line == 0:
            delta_start = token["start"] - prev_start
        else:
            delta_start = token["start"]
        
        data.extend([
            delta_line,
            delta_start,
            token["length"],
            token["type"],
            token["modifiers"]
        ])
        
        prev_line = token["line"]
        prev_start = token["start"]
    
    return data

def encode_modifiers(modifier_names):
    """Encode modifier names to bit flags."""
    flags = 0
    for name in modifier_names:
        if name in TOKEN_MODIFIERS:
            flags |= (1 << TOKEN_MODIFIERS.index(name))
    return flags
```

## Delta Updates

For better performance, implement delta updates:

```python
@server.feature(types.TEXT_DOCUMENT_SEMANTIC_TOKENS_FULL_DELTA)
def semantic_tokens_delta(params: types.SemanticTokensDeltaParams):
    uri = params.text_document.uri
    previous_result_id = params.previous_result_id
    
    # Get previous tokens
    previous = get_cached_tokens(uri, previous_result_id)
    
    # Compute new tokens
    doc = server.workspace.get_text_document(uri)
    current = compute_tokens(doc.source)
    
    # Calculate delta
    edits = compute_token_edits(previous, current)
    
    if len(edits) < len(current) * 5:  # Delta is smaller
        return types.SemanticTokensDelta(
            result_id=str(uuid.uuid4()),
            edits=edits
        )
    else:  # Full refresh is smaller
        return types.SemanticTokens(
            result_id=str(uuid.uuid4()),
            data=encode_tokens(current)
        )
```

## Range Requests

```python
@server.feature(types.TEXT_DOCUMENT_SEMANTIC_TOKENS_RANGE)
def semantic_tokens_range(params: types.SemanticTokensRangeParams):
    uri = params.text_document.uri
    range_ = params.range
    
    doc = server.workspace.get_text_document(uri)
    
    # Only tokenize visible range
    tokens = compute_tokens_in_range(doc.source, range_)
    data = encode_tokens(tokens)
    
    return types.SemanticTokens(data=data)
```

## References

- [LSP Semantic Tokens](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocument_semanticTokens)
- [[Semantic-Tokens-Encoding]]
