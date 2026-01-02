# LSP Diagnostics (Push Model)

> Based on pygls publish diagnostics example

## Overview

This implements the **publish model** of diagnostics in pychivalry.

The original and most widely supported model of diagnostics in LSP, the publish model allows the server to update the client whenever it is ready. Unlike the pull-model, there is no way for the client to help the server prioritize which documents it should be computing the diagnostics for.

**pychivalry implements 70+ diagnostic codes** across multiple validation categories. See [LSP Diagnostic Codes](LSP-Diagnostic-Codes.md) for complete reference.

## Key Diagnostic Categories

| Category | Code Range | Description |
|----------|-----------|-------------|
| **Syntax Checks** | CK3001-CK3002 | Bracket matching, structure |
| **Semantic Checks** | CK3101-CK3103 | Unknown effects/triggers, context violations |
| **Scope Checks** | CK3201-CK3203 | Invalid scope chains, undefined saved scopes |
| **Style Checks** | CK33xx | Formatting, whitespace, conventions |
| **Event Validation** | CK3420-CK3769 | Event structure, options, portraits (13 checks) |
| **Scope Timing** | CK3550-CK3555 | "Golden Rule" validation (5 checks) |
| **Story Cycles** | STORY-001 to STORY-045 | Story cycle validation (24 checks) |

## Complete Code Example

```python
import logging
import re

from lsprotocol import types

from pygls.cli import start_server
from pygls.lsp.server import LanguageServer
from pygls.workspace import TextDocument

ADDITION = re.compile(r"^\s*(\d+)\s*\+\s*(\d+)\s*=\s*(\d+)?$")


class PublishDiagnosticServer(LanguageServer):
    """Language server demonstrating "push-model" diagnostics."""

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.diagnostics = {}

    def parse(self, document: TextDocument):
        diagnostics = []

        for idx, line in enumerate(document.lines):
            match = ADDITION.match(line)
            if match is not None:
                left = int(match.group(1))
                right = int(match.group(2))

                expected_answer = left + right
                actual_answer = match.group(3)

                if actual_answer is not None and expected_answer == int(actual_answer):
                    continue

                if actual_answer is None:
                    message = "Missing answer"
                    severity = types.DiagnosticSeverity.Warning
                else:
                    message = f"Incorrect answer: {actual_answer}"
                    severity = types.DiagnosticSeverity.Error

                diagnostics.append(
                    types.Diagnostic(
                        message=message,
                        severity=severity,
                        range=types.Range(
                            start=types.Position(line=idx, character=0),
                            end=types.Position(line=idx, character=len(line) - 1),
                        ),
                    )
                )

        self.diagnostics[document.uri] = (document.version, diagnostics)


server = PublishDiagnosticServer("diagnostic-server", "v1")


@server.feature(types.TEXT_DOCUMENT_DID_OPEN)
def did_open(ls: PublishDiagnosticServer, params: types.DidOpenTextDocumentParams):
    """Parse each document when it is opened"""
    doc = ls.workspace.get_text_document(params.text_document.uri)
    ls.parse(doc)

    for uri, (version, diagnostics) in ls.diagnostics.items():
        ls.text_document_publish_diagnostics(
            types.PublishDiagnosticsParams(
                uri=uri,
                version=version,
                diagnostics=diagnostics,
            )
        )


@server.feature(types.TEXT_DOCUMENT_DID_CHANGE)
def did_change(ls: PublishDiagnosticServer, params: types.DidOpenTextDocumentParams):
    """Parse each document when it is changed"""
    doc = ls.workspace.get_text_document(params.text_document.uri)
    ls.parse(doc)

    for uri, (version, diagnostics) in ls.diagnostics.items():
        ls.text_document_publish_diagnostics(
            types.PublishDiagnosticsParams(
                uri=uri,
                version=version,
                diagnostics=diagnostics,
            )
        )


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO, format="%(message)s")
    start_server(server)
```

## Key Concepts

### 1. Creating a Diagnostic

Create `Diagnostic` objects with message, severity, and range:

