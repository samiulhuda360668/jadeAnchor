# jadeAnchor

![CI](https://img.shields.io/github/actions/workflow/status/samiulhuda360668/jadeAnchor/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/samiulhuda360668/jadeAnchor?color=blue) ![Version](https://img.shields.io/badge/version-2.6.2-green)

jadeAnchor is a terminal-first tool for batch text operations. It reads input files, processes each line with configurable rules (trim whitespace, uppercase, add line numbers), and outputs results to a file or stdout. Built with Click for argument parsing and Rich for colored output.

## Features

- YAML configuration file support for reusable processing pipelines
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Pytest test suite with coverage for core processing logic
- Stdin support for piping: `cat data.txt | jadeAnchor --output -`
- Rich terminal output with colored, structured formatting and progress indicators
- Cross-platform: tested on Linux, macOS, and Windows
- Click-based CLI with --input, --output, --config, and --verbose options

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install jadeAnchor
# or
pipx install jadeAnchor
# or from source
git clone https://github.com/samiulhuda360668/jadeAnchor.git
cd jadeAnchor && pip install -e .
```

## Usage

```bash
# Process a file with default settings
jadeAnchor --input data.txt --output result.txt

# Use a YAML config file and verbose logging
jadeAnchor --config config.yaml --verbose

# Pipe from stdin
cat data.txt | jadeAnchor --output -

# Show help and version
jadeAnchor --help
jadeAnchor --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
jadeAnchor/
├── src/jadeAnchor/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## FAQ

**Is this production-ready?**
Yes, jadeAnchor includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, jadeAnchor is licensed under the GPL-3.0. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/samiulhuda360668/jadeAnchor/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/samiulhuda360668/jadeAnchor/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 nina khan.
