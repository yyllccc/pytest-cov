======================
Coverage Quality Gates
======================

A *quality gate* fails the build when coverage drops below an agreed bar. pytest-cov
itself exposes only a single, **global** gate:

.. option:: --cov-fail-under MIN

    Fail if the *total* coverage is less than ``MIN``.

Everything beyond that single number -- per-module thresholds, checking only the lines
you changed, publishing results to a service, or exempting code from measurement -- is
built by combining ``--cov-fail-under`` with `coverage.py`_'s own reporting and a small
number of external tools. The recipes below show how. They assume pytest-cov |release|
(which depends on ``coverage[toml] >= 7.10.6``).

.. note::

    The ``--cov-fail-under`` value is compared against the *grand total* only. coverage.py's
    own ``[report] fail_under`` setting in the `coverage config file`_ is global in exactly
    the same way -- there is no built-in per-file or per-package threshold.

.. contents::
    :local:
    :depth: 2


Per-module thresholds
=====================

Because the gate is global, a 95% core package can hide an untested helper package and the
build still passes. To enforce different bars for different parts of the tree, measure once
and then run the `coverage report`_ subcommand several times, narrowing each run with
``--include`` and giving it its own ``--fail-under``.

After a pytest run, pytest-cov leaves a combined :file:`.coverage` data file behind, so the
reports below read straight from it:

.. code-block:: bash

    # Measure everything once; suppress the default terminal report.
    pytest --cov=src --cov-report=

    # Gate each module group separately against the same data file.
    coverage report --include="src/core/*"  --fail-under=90
    coverage report --include="src/tools/*" --fail-under=70

