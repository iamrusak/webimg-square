# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Python CLI tool for batch image processing, distributed as a PyPI package. The command `webimg-square` handles:
- Making images square with intelligent padding (auto-detects background color from image corners)
- Resizing images larger than 2500x2500 (configurable)
- PNG transparency preservation
- AVIF to PNG conversion
- Recursive directory processing

## Development Commands

```bash
# Setup virtual environment
python -m venv venv
source venv/bin/activate
pip install -e ".[dev]"

# Run tests
pytest

# Run tests with coverage
pytest --cov=webimg_square

# Build package
pip install build
python -m build

# Manual PyPI publish
pip install twine
twine upload dist/*
```

## Architecture

```
src/webimg_square/
├── __init__.py     # Package version
└── cli.py          # Main CLI entry point and image processing logic
```

Single-module CLI design using Pillow for image manipulation and numpy for numerical operations (corner color detection).

## Key Functions in cli.py

- `detect_background_color(img)` - Analyzes image corners to determine padding color
- `process_image(path, max_size, dry_run)` - Main processing logic for a single image
- `find_images(path, recursive)` - Discovers image files in paths
- `main(args)` - CLI entry point

## Processing Logic

1. Already square → skip
2. Non-square → pad to larger dimension
3. Larger than max_size → resize then pad
4. Transparent PNG → use transparent padding
5. AVIF → convert to PNG

## Package Configuration

- Package name on PyPI: `webimg-square`
- CLI command after install: `webimg-square`
- Entry point defined in `pyproject.toml`
- GitHub Actions workflow (`.github/workflows/publish.yml`) auto-publishes to PyPI on version tag releases (vX.Y.Z)

## Testing

Tests are in `tests/test_cli.py` and cover:
- Square image skipping
- Small image no-upscale behavior
- Large image resize + square
- Landscape/portrait squaring
- PNG transparency preservation
- Background color detection
- CLI interface
- Edge cases
