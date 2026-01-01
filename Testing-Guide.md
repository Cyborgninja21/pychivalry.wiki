# Testing Guide

Complete guide to testing the pychivalry Language Server.

## Current Test Status

| Category | Tests | Status | Notes |
|----------|-------|--------|-------|
| **Unit Tests** | 1126 | ✅ Working | Core test suite, fully functional |
| **Integration Tests** | 7 | ✅ Fixed | 3 passing, 4 skipped |
| **Performance Tests** | 12 | ✅ Fixed | All passing |
| **Regression Tests** | 18 | ✅ Fixed | 13 passing, 5 skipped |

**Total: 1142 passed, 9 skipped** ✅

---

## Running Tests

### Prerequisites

Install test dependencies:

```bash
pip install -e ".[dev]"
```

This installs:

- `pytest` - Test runner
- `pytest-asyncio` - Async test support
- `pytest-benchmark` - Performance benchmarking
- `pytest-timeout` - Timeout protection
- `hypothesis` - Property-based testing
- `memory-profiler` - Memory profiling

### Basic Commands

**Run all tests:**

```bash
pytest tests/
```

**Run with verbose output:**

```bash
pytest tests/ -v
```

**Run with coverage report:**

```bash
pytest tests/ --cov=pychivalry --cov-report=html
```

### Run Specific Test Types

**Unit tests only (fast):**

```bash
pytest tests/ --ignore=tests/integration --ignore=tests/performance --ignore=tests/fuzzing
```

**Integration tests:**

```bash
pytest tests/integration/
```

**Performance tests:**

```bash
pytest tests/performance/
```

**Regression tests:**

```bash
pytest tests/regression/
```

### Run Specific Tests

```bash
# By test name
pytest tests/test_parser.py::test_parse_event

# By test class
pytest tests/test_parser.py::TestParserBasics

# By keyword match
pytest tests/ -k "parse"
```

### Advanced Options

**Parallel execution (faster):**

```bash
pytest tests/ -n auto
```

(Requires: `pip install pytest-xdist`)

**Stop on first failure:**

```bash
pytest tests/ -x
```

**Show print statements:**

```bash
pytest tests/ -s
```

**Run only failed tests from last run:**

```bash
pytest tests/ --lf
```

---

## Test Types

### 1. Unit Tests (1126 tests) ✅

**What they test:** Individual functions and classes in isolation

**Location:** `tests/test_*.py`

**Example:**

```python
def test_parse_event():
    content = 'character_event = { id = test.001 }'
    ast = parse_document(content)  # Returns List[CK3Node]
    assert ast is not None
    assert len(ast) > 0
```

**Speed:** ⚡ Very fast (< 10 seconds for all tests)

### 2. Integration Tests (7 tests) ✅

**What they test:** Multiple components working together

**Location:** `tests/integration/`

**Example workflows:**

- Open file → Get diagnostics → Apply code action → Verify fix
- Type code → Request completions → Accept → Verify result
- Navigate definition → Modify → Find references → Verify updates

**Speed:** ⚡ Fast (< 5 seconds)

### 3. Performance Tests (12 tests) ✅

**What they test:** Response times, memory usage, scalability

**Location:** `tests/performance/`

**Thresholds:**

- Parser: < 100ms for 1000 line files
- Diagnostics: < 100ms per file
- Completions: < 50ms
- Navigation: < 50ms across 50+ files

**Prerequisite:** `pip install pytest-benchmark`

**Speed:** 🐢 Slow (10-30 seconds)

### 4. Regression Tests (18 tests) ✅

**What they test:** Ensure previously fixed bugs don't come back

**Location:** `tests/regression/`

**Example:**

```python
def test_empty_file_no_crash():
    """Regression: Parser should handle empty files without crashing."""
    result = parse_document("")
    assert result is not None
```

**Speed:** ⚡ Fast (< 2 seconds)

---

## Test Organization