```python
types.Diagnostic(
    message="Missing answer",
    severity=types.DiagnosticSeverity.Warning,
    range=types.Range(
        start=types.Position(line=idx, character=0),
        end=types.Position(line=idx, character=len(line) - 1),
    ),
)
```

### 2. Diagnostic Severities

```python
types.DiagnosticSeverity.Error       # Red squiggly, shows in Problems panel
types.DiagnosticSeverity.Warning     # Yellow squiggly
types.DiagnosticSeverity.Information # Blue squiggly
types.DiagnosticSeverity.Hint        # Subtle hint (often dots under code)
```

### 3. Publishing Diagnostics

Push diagnostics to the client:

```python
ls.text_document_publish_diagnostics(
    types.PublishDiagnosticsParams(
        uri=uri,
        version=version,
        diagnostics=diagnostics,
    )
)
```

### 4. Clearing Diagnostics

To clear diagnostics for a document, publish an empty list:

```python
ls.text_document_publish_diagnostics(
    types.PublishDiagnosticsParams(
        uri=document_uri,
        diagnostics=[],  # Empty list clears diagnostics
    )
)
```

## Diagnostic Properties

| Property | Type | Description |
|----------|------|-------------|
| `range` | `Range` | Location of the diagnostic |
| `message` | `str` | The diagnostic message |
| `severity` | `DiagnosticSeverity` | Error, Warning, Information, Hint |
| `code` | `str` or `int` (optional) | Diagnostic code (e.g., "E001") |
| `source` | `str` (optional) | Source of diagnostic (e.g., "pylint") |
| `tags` | `List[DiagnosticTag]` (optional) | Unnecessary, Deprecated |

## Enhanced Diagnostic Example

```python
types.Diagnostic(
    message="Variable 'x' is unused",
    severity=types.DiagnosticSeverity.Warning,
    range=types.Range(
        start=types.Position(line=10, character=4),
        end=types.Position(line=10, character=5),
    ),
    code="W0612",
    source="pylint",
    tags=[types.DiagnosticTag.Unnecessary],
)
```

## Common Use Cases

pychivalry validates CK3 scripts across multiple categories:

1. **Syntax errors** - Parse errors, bracket matching (CK3001-CK3002)
2. **Semantic errors** - Unknown effects/triggers, context violations (CK3101-CK3103)
3. **Scope errors** - Invalid scope chains, undefined saved scopes (CK3201-CK3203)
4. **Style warnings** - Formatting issues, naming conventions (CK33xx)
5. **Event validation** - Structure, options, portraits, themes (CK3420-CK3769)
6. **Scope timing** - "Golden Rule" violations (CK3550-CK3555)
7. **Story cycles** - Timing, lifecycle, effect groups (STORY-001 to STORY-045)

### Phase 1 Event Validation Examples

Recent additions include 13 essential event validation checks:

```ck3
# CK3420: Invalid portrait position
my_event.1 = {
    center_portrait = root  # ERROR: Not a valid position
}

# CK3450: Option missing name
my_event.2 = {
    option = {
        add_gold = 100  # ERROR: Missing 'name' field
    }
}

# CK3762: Hidden event with options
my_event.3 = {
    hidden = yes
    option = {  # WARNING: Options ignored in hidden events
        name = my_event.3.a
    }
}

# CK3766: Multiple after blocks
my_event.4 = {
    after = { add_gold = 100 }
    after = { add_prestige = 100 }  # ERROR: Only first 'after' executes
}
```

## References

- [LSP Diagnostic Codes](LSP-Diagnostic-Codes.md) - Complete diagnostic code reference
- [LSP Specification - Publish Diagnostics](https://microsoft.github.io/language-server-protocol/specification.html#textDocument_publishDiagnostics)
- [LSP Specification - Diagnostic](https://microsoft.github.io/language-server-protocol/specification.html#diagnostic)
- [Story Cycles](Story-Cycles.md) - Story cycle validation
- [CK3 Language Features](CK3-Language-Features.md) - Language overview
