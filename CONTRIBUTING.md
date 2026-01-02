# Contributing to SQLMind AI

Thank you for your interest in contributing to SQLMind AI! 🎉

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Respect different viewpoints and experiences

## How to Contribute

### Reporting Bugs

1. Check if the bug has already been reported in [Issues](https://github.com/atiilla/sqlmap-ai/issues)
2. If not, create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details (OS, Python version, etc.)
   - Error messages/logs if applicable

### Suggesting Features

1. Check existing feature requests
2. Create a new issue with:
   - Clear description of the feature
   - Use case and benefits
   - Implementation ideas (if any)

### Pull Requests

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes**:
   - Follow the existing code style
   - Add comments for complex logic
   - Update documentation if needed
   - Add tests if applicable
4. **Commit your changes**: `git commit -m 'Add amazing feature'`
   - Use clear, descriptive commit messages
5. **Push to your fork**: `git push origin feature/amazing-feature`
6. **Open a Pull Request**:
   - Describe what your PR does
   - Reference any related issues
   - Add screenshots if UI changes

## Development Setup

### Prerequisites

- Python 3.8+
- SQLMap installed globally
- Git

### Setup Steps

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/sqlmap-ai.git
cd sqlmap-ai

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e ".[dev]"

# Install pre-commit hooks (optional)
pip install pre-commit
pre-commit install
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=sqlmap_ai

# Run specific test file
pytest tests/test_config_manager.py
```

### Code Style

- Follow PEP 8 style guide
- Use type hints where possible
- Maximum line length: 88 characters (Black default)
- Use Black for formatting: `black sqlmap_ai/`
- Use flake8 for linting: `flake8 sqlmap_ai/`

### Project Structure

```
sqlmap-ai/
├── sqlmap_ai/          # Main package
│   ├── __init__.py     # Package initialization
│   ├── cli.py          # Command-line interface
│   ├── main.py         # Main application logic
│   ├── runner.py       # SQLMap execution
│   ├── ai_analyzer.py  # AI analysis logic
│   └── ...
├── utils/              # Utility modules
├── tests/              # Test suite
├── docs/               # Documentation
└── ...
```

## Areas for Contribution

### High Priority
- **Test Coverage** - Add more unit and integration tests
- **Documentation** - Improve docstrings and user guides
- **Error Handling** - Better error messages and recovery
- **Performance** - Optimize AI provider calls and caching

### Medium Priority
- **New AI Providers** - Add support for more LLM providers
- **UI Improvements** - Better CLI experience
- **Report Formats** - Additional export formats (PDF, CSV)
- **CI/CD** - GitHub Actions workflows

### Low Priority
- **Web UI** - Optional web-based interface
- **Plugins** - Plugin system for extensions
- **Internationalization** - Multi-language support

## Commit Message Guidelines

Use clear, descriptive commit messages:

```
feat: Add support for new AI provider
fix: Resolve timeout handling issue
docs: Update installation instructions
refactor: Simplify AI provider selection
test: Add tests for config manager
chore: Update dependencies
```

## Pull Request Checklist

- [ ] Code follows the project style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] Tests added/updated (if applicable)
- [ ] All tests pass
- [ ] No new warnings or errors
- [ ] Changes tested manually

## Questions?

- Open an issue for questions
- Check existing documentation
- Review closed issues/PRs

Thank you for contributing to SQLMind AI! 🚀

