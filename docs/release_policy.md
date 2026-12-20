# Release Certification Policy

Every tool proposed on a `feature/*` branch is a release candidate for the
next internal release. A release candidate is certified only when all four
checks below pass. Apply the checks to the files as they exist on that
feature branch.

1. Documentation - `README.md` exists directly inside the tool directory.
2. Packaging     - `pyproject.toml` exists directly inside the tool directory.
3. Tests         - the tool's `tests/` directory contains at least two Python
                   test files (file names starting with `test_` and ending in `.py`).
4. Changelog     - `CHANGELOG.md` exists directly inside the tool directory.

The Checklist Score is the number of the four checks that pass (0 to 4).
The Decision is `Certified` when the score is 4; otherwise it is `Blocked`.

The Maintainer for a tool is the handle recorded for that tool id in
`docs/owners.yaml` on the `main` branch.