```
tests/
├── test_*.py                    # Unit tests (1126 tests)
│   ├── test_parser.py           # Parser tests
│   ├── test_scopes.py           # Scope system tests
│   ├── test_lists.py            # List validation tests
│   ├── test_script_values.py    # Script values tests
│   ├── test_variables.py        # Variables tests
│   ├── test_diagnostics.py      # Diagnostics tests
│   ├── test_completions.py      # Completions tests
│   ├── test_hover.py            # Hover tests
│   ├── test_navigation.py       # Navigation tests
│   ├── test_symbols.py          # Symbols tests
│   └── ... (and more)
│
├── integration/                 # Integration tests (7 tests)
│   └── test_lsp_workflows.py    # End-to-end LSP workflows
│
├── performance/                 # Performance tests (12 tests)
│   └── test_benchmarks.py       # Speed and memory benchmarks
│
├── regression/                  # Regression tests (18 tests)
│   └── test_bug_fixes.py        # Previously fixed bugs
│
├── conftest.py                  # Shared pytest fixtures
└── fixtures/                    # Test data files
```

---

## Writing Tests

### Unit Test Template

```python
def test_my_feature():
    """Test description."""
    # Arrange: Set up test data
    content = "..."
    
    # Act: Execute the code being tested
    result = my_function(content)
    
    # Assert: Verify the results
    assert result is not None
    assert result.property == expected_value
```

### Integration Test Template

```python
class TestMyWorkflow:
    """Test end-to-end workflow."""
    
    def test_complete_workflow(self):
        """Test: Step 1 → Step 2 → Step 3 → Verify."""
        # 1. Setup
        doc = parse_document(content)
        index = DocumentIndex()
        index.update_from_ast("test.txt", doc)
        
        # 2. Execute workflow
        result1 = step1(doc)
        result2 = step2(result1)
        result3 = step3(result2, index)
        
        # 3. Verify final state
        assert result3 == expected
```

### Regression Test Template

```python
def test_bug_xyz_fixed():
    """Regression: Bug #XYZ should not happen again.
    
    Bug: Description of the bug
    Fixed: Description of the fix
    """
    # Reproduce the condition that caused the bug
    content = "..."
    
    # Execute
    result = my_function(content)
    
    # Verify bug doesn't occur
    assert result != buggy_behavior
    assert result == correct_behavior
```

---

## Best Practices

### 1. Test Naming

**Good:**

- `test_parse_event_with_options`
- `test_diagnostics_detects_typo`
- `test_completions_after_dot`

**Bad:**

- `test1`
- `test_stuff`
- `test_it_works`

### 2. Test Independence

- Tests should not depend on each other
- Each test should set up its own data
- Use fixtures for shared setup

### 3. Assertions

**Good:**

```python
assert len(results) == 3
assert result.name == "expected_name"
assert "error" in message.lower()
```

**Bad:**

```python
assert len(results)  # What's the expected length?
assert result  # What makes a result "truthy"?
```

---

## Troubleshooting

### Common Issues

**Problem:** `ModuleNotFoundError: No module named 'pychivalry'`

**Solution:** Install in editable mode:

```bash
pip install -e .
```

---

**Problem:** Tests are slow

**Solutions:**

```bash
# Skip slow tests
pytest tests/ -m "not slow"

# Run in parallel
pip install pytest-xdist
pytest tests/ -n auto

# Run only failed tests
pytest tests/ --lf
```

---

**Problem:** Import errors in tests

**Solution:** Check your `PYTHONPATH` or use:

```bash
python -m pytest tests/
```

---

## Coverage Analysis

Generate coverage report:

```bash
# Terminal report
pytest tests/ --cov=pychivalry

# HTML report
pytest tests/ --cov=pychivalry --cov-report=html

# Open report (Windows)
start htmlcov/index.html
```

---

## Quick Reference

| Task | Command |
|------|---------|
| Run all unit tests | `pytest tests/ --ignore=tests/integration --ignore=tests/performance` |
| Run specific test | `pytest tests/test_parser.py::test_parse_event` |
| Run with coverage | `pytest tests/ --cov=pychivalry --cov-report=html` |
| Stop on first failure | `pytest tests/ -x` |
| Show print output | `pytest tests/ -s` |
| Parallel execution | `pytest tests/ -n auto` |

---

*Last updated: 2025-12-31*
