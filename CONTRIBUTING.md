# Contributing to EdgeGuardian

Thank you for your interest in contributing to EdgeGuardian! We're building an offline AI cybersecurity solution for students, and we welcome contributions from developers, security researchers, students, and enthusiasts.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Contribution Workflow](#contribution-workflow)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)
- [Security Vulnerabilities](#security-vulnerabilities)
- [Community](#community)

---

## Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct:

- Be respectful and inclusive
- Welcome newcomers and students
- Provide constructive feedback
- Focus on what's best for the community
- Show empathy towards other contributors

We do not tolerate harassment, discrimination, or inappropriate behavior.

---

## How Can I Contribute?

### 1. Code Contributions
- Fix bugs or implement new features
- Optimize AI models for AMD hardware
- Improve performance and efficiency
- Add support for new threat detection patterns

### 2. Documentation
- Improve README, guides, and tutorials
- Write technical documentation
- Create video tutorials or demos
- Translate documentation to other languages

### 3. Testing
- Report bugs with detailed reproduction steps
- Test on different AMD hardware configurations
- Perform security audits
- Write unit and integration tests

### 4. Design
- Improve UI/UX of the dashboard
- Create icons, logos, or graphics
- Design educational materials
- Enhance accessibility features

### 5. Community Support
- Answer questions in discussions
- Help other contributors
- Share EdgeGuardian with students
- Write blog posts or tutorials

---

## Getting Started

### Prerequisites

Before contributing, ensure you have:

- **Hardware**: AMD Ryzen 5+ CPU (Radeon GPU recommended)
- **OS**: Windows 11 or Ubuntu 22.04+
- **Python**: 3.10 or higher
- **Git**: 2.30 or higher
- **GitHub Account**: For submitting pull requests

### First-Time Contributors

If you're new to open source:

1. Check out issues labeled `good first issue` or `help wanted`
2. Read our [documentation](docs/)
3. Join our [Discord community](#community)
4. Ask questions - we're here to help!

---

## Development Setup

### 1. Fork and Clone

```bash
# Fork the repository on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/EdgeGuardian.git
cd EdgeGuardian

# Add upstream remote
git remote add upstream https://github.com/EdgeGuardian/EdgeGuardian.git
```

### 2. Create Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Linux)
source venv/bin/activate
```

### 3. Install Dependencies

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Install EdgeGuardian in editable mode
pip install -e .
```

### 4. Install AMD-Specific Dependencies

**For Windows (DirectML):**
```bash
pip install onnxruntime-directml
```

**For Linux (ROCm):**
```bash
# Install ROCm (if not already installed)
# Follow: https://rocm.docs.amd.com/en/latest/deploy/linux/quick_start.html

pip install onnxruntime-rocm
```

### 5. Verify Setup

```bash
# Run tests to verify installation
pytest tests/

# Run EdgeGuardian in development mode
python -m edgeguardian --dev
```

---

## Contribution Workflow

### 1. Create a Branch

```bash
# Update your main branch
git checkout main
git pull upstream main

# Create a feature branch
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b fix/bug-description
```

### 2. Make Changes

- Write clean, readable code
- Follow our [coding standards](#coding-standards)
- Add tests for new functionality
- Update documentation as needed

### 3. Test Your Changes

```bash
# Run all tests
pytest tests/

# Run specific test file
pytest tests/test_script_analyzer.py

# Run with coverage
pytest --cov=edgeguardian tests/

# Run linting
flake8 edgeguardian/
black --check edgeguardian/
```

### 4. Commit Changes

```bash
# Stage your changes
git add .

# Commit with descriptive message
git commit -m "feat: add credential harvesting detection for Chrome"
```

See [Commit Message Guidelines](#commit-message-guidelines) for format.

### 5. Push and Create Pull Request

```bash
# Push to your fork
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

---

## Coding Standards

### Python Style Guide

We follow [PEP 8](https://pep8.org/) with some modifications:

- **Line Length**: 100 characters (not 79)
- **Indentation**: 4 spaces (no tabs)
- **Quotes**: Double quotes for strings
- **Imports**: Organized with `isort`

### Code Formatting

We use automated formatters:

```bash
# Format code with Black
black edgeguardian/

# Sort imports with isort
isort edgeguardian/

# Check with flake8
flake8 edgeguardian/
```

### Naming Conventions

- **Functions/Variables**: `snake_case`
- **Classes**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Private Methods**: `_leading_underscore`

### Documentation

- Use docstrings for all public functions and classes
- Follow [Google Style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for docstrings

```python
def detect_credential_harvesting(script_path: str) -> dict:
    """
    Analyzes a script for credential harvesting patterns.

    Args:
        script_path: Path to the script file to analyze.

    Returns:
        Dictionary containing detection results with keys:
        - is_malicious: Boolean indicating if threats detected
        - confidence: Float between 0 and 1
        - patterns: List of detected malicious patterns

    Raises:
        FileNotFoundError: If script_path does not exist.
    """
    pass
```

### Type Hints

Use type hints for function signatures:

```python
from typing import List, Dict, Optional

def analyze_extensions(extension_ids: List[str]) -> Dict[str, float]:
    """Analyze Chrome extensions for security risks."""
    pass
```

---

## Testing Guidelines

### Test Structure

```
tests/
├── unit/              # Unit tests for individual functions
├── integration/       # Integration tests for components
├── performance/       # Performance benchmarks
└── fixtures/          # Test data and mock files
```

### Writing Tests

```python
import pytest
from edgeguardian.analyzers import ScriptAnalyzer

def test_detect_reverse_shell():
    """Test detection of reverse shell patterns."""
    analyzer = ScriptAnalyzer()
    result = analyzer.analyze("tests/fixtures/reverse_shell.py")
    
    assert result["is_malicious"] is True
    assert result["confidence"] > 0.8
    assert "reverse_shell" in result["patterns"]

def test_false_positive_legitimate_script():
    """Ensure legitimate scripts are not flagged."""
    analyzer = ScriptAnalyzer()
    result = analyzer.analyze("tests/fixtures/legitimate_script.py")
    
    assert result["is_malicious"] is False
```

### Running Tests

```bash
# Run all tests
pytest

# Run with verbose output
pytest -v

# Run specific test
pytest tests/unit/test_script_analyzer.py::test_detect_reverse_shell

# Run with coverage report
pytest --cov=edgeguardian --cov-report=html
```

### Performance Tests

For performance-critical code:

```python
import pytest
from edgeguardian.analyzers import ScriptAnalyzer

def test_inference_speed():
    """Ensure inference completes within 100ms."""
    analyzer = ScriptAnalyzer()
    
    import time
    start = time.time()
    analyzer.analyze("tests/fixtures/sample_script.py")
    duration = time.time() - start
    
    assert duration < 0.1, f"Inference took {duration}s, expected <0.1s"
```

---

## Commit Message Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/):

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Examples

```
feat(analyzer): add keylogger detection pattern

Implemented detection for common keylogger behaviors including
clipboard monitoring and keystroke logging.

Closes #123
```

```
fix(wifi): resolve false positives on WPA3 networks

Updated WiFi security detection to properly recognize WPA3
encryption as secure.

Fixes #456
```

```
docs(readme): add AMD GPU setup instructions

Added detailed steps for configuring ROCm on Ubuntu 22.04.
```

---

## Pull Request Process

### Before Submitting

- [ ] Code follows our style guidelines
- [ ] All tests pass locally
- [ ] New tests added for new functionality
- [ ] Documentation updated
- [ ] Commit messages follow conventions
- [ ] No merge conflicts with main branch

### PR Template

When creating a PR, include:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
Describe testing performed

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Code follows style guide
```

### Review Process

1. Automated checks run (tests, linting, coverage)
2. At least one maintainer reviews your code
3. Address feedback and update PR
4. Once approved, maintainer will merge

### After Merge

- Delete your feature branch
- Update your local main branch
- Celebrate! 🎉

---

## Reporting Bugs

### Before Reporting

- Check existing issues to avoid duplicates
- Test on the latest version
- Gather system information

### Bug Report Template

```markdown
**Describe the Bug**
Clear description of the issue

**To Reproduce**
Steps to reproduce:
1. Go to '...'
2. Click on '...'
3. See error

**Expected Behavior**
What should happen

**Screenshots**
If applicable

**System Information**
- OS: [e.g., Windows 11]
- CPU: [e.g., AMD Ryzen 7 5800X]
- GPU: [e.g., AMD Radeon RX 6700 XT]
- Python Version: [e.g., 3.10.5]
- EdgeGuardian Version: [e.g., 1.0.0]

**Additional Context**
Any other relevant information
```

---

## Suggesting Features

We welcome feature suggestions! Please:

1. Check if the feature is already requested
2. Explain the use case and benefits
3. Consider implementation complexity
4. Be open to discussion and alternatives

### Feature Request Template

```markdown
**Feature Description**
Clear description of the proposed feature

**Problem It Solves**
What problem does this address?

**Proposed Solution**
How should it work?

**Alternatives Considered**
Other approaches you've thought about

**Additional Context**
Mockups, examples, or references
```

---

## Security Vulnerabilities

**DO NOT** report security vulnerabilities through public GitHub issues.

Instead:
- Email: security@edgeguardian.dev
- Use GitHub Security Advisories (private reporting)
- Include detailed reproduction steps
- Allow time for patching before public disclosure

We follow responsible disclosure practices.

---

## Community

### Get Help

- **Discord**: [Join our server](https://discord.gg/edgeguardian)
- **Discussions**: [GitHub Discussions](https://github.com/EdgeGuardian/EdgeGuardian/discussions)
- **Email**: support@edgeguardian.dev

### Stay Updated

- **Twitter**: [@EdgeGuardianAI](https://twitter.com/EdgeGuardianAI)
- **Blog**: [blog.edgeguardian.dev](https://blog.edgeguardian.dev)
- **Newsletter**: Subscribe for monthly updates

---

## Recognition

Contributors are recognized in:
- [CONTRIBUTORS.md](CONTRIBUTORS.md)
- Release notes
- Project website

Top contributors may receive:
- Maintainer status
- AMD hardware for testing
- Conference sponsorships

---

## Questions?

Don't hesitate to ask! We're here to help:
- Open a [Discussion](https://github.com/EdgeGuardian/EdgeGuardian/discussions)
- Join our [Discord](https://discord.gg/edgeguardian)
- Email: contribute@edgeguardian.dev

---

**Thank you for contributing to EdgeGuardian! Together, we're making cybersecurity accessible to students worldwide.** 🛡️
