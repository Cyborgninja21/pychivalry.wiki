# LSP Navigation (Go to Definition & References)

> Based on pygls goto and references example

## Overview

This implements the various "Goto X" requests from the LSP specification:

- [textDocument/definition](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_definition)
- [textDocument/declaration](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_declaration)
- [textDocument/implementation](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_implementation)
- [textDocument/typeDefinition](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_typeDefinition)
- [textDocument/references](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_references)

## Key Insight

All of these methods are essentially the same - they accept a document URI and return zero or more locations. The only difference is the semantic meaning (definition vs declaration vs implementation).

## Complete Code Example

```python
import logging
import re

from lsprotocol import types

from pygls.cli import start_server
from pygls.lsp.server import LanguageServer
from pygls.workspace import TextDocument

ARGUMENT = re.compile(r"(?P<name>\w+): (?P<type>\w+)")
FUNCTION = re.compile(r"^fn ([a-z]\w+)\(")
TYPE = re.compile(r"^type ([A-Z]\w+)\(")


class GotoLanguageServer(LanguageServer):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.index = {}

    def parse(self, doc: TextDocument):
        typedefs = {}
        funcs = {}

        for linum, line in enumerate(doc.lines):
            if (match := TYPE.match(line)) is not None:
                name = match.group(1)
                start_char = match.start() + line.find(name)

                typedefs[name] = types.Range(
                    start=types.Position(line=linum, character=start_char),
                    end=types.Position(line=linum, character=start_char + len(name)),
                )

            elif (match := FUNCTION.match(line)) is not None:
                name = match.group(1)
                start_char = match.start() + line.find(name)

                funcs[name] = types.Range(
                    start=types.Position(line=linum, character=start_char),
                    end=types.Position(line=linum, character=start_char + len(name)),
                )

        self.index[doc.uri] = {
            "types": typedefs,
            "functions": funcs,
        }


server = GotoLanguageServer("goto-server", "v1")


@server.feature(types.TEXT_DOCUMENT_DEFINITION)
def goto_definition(ls: GotoLanguageServer, params: types.DefinitionParams):
    """Jump to an object's definition."""
    doc = ls.workspace.get_text_document(params.text_document.uri)
    index = ls.index.get(doc.uri)
    if index is None:
        return

    word = doc.word_at_position(params.position)

    # Is word a type?
    if (range_ := index["types"].get(word, None)) is not None:
        return types.Location(uri=doc.uri, range=range_)


@server.feature(types.TEXT_DOCUMENT_REFERENCES)
def find_references(ls: GotoLanguageServer, params: types.ReferenceParams):
    """Find references of an object."""
    doc = ls.workspace.get_text_document(params.text_document.uri)
    index = ls.index.get(doc.uri)
    if index is None:
        return

    word = doc.word_at_position(params.position)
    is_object = any([word in index[name] for name in index])
    if not is_object:
        return

    references = []
    for linum, line in enumerate(doc.lines):
        for match in re.finditer(f"\\b{word}\\b", line):
            references.append(
                types.Location(
                    uri=doc.uri,
                    range=types.Range(
                        start=types.Position(line=linum, character=match.start()),
                        end=types.Position(line=linum, character=match.end()),
                    ),
                )
            )

    return references


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO, format="%(message)s")
    start_server(server)
```

## Key Concepts

### 1. Building an Index

Parse documents to build an index of symbols:

```python
def parse(self, doc: TextDocument):
    self.index[doc.uri] = {
        "types": typedefs,
        "functions": funcs,
    }
```

### 2. Getting Word at Position

Use `doc.word_at_position()` to get the word under the cursor:

```python
word = doc.word_at_position(params.position)
```

### 3. Returning a Location

All goto methods return `types.Location` with a URI and range:

```python
return types.Location(uri=doc.uri, range=range_)
```

### 4. Finding Multiple References

Find references returns a list of locations:

```python
references = []
for linum, line in enumerate(doc.lines):
    for match in re.finditer(f"\\b{word}\\b", line):
        references.append(types.Location(...))
return references
```

## Feature Types Summary

| Feature | Request Type | Params Type | Purpose |
|---------|--------------|-------------|---------|
| `TEXT_DOCUMENT_DEFINITION` | Go to Definition | `DefinitionParams` | Jump to where a symbol is defined |
| `TEXT_DOCUMENT_DECLARATION` | Go to Declaration | `DeclarationParams` | Jump to where a symbol is declared |
| `TEXT_DOCUMENT_TYPE_DEFINITION` | Go to Type Definition | `TypeDefinitionParams` | Jump to the type of a symbol |
| `TEXT_DOCUMENT_IMPLEMENTATION` | Go to Implementation | `ImplementationParams` | Jump to implementation |
| `TEXT_DOCUMENT_REFERENCES` | Find References | `ReferenceParams` | Find all references to a symbol |

## Location Type

```python
types.Location(
    uri="file:///path/to/file.txt",
    range=types.Range(
        start=types.Position(line=10, character=5),
        end=types.Position(line=10, character=15),
    ),
)
```

## References

- [LSP Specification - textDocument/definition](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_definition)
- [LSP Specification - textDocument/references](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_references)
