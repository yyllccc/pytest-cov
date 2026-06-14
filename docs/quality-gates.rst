==============================
Coverage Quality Gate Guide
==============================

This guide covers how to set up coverage quality gates with pytest-cov and coverage.py, including per-module thresholds,
incremental coverage checks, CI/CD integration, and exemption rules.

.. note::

    All examples below assume a ``src``-layout project with a package named ``myproj``. Adjust paths to match your project layout.


Per-module coverage thresholds
===============================

The ``--cov-fail-under`` option enforces a single global threshold. For finer-grained control across different modules, use
coverage.py's ``fail_under`` in combination with ``include`` patterns, or use the ``coverage json`` report with an external script.

Using multiple coverage runs
-----------------------------

Run coverage separately for each module group with different thresholds. In your :file:`pyproject.toml`::

    [tool.pytest.ini_options]
    addopts = "--cov=src/myproj/core --cov=src/myproj/utils --cov-report=term-missing"

Then in your CI pipeline, invoke separate checks with ``coverage report``::

    coverage report --include="src/myproj/core/*" --fail-under=90
    coverage report --include="src/myproj/utils/*" --fail-under=70

The single pytest run produces one :file:`.coverage` data file that ``coverage report --include`` can then query per-module.

.. note::

    If you run **multiple** pytest invocations (e.g. one per test environment), use ``--cov-append`` to accumulate coverage
    data into a single :file:`.coverage` file before running the threshold checks.

Using coverage.py configuration
--------------------------------

Coverage.py supports per-file reporting thresholds via the ``[report]`` section. In :file:`.coveragerc`:

.. code-block:: ini

    [report]
    fail_under = 90
    exclude_also =
        pragma: no cover
        def __repr__

Or in :file:`pyproject.toml`:

.. code-block:: toml

    [tool.coverage.report]
    fail_under = 90
    exclude_also = [
        "pragma: no cover",
        "def __repr__",
    ]

.. note::

    The ``fail_under`` setting in :file:`.coveragerc` applies to the **total** coverage. It does not support per-module thresholds
    directly. For per-module enforcement, use the ``coverage report --include`` approach described above, or use a
    third-party tool such as `diff-cover`_.

Scripted threshold checks
--------------------------

For projects that need per-module thresholds in a single step, a small script can parse the JSON report:

.. code-block:: bash

    pytest --cov=myproj --cov-report=json tests/

Then check thresholds with a Python script:

.. code-block:: python

    import json
    import sys

    THRESHOLDS = {
        "src/myproj/core": 90,
        "src/myproj/utils": 70,
    }

    with open("coverage.json") as f:
        data = json.load(f)

    failed = False
    for path, min_pct in THRESHOLDS.items():
        file_data = data["files"].get(path)
        if file_data is None:
            # match prefix for directories
            for fpath, fdata in data["files"].items():
                if fpath.startswith(path + "/"):
                    pct = fdata["summary"]["percent_covered"]
                    if pct < min_pct:
                        print(f"FAIL: {fpath} is {pct:.1f}% (need {min_pct}%)")
                        failed = True
        else:
            pct = file_data["summary"]["percent_covered"]
            if pct < min_pct:
                print(f"FAIL: {path} is {pct:.1f}% (need {min_pct}%)")
                failed = True

    sys.exit(1 if failed else 0)


Incremental code coverage
==========================

Incremental coverage checks ensure that **new or modified** code meets a coverage threshold, without requiring the entire
codebase to meet that bar. This is useful for gradually improving coverage in legacy projects.

Using diff-cover
-----------------

The `diff-cover`_ tool reads the coverage XML report and a git diff to compute coverage only for changed lines.

Install it alongside pytest-cov::

    pip install diff-cover

Run coverage and then check the diff:

.. code-block:: bash

    pytest --cov=myproj --cov-report=xml tests/
    diff-cover coverage.xml --compare-branch=origin/main --fail-under=80

This will fail the build if less than 80% of the lines changed relative to ``origin/main`` are covered.

You can combine this with per-module thresholds:

.. code-block:: bash

    diff-cover coverage.xml --compare-branch=origin/main --fail-under=90 \
        --src-roots=src/myproj/core
    diff-cover coverage.xml --compare-branch=origin/main --fail-under=70 \
        --src-roots=src/myproj/utils

Using coverage.py diff report
------------------------------

Coverage.py 7.x does not include a built-in diff report, but you can combine ``coverage json`` output with ``git diff``
in a custom script. The general approach:

1. Generate a JSON coverage report: ``pytest --cov=myproj --cov-report=json tests/``
2. Get the list of changed lines: ``git diff --unified=0 origin/main``
3. Cross-reference changed lines with the JSON ``missing_lines`` data
4. Fail if the ratio of covered changed lines is below the threshold


CI/CD integration
==================

GitHub Actions with Codecov
----------------------------

A complete workflow that runs coverage, uploads to `Codecov`_, and enforces quality gates:

.. code-block:: yaml

    # .github/workflows/ci.yml
    name: CI

    on:
      push:
        branches: [main]
      pull_request:

    jobs:
      test:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
            with:
              fetch-depth: 0  # needed for diff-cover

          - uses: actions/setup-python@v5
            with:
              python-version: "3.12"

          - name: Install dependencies
            run: |
              python -m pip install --upgrade pip
              pip install -e ".[testing]" pytest-cov diff-cover

          - name: Run tests with coverage
            run: |
              pytest --cov=myproj --cov-report=xml --cov-report=term-missing tests/

          - name: Upload coverage to Codecov
            uses: codecov/codecov-action@v4
            with:
              token: ${{ secrets.CODECOV_TOKEN }}
              files: ./coverage.xml
              fail_ci_if_error: true

          - name: Check incremental coverage
            if: github.event_name == 'pull_request'
            run: |
              diff-cover coverage.xml \
                --compare-branch=origin/main \
                --fail-under=80

          - name: Check per-module thresholds
            run: |
              coverage report --include="src/myproj/core/*" --fail-under=90
              coverage report --include="src/myproj/utils/*" --fail-under=70

