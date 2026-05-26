# pyagent-coverage-hawk

> Code coverage analyzer that identifies untested paths, suggests targeted tests, and tracks coverage trends over time

## Installation

```bash
pip install pyagent-coverage-hawk
```

Or run directly:

```bash
python -m coverage_hawk.cli target/
```

## Quick Start

```python
from coverage_hawk import CoverageHawk

tool = CoverageHawk()
result = tool.analyze("path/to/target")
print(tool.report())
```

## CLI Usage

```bash
# Basic analysis
coverage-hawk ./src/

# JSON output
coverage-hawk ./src/ --format json

# Verbose mode with output file
coverage-hawk ./src/ --verbose --output report.md --format markdown

# Limit findings
coverage-hawk ./src/ --max-items 50
```

## Features

- **AI-Powered Analysis**: Uses intelligent pattern recognition to detect issues
- **Multiple Output Formats**: Text, JSON, and Markdown reporting
- **CLI & Library**: Use as command-line tool or import as Python library
- **Configurable**: Customize behavior through config dict or CLI args
- **Extensible**: Override `_process` and `_analyze_file` for custom logic

## API Reference

### `CoverageHawk(config=None)`

Main class for coverage-hawk operations.

**Parameters:**
- `config` (dict, optional): Configuration options
  - `verbose` (bool): Enable verbose logging
  - `output_format` (str): Default output format (text|json|markdown)
  - `max_items` (int): Maximum findings to collect
  - `timeout` (int): Operation timeout in seconds

### `analyze(target, **kwargs)`

Run analysis on target file or directory.

**Returns:** `Dict[str, Any]` with findings, summary, and metadata.

### `report(output_format=None)`

Generate report from collected results.

## License

MIT License - Part of [PyAgent](https://github.com/everything-is-oke/pyagent-coverage-hawk)

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request