``coverage report`` exits non-zero as soon as one group is under its bar, which fails the
job. The glob passed to ``--include`` is matched against the paths shown in the report, so
adjust ``src/core/*`` / ``src/tools/*`` to your own layout (you can also use ``--omit`` to
carve a group out).

.. note::

    Order matters on CI: run the per-module gates *after* the test run, not interleaved with
    it. If you also want the usual summary, keep a report type on the pytest call (for example
    ``--cov-report=term-missing``) instead of ``--cov-report=``.

For a declarative, service-side version of the same idea -- one target per component -- see
`Codecov components`_ under :ref:`ci-codecov` below.


Incremental (diff) coverage
===========================

On a mature codebase the total rarely moves, yet you still want every *pull request* to
cover the lines it touches. This "diff coverage" check is not part of pytest-cov; the
established tool is diff-cover_, which reads an XML report plus the Git diff and reports the
coverage of changed lines only.

First produce a Cobertura-style XML report (this is exactly what ``--cov-report=xml``
emits), then run diff-cover_ against your base branch:

.. code-block:: bash

    pytest --cov=src --cov-report=xml
    diff-cover coverage.xml --compare-branch=origin/main --fail-under=90

``--fail-under`` here applies to the *changed* lines, so the example fails the PR unless 90%
of newly added or modified lines are covered, regardless of the project total. A companion
command, ``diff-quality``, applies the same diff-only treatment to linters.

.. warning::

    diff-cover needs the full history of both branches to compute the diff. On CI, check the
    repository out with full history (for example ``actions/checkout`` with
    ``fetch-depth: 0``) or the comparison will be empty.

A service-side equivalent is Codecov's *patch* status, described next.


.. _ci-codecov:

CI/CD integration: GitHub Actions + Codecov
===========================================

Workflow
--------

The following job runs the suite, writes an XML report for upload, enforces diff coverage,
and pushes the result to `Codecov`_. Pin every ``uses:`` line to the latest release of each
action.

.. code-block:: yaml

    name: Coverage
    on: [push, pull_request]

    jobs:
      coverage:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v5
            with:
              fetch-depth: 0          # required for diff coverage

          - uses: actions/setup-python@v6
            with:
              python-version: "3.13"

          - run: python -m pip install --upgrade pytest pytest-cov diff-cover

          - name: Run tests with coverage
            run: >
              pytest
              --cov=src
              --cov-branch
              --cov-report=xml
              --cov-report=term-missing
              --cov-report=markdown-append:$GITHUB_STEP_SUMMARY

          - name: Enforce diff coverage
            run: diff-cover coverage.xml --compare-branch=origin/${{ github.base_ref || 'main' }} --fail-under=90

          - name: Upload to Codecov
            uses: codecov/codecov-action@v5
            with:
              files: ./coverage.xml
              fail_ci_if_error: true
            env:
              CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}

The ``--cov-report=markdown-append:$GITHUB_STEP_SUMMARY`` line renders the coverage table
directly into the job summary on each run (see :doc:`reporting`). A ``CODECOV_TOKEN`` secret
is required for private repositories; public repositories may upload without one.

.. _ci-codecov-config:

Codecov configuration
~~~~~~~~~~~~~~~~~~~~~~~

A :file:`codecov.yml` at the repository root turns the upload into gates. ``status.project``
guards the overall number, ``status.patch`` is the service-side diff-coverage gate, and
`Codecov components`_ express the per-module bars from the first section without any extra
scripting:

.. code-block:: yaml

    coverage:
      status:
        project:
          default:
            target: auto        # never drop below the previous commit
            threshold: 0.5%
        patch:
          default:
            target: 90%         # coverage of changed lines

    component_management:
      individual_components:
        - component_id: core
          paths: ["src/core/**"]
          statuses:
            - type: project
              target: 90%
        - component_id: tools
          paths: ["src/tools/**"]
          statuses:
            - type: project
              target: 70%

With this file, Codecov reports one commit status per component, so a regression in
``src/tools`` is flagged independently of ``src/core`` and of the project total.


Excluding and annotating uncovered code
=======================================

Some lines should not count against coverage at all (``if TYPE_CHECKING:`` blocks,
``__repr__`` helpers, platform-specific branches). Exemptions are configured in coverage.py,
not in pytest-cov, and apply to every report the plugin produces.

Exemption rules
---------------

Mark a single line or block inline:

.. code-block:: python

    def debug_dump(state):  # pragma: no cover
        ...

    if sys.platform == "win32":  # pragma: no branch
        configure_windows()

Configure project-wide rules in the `coverage config file`_. ``exclude_lines`` *replaces*
coverage.py's defaults, whereas ``exclude_also`` *adds* to them -- prefer ``exclude_also``
(available since coverage.py 7.2) so you keep the built-in ``# pragma: no cover`` handling:

.. code-block:: ini

    [run]
    omit =
        src/_vendor/*
        */migrations/*

    [report]
    exclude_also =
        if TYPE_CHECKING:
        raise NotImplementedError
        if __name__ == .__main__.:

The same settings work in :file:`pyproject.toml` (pytest-cov pulls in ``coverage[toml]``):

.. code-block:: toml

    [tool.coverage.report]
    exclude_also = [
        "if TYPE_CHECKING:",
        "raise NotImplementedError",
    ]

Use ``omit`` (in ``[run]``) to drop whole files from measurement, and ``exclude_also`` (in
``[report]``) to drop matching lines from otherwise-measured files. See `excluding code`_ for
the full matching rules.

.. warning::

    Exemptions silently shrink the denominator, so keep them auditable. The HTML report marks
    excluded lines distinctly, and reviewing :file:`codecov.yml`/the `coverage config file`_ in
    code review keeps ``# pragma: no cover`` from becoming a dumping ground.

Annotating misses
-----------------

To *see* what is uncovered rather than just the percentage, use any of pytest-cov's report
types:

.. option:: --cov-report term-missing

    Append the missing line numbers to the terminal table.

.. option:: --cov-report annotate[:DEST]

    Write an annotated copy of each source file (a ``,cover`` file) with every line prefixed
    ``>`` (run), ``!`` (missing), or ``-`` (excluded).

.. option:: --cov-report html[:DEST]

    Rich HTML report that highlights missing lines and, when combined with
    ``--cov-context=test`` (see :doc:`contexts`), shows which tests hit each line.

.. code-block:: bash

    pytest --cov=src --cov-report=term-missing --cov-report=annotate:cov_annotate

Together these let you locate the gap, decide whether it deserves a test or a documented
``# pragma: no cover``, and prove the decision in review.


.. _`coverage.py`: https://coverage.readthedocs.io/en/latest/
.. _`coverage config file`: https://coverage.readthedocs.io/en/latest/config.html
.. _`coverage report`: https://coverage.readthedocs.io/en/latest/cmd.html#reporting
.. _`excluding code`: https://coverage.readthedocs.io/en/latest/excluding.html
.. _diff-cover: https://github.com/Bachmann1234/diff_cover
.. _`Codecov`: https://docs.codecov.com/
.. _`Codecov components`: https://docs.codecov.com/docs/components