Codecov configuration
----------------------

Codecov supports server-side quality gates via a :file:`codecov.yml` file in your repository root:

.. code-block:: yaml

    coverage:
      status:
        project:
          default:
            target: 85%
            threshold: 1%
          core:
            paths:
              - src/myproj/core/
            target: 90%
          utils:
            paths:
              - src/myproj/utils/
            target: 70%
        patch:
          default:
            target: 80%
            threshold: 5%

    comment:
      layout: "reach,diff,flags,files"
      behavior: default
      require_changes: true

The ``project`` status checks overall coverage for the given paths. The ``patch`` status checks coverage of lines changed
in the pull request. With ``threshold`` you allow a small regression margin.

GitHub Actions with markdown report
-------------------------------------

For a lightweight setup without Codecov, use pytest-cov's ``markdown-append`` report to post coverage directly to the
GitHub Actions job summary:

.. code-block:: yaml

    # .github/workflows/ci.yml
    name: CI

    on:
      push:
        branches: [main]
      pull_request:

    jobs:
      test:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-python@v5
            with:
              python-version: "3.12"

          - name: Install dependencies
            run: pip install -e ".[testing]" pytest-cov

          - name: Run tests with coverage
            run: |
              pytest --cov=myproj \
                     --cov-report=term-missing \
                     --cov-report=xml \
                     --cov-report=markdown-append:$GITHUB_STEP_SUMMARY \
                     tests/

          - name: Enforce coverage threshold
            run: |
              coverage report --include="src/myproj/core/*" --fail-under=90
              coverage report --include="src/myproj/utils/*" --fail-under=70


Exemption rules
===============

Coverage.py supports excluding code from measurement via exclusion patterns. Lines matching these patterns are not counted
as missing.

Built-in pragma exclusion
--------------------------

The default exclusion pattern is ``pragma: no cover``. Add the comment to any line or block:

.. code-block:: python

    def platform_specific():
        if sys.platform == "win32":  # pragma: no cover
            return windows_impl()
        return unix_impl()

You can also exclude an entire block:

.. code-block:: python

    if False:  # pragma: no cover
        # This code is unreachable but kept for documentation
        pass

Custom exclusion patterns
--------------------------

Define additional patterns in :file:`.coveragerc`:

.. code-block:: ini

    [report]
    exclude_also =
        pragma: no cover
        def __repr__
        if self\.debug:
        raise AssertionError
        raise NotImplementedError
        if __name__ == .__main__.:
        if TYPE_CHECKING:
        @overload

Or in :file:`pyproject.toml`:

.. code-block:: toml

    [tool.coverage.report]
    exclude_also = [
        "pragma: no cover",
        "def __repr__",
        "if self\\.debug:",
        "raise AssertionError",
        "raise NotImplementedError",
        "if __name__ == .__main__.:",
        "if TYPE_CHECKING:",
        "@overload",
    ]

.. note::

    Use ``exclude_also`` (not ``exclude_lines``) to **add** patterns on top of the defaults. Using ``exclude_lines``
    **replaces** the defaults entirely, which is usually not what you want.

Partial line exclusions
-------------------------

Use ``partial_branches`` to exclude specific branches from branch coverage analysis:

.. code-block:: ini

    [report]
    partial_branches =
        pragma: no branch
        while True:

Or in :file:`pyproject.toml`:

.. code-block:: toml

    [tool.coverage.report]
    partial_branches = [
        "pragma: no branch",
        "while True:",
    ]

Omitting files
---------------

Exclude entire files or directories from coverage measurement:

.. code-block:: ini

    [run]
    omit =
        src/myproj/_vendor/*
        src/myproj/migrations/*
        */tests/*

Or in :file:`pyproject.toml`:

.. code-block:: toml

    [tool.coverage.run]
    omit = [
        "src/myproj/_vendor/*",
        "src/myproj/migrations/*",
        "*/tests/*",
    ]

Using pytest markers for test-level exclusion
----------------------------------------------

Use the ``no_cover`` marker to disable coverage collection for specific tests (see :doc:`markers-fixtures`):

.. code-block:: python

    import pytest

    @pytest.mark.no_cover
    def test_slow_integration():
        # Coverage collection is disabled for this test.
        # Useful for tests that interact with external services
        # or produce non-deterministic coverage data.
        pass

.. warning::

    The ``no_cover`` marker disables **all** coverage collection during the marked test, including subprocess coverage.
    Use it sparingly and only when coverage data from the test is unreliable or irrelevant.

Exemption best practices
--------------------------

* **Prefer ``exclude_also`` over ``exclude_lines``** to keep the default ``pragma: no cover`` pattern active.
* **Document exemptions** with a comment explaining why the code is excluded.
* **Review exemptions periodically** — code that was once unreachable may become testable after refactoring.
* **Use file-level ``omit``** for vendored code, migrations, and generated files rather than scattering ``pragma`` comments.
* **Keep ``no_cover`` markers rare** and add a comment or link to the tracking issue explaining why.


.. _`diff-cover`: https://github.com/Bachmann1234/diff-cover
.. _`Codecov`: https://codecov.io/
