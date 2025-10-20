# Vulnerability Analyzer - PyPI Ready Status

## Release status

The `vulnerability-analyzer` project is packaged and ready for publication, but pushes to this repository **do not** automatically deploy to PyPI. Publishing still requires a maintainer to run the release commands locally.

### Package information
- **Name:** `vulnerability-analyzer`
- **Current version:** `1.2.1`
- **License:** MIT
- **Supported Python versions:** 3.8+

### Manual release checklist
1. Build a fresh distribution: `rm -rf dist/ && python -m build`
2. Optionally verify on TestPyPI: `python -m twine upload --repository testpypi dist/*`
3. Publish to PyPI when ready: `python -m twine upload dist/*`

### Notes
- Confirm that the version in `pyproject.toml` matches the intended release tag before uploading.
- Ensure credentials for TestPyPI/PyPI are configured in `~/.pypirc` or provided via environment variables.
- After uploading, create a corresponding Git tag and changelog entry to match the published version.