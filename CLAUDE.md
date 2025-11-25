# CLAUDE.md - AI Assistant Guide for PythonMastery

> This file provides context and conventions for AI assistants working with this repository.

## Project Overview

**PythonMastery** is a Python learning and development repository. This project is currently in its initial setup phase.

**Status**: New repository - establishing foundational structure

## Repository Structure

```
PythonMastery/
├── CLAUDE.md           # AI assistant guidelines (this file)
├── README.md           # Project documentation (to be created)
├── src/                # Source code (to be created)
│   └── __init__.py
├── tests/              # Test files (to be created)
│   └── __init__.py
├── docs/               # Documentation (to be created)
├── requirements.txt    # Production dependencies (to be created)
├── requirements-dev.txt # Development dependencies (to be created)
├── setup.py            # Package configuration (to be created)
└── .gitignore          # Git ignore rules (to be created)
```

## Development Guidelines

### Python Version
- Target Python 3.9+ for compatibility
- Use type hints where appropriate

### Code Style
- Follow PEP 8 style guidelines
- Use meaningful variable and function names
- Maximum line length: 88 characters (Black formatter default)
- Use docstrings for all public modules, classes, and functions

### Import Organization
```python
# Standard library imports
import os
import sys

# Third-party imports
import requests

# Local imports
from src.module import function
```

### Naming Conventions
- **Files/Modules**: `snake_case.py`
- **Classes**: `PascalCase`
- **Functions/Variables**: `snake_case`
- **Constants**: `UPPER_SNAKE_CASE`
- **Private members**: `_leading_underscore`

## Common Commands

### Environment Setup
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
source venv/bin/activate  # Linux/macOS
# or
.\venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

### Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/test_module.py

# Run with verbose output
pytest -v
```

### Code Quality
```bash
# Format code with Black
black src/ tests/

# Sort imports with isort
isort src/ tests/

# Lint with flake8
flake8 src/ tests/

# Type checking with mypy
mypy src/
```

## Testing Conventions

### Test File Structure
- Test files should be named `test_<module_name>.py`
- Test classes should be named `Test<ClassName>`
- Test functions should be named `test_<functionality>`

### Test Organization
```python
# tests/test_example.py
import pytest
from src.example import ExampleClass

class TestExampleClass:
    """Tests for ExampleClass."""

    def test_method_returns_expected_value(self):
        """Test that method returns the expected value."""
        obj = ExampleClass()
        result = obj.method()
        assert result == expected_value

    @pytest.fixture
    def sample_data(self):
        """Provide sample data for tests."""
        return {"key": "value"}
```

## Git Workflow

### Branch Naming
- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Documentation: `docs/<description>`
- Refactoring: `refactor/<description>`

### Commit Messages
Follow conventional commit format:
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Example Commits
```
feat(auth): add user authentication module
fix(parser): handle empty input gracefully
docs(readme): update installation instructions
test(utils): add unit tests for string helpers
```

## AI Assistant Instructions

### When Making Changes
1. **Read before editing**: Always read existing files before making modifications
2. **Preserve style**: Match the existing code style and conventions
3. **Test coverage**: Add tests for new functionality
4. **Documentation**: Update docstrings and README when adding features
5. **Incremental changes**: Make small, focused commits

### Code Quality Checks
Before committing changes:
1. Ensure code follows PEP 8
2. Run the test suite and verify all tests pass
3. Check for type errors if using type hints
4. Update documentation if behavior changes

### Error Handling
- Use specific exception types, not bare `except:`
- Provide meaningful error messages
- Log errors appropriately for debugging

```python
# Good
try:
    result = process_data(data)
except ValueError as e:
    logger.error(f"Invalid data format: {e}")
    raise

# Avoid
try:
    result = process_data(data)
except:
    pass
```

### Security Considerations
- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Validate and sanitize user input
- Be cautious with file operations and user-provided paths

## Dependencies

### Production Dependencies
*(To be defined as project develops)*

Common Python packages to consider:
- `requests` - HTTP library
- `python-dotenv` - Environment variable management
- `pydantic` - Data validation

### Development Dependencies
- `pytest` - Testing framework
- `pytest-cov` - Test coverage
- `black` - Code formatter
- `isort` - Import sorter
- `flake8` - Linter
- `mypy` - Static type checker

## Project-Specific Notes

### Current State
- Repository initialized
- No source code yet
- Establishing foundational conventions

### Next Steps
1. Create initial project structure (`src/`, `tests/`)
2. Set up `requirements.txt` and `requirements-dev.txt`
3. Add `.gitignore` for Python projects
4. Create `README.md` with project description
5. Implement initial functionality

---

*Last updated: 2025-11-25*
