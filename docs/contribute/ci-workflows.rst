.. _ci-workflows:

.. meta::
  :description: Reference the GitHub Actions workflows that test and publish the gopkg-k8s charm and that build, check, and execute its documentation.

CI workflows
============

Integration tests
-----------------

Workflow: ``.github/workflows/integration-test.yaml``

This workflow builds the rock and the charm for AMD64, then runs the Juju
integration suite in ``app/charm/tests/integration`` on a fresh Canonical
Kubernetes cloud. It reuses
Canonical's shared workflow,
``canonical/charm-ci/.github/workflows/integration-test.yml``, pinned to a
specific commit, and runs each test module as its own job, once on Juju 3
and once on Juju 4. To run the same suite on your machine, see
:ref:`full-integration-suite-local`.

Current behavior:

- runs on every pull request, on every push to ``main``, and every Saturday
  at 15:00 UTC
- each test module logs the Juju version of its model and fails unless the
  major version is the one its spread backend expects: 3 for
  ``integration-test``, 4 for ``integration-test-juju4``
- ``test_charm.py`` deploys the charm with the freshly built image and checks
  that one unit becomes active, answers the health check, and serves
  metrics
- ``test_integrations.py`` integrates each of the charm's endpoints with a
  published counterpart and checks that both sides settle in ``active``:
  ``ingress`` with ``nginx-ingress-integrator``, which must then route
  ``gopkg.example.com`` to the service; ``logging`` with ``loki-k8s``, which
  must receive a log record from the service; ``metrics-endpoint`` with
  ``prometheus-k8s``, which must report a healthy scrape target for the
  charm; and ``grafana-dashboard`` with ``grafana-k8s``
- the Loki, Prometheus, and Grafana charms come from the ``2/stable``
  channel, which is published for amd64 only, so those tests are skipped on
  arm64 hosts

Integration tests on Juju release candidates
--------------------------------------------

Workflow: ``.github/workflows/integration-test-juju-candidate.yaml``

This workflow runs the same integration suite on Juju's ``4/candidate``
channel, so that a Juju release candidate which breaks the charm shows up
before the release reaches ``4/stable``. It runs the ``juju4-candidate``
spread backend, which ``concierge-juju4-candidate.yaml`` provisions.

Current behavior:

- runs every Sunday at 15:00 UTC, on demand, and on pull requests that change
  the workflow or its concierge file; other pull requests do not run it
- while ``4/candidate`` holds no release, the snap store installs the
  ``4/stable`` release instead, so the run tests the same Juju as the Juju 4
  run of the integration tests

Charm publication
-----------------

Workflow: ``.github/workflows/publish_charm.yaml``

This workflow publishes the charm and its rock to Charmhub on every push to
``main``. It reuses ``canonical/charm-ci/.github/workflows/publish-artifacts.yml``,
pinned to the same commit as the integration tests.

Current behavior:

- finds the most recent successful integration-test run for the exact source
  tree being published, and downloads the charm and rock that run built and
  tested, so nothing untested is uploaded
- uploads the rock as the ``app-image`` resource and releases the charm to
  the channel declared in ``artifacts.yaml``, ``latest/edge``, for AMD64,
  the only architecture ``artifacts.yaml`` builds
- tags the commit with the published revision and creates a GitHub release
  for the run
- can be started by hand from the Actions tab to publish to another channel,
  for example to promote a tested revision to ``latest/stable``, or to
  validate without uploading

If the workflow reports that no successful integration-test run exists for
the tree, the merge commit was not tested yet, which happens when a branch
was squash-merged while behind ``main``. Wait for the push-triggered
integration-test run on ``main`` to pass, then re-run the publication.

Automatic doc checks
--------------------

Workflow: ``.github/workflows/automatic-doc-checks.yml``

This workflow runs when documentation-related files change, so unrelated code
changes do not consume documentation CI time. It has two intents: it runs the
documentation checks (build, spelling, style, inclusive language, and links),
and it detects documentation URLs removed by a pull request to ``main``, so
release-path links cannot break by accident.

Rock version in the documentation
---------------------------------

Workflow: ``.github/workflows/check_docs_rock_version.yaml``

``rockcraft pack`` names the rock after the ``version`` in
``app/rockcraft.yaml``, and the pages that build from source spell that file
name out, along with the image tags they push the rock under. No other
workflow runs those commands, so a version change that misses a page would go
unnoticed until a reader copies the command.

This workflow runs ``tests/docs/check_rock_version.py`` on pull requests
that change ``app/rockcraft.yaml``, a Markdown or RST file, the script, or
the workflow itself. The script reads every rock file name, image tag, and registry tag
check in the repository's Markdown and RST files, and fails if one names a
version other than the one in ``app/rockcraft.yaml``, listing each line to
update. A tag may add a suffix after a hyphen, such as ``<version>-1``.
Release notes are not checked, because they describe earlier versions.

To run the check locally, from the repository root:

.. code-block:: bash

   python3 tests/docs/check_rock_version.py

Documentation tests
-------------------

Workflow: ``.github/workflows/documentation-tests.yml``

This workflow executes the literal shell commands from the tutorial and the
how-to guides on a bare Ubuntu system whenever their content or their
deployment inputs change. It validates the complete environment setup, build,
deploy, integrate, configure, and verify flow using only the commands the
guides themselves contain.

The workflow file lives in this repository and reuses Canonical's shared
documentation test workflow,
``canonical/charm-ci/.github/workflows/doc-test.yml``, pinned to a specific
commit for reproducibility.

It runs on changes to the tutorial, the how-to guides, the Spread tasks, the
application source, the artifact recipes, the provisioning files, and the
workflow itself. It also runs every Saturday at 15:00 UTC on ``main``,
alongside the integration tests, so drift in the tools and images the guides
install is caught between documentation changes.

Each run extracts the commands directly from the RST with ``opcli tutorial
expand`` and executes the generated shell script through the ``docs-ci``
Spread backend, starting from a bare system: the guides' own commands install
the tools, enable MicroK8s, bootstrap Juju, and build the rock and charm from
source.

There are three tests. Each runs on its own bare machine and does not depend on
the others. The how-to guides assume an existing deployment, so each how-to
test first runs the tutorial to create the deployment, then runs each guide's
commands in the order the guide shows them. The first test runs the tutorial
alone; the second continues into the ingress, hostname, and observability
how-to guides; the third continues into the ingress and upgrade guides, where
it steps the deployment back one revision so that the upgrade has something to
do. Two sentinels control the boundaries: a page's clean-up commands, marked by
``# spread-teardown``, run only when that page is last in its chain, so the
tutorial test destroys what it created while the how-to tests keep their
deployments; and each ``# spread-session-break`` a guide emits starts a fresh
login shell, mirroring the reader logging out and back in.

Automatic and manual linkage
----------------------------

Command synchronization is content-aware, but workflow triggering is
path-based. Commands are extracted from the guides at test time, so editing an
executable code block changes the tested script without a duplicate test to
maintain. Moving a documentation file to a new path, however, requires
updating the Spread task inputs and the workflow's ``paths`` list by hand.
