# Vulnerability Analyzer - PyPI Release Checklist

This project is packaged for distribution, but pushes to the repository **do not** deploy to PyPI. A maintainer must perform the release steps locally whenever a new version should be published.

## Package Metadata
- **Package name:** `vulnerability-analyzer`
- **Current version:** `1.2.1`
- **License:** MIT
- **Supported Python versions:** 3.8+

## Pre-Release Verification
1. Ensure the changelog includes the upcoming version.
2. Confirm `pyproject.toml` reflects the intended version number.
3. Run the full test suite on a clean environment.
4. Verify the CLI entry point (`python -m vulnerability_analyzer.cli --help`) works in a fresh virtualenv.
5. Remove any stale build artifacts with `rm -rf build/ dist/ *.egg-info`.

## Publishing Steps
1. Build distributions: `python -m build`
2. Optionally verify on TestPyPI: `python -m twine upload --repository testpypi dist/*`
3. Upload to PyPI: `python -m twine upload dist/*`
4. Create and push the Git tag that matches the published version.

## Post-Release Tasks
- Verify the release appears on https://pypi.org/project/vulnerability-analyzer/
- Announce the release and update downstream references if needed.
- Regenerate or update documentation sites to reflect the new version.
