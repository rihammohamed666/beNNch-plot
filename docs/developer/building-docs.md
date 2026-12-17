# Building the documentation

The documentation is written in [MyST Markdown](https://myst-parser.readthedocs.io/) and built with
[Sphinx](https://www.sphinx-doc.org/). Pages in reStructuredText (`.rst`) are supported as well, so both
formats can be mixed.

## Install the documentation dependencies

The `docs` extra installs Sphinx and all extensions used by the documentation. From the repository root:

```shell
pip install -e ".[docs]"
```

## Build the HTML pages

```shell
make -C docs html
```

The result is written to `docs/_build/html/index.html`. Run `make -C docs clean` to remove previous build
output, for example after changing the table of contents.

## Diagrams

Diagrams are written as PlantUML inside the pages, using the `uml` directive:

````markdown
```{uml}
Alice -> Bob : hello
```
````

They are rendered while the documentation is built; rendered images are not stored in the repository.
By default the local `plantuml` command is used, which requires Java, PlantUML and Graphviz (for the diagram
layout), for example on Debian/Ubuntu:

```shell
sudo apt install plantuml graphviz
```

Two environment variables change the renderer:

`PLANTUML`
: Command to run a local PlantUML, for example `PLANTUML="java -jar /opt/plantuml/plantuml.jar"`.

`PLANTUML_SERVER`
: URL of a PlantUML server. If set, diagrams are rendered by that server instead of locally, and no Java
  installation is needed. The script `docs/_ext/plantuml_server.py` handles the requests.

```shell
PLANTUML_SERVER=https://www.plantuml.com/plantuml make -C docs html
```

:::{warning}
With `PLANTUML_SERVER` the diagram sources are sent to that server. Use a self-hosted server if the
diagrams must not leave your network.
:::

## Continuous integration

The GitHub Actions workflow `.github/workflows/docs.yml` builds the documentation on pull requests, on pushes to
the `doc-plots` branch and on manual runs. It renders the diagrams with a pinned PlantUML release (set in
`PLANTUML_VERSION`) using Java and Graphviz on the runner, so no diagram source leaves the runner.

Sphinx warnings are shown in the log but do not fail the job, with one exception: if a diagram cannot be rendered,
the job fails. Each workflow run keeps two artifacts for 14 days:

`docs-html`
: The built HTML pages.

`sphinx-logs`
: The full build output (`build.log`) and the Sphinx warnings (`warnings.log`). It is uploaded even when the
  build fails.

### Publishing on GitHub Pages

Pushes to `doc-plots` and manual runs on `doc-plots` also publish the HTML pages on GitHub Pages, currently at
<https://terhorstd.github.io/bennch-plot/>. Pull request builds and manual runs on other branches are only built, never published. Publishing happens in a
separate `deploy` job, which is the only job with write access to Pages and runs no project code.

Publishing needs two settings in the GitHub repository, made once by a repository administrator:

1. *Settings → Pages → Build and deployment → Source*: select **GitHub Actions**.
2. *Settings → Environments → `github-pages` → Deployment branches and tags*: allow the `doc-plots` branch. The
   environment is created by GitHub; by default it only allows the default branch, and the `deploy` job fails
   for any other branch.

### When the repository owner or name changes

The workflow itself needs no change: the Pages address in `DOCS_BASE_URL` is derived from the repository owner
and name (`https://<owner>.github.io/<repository>/`), and Sphinx uses it as `html_baseurl` for canonical links.
After moving or renaming the repository:

- Repeat both repository settings from [Publishing on GitHub Pages](#publishing-on-github-pages) in the new repository;
  settings are not transferred with a fork, and the old site is not redirected.
- Update the address of the published pages in this section, and in any other place that links to it.
- If the pages are served from a custom domain, or the repository is named `<owner>.github.io` (served at the
  domain root), replace `DOCS_BASE_URL` in `.github/workflows/docs.yml` with the fixed address.
- To publish from another branch, change in `.github/workflows/docs.yml` the `branches:` under `on.push` and the
  `refs/heads/doc-plots` in the conditions of the `Upload pages artifact` step and the `deploy` job, and change the
  allowed deployment branches of the `github-pages` environment.

### When warnings should fail the build

By default only diagram errors fail the job; pages with other Sphinx warnings are still published. To make every
Sphinx warning fail the build, set in `.github/workflows/docs.yml`:

```yaml
env:
  SPHINX_FAIL_ON_WARNING: "true"
```

Sphinx then runs with `--fail-on-warning --keep-going`: it reports all warnings, then fails. A failed build is not
published, and the previously published pages stay online. Fix or suppress (`suppress_warnings` in
`docs/conf.py`) the existing warnings first, otherwise every run fails. To check locally before switching:

```shell
make -C docs html SPHINXOPTS="--fail-on-warning --keep-going"
```

## Reference pages

The {doc}`/reference/cli` and the {doc}`/reference/api` are generated from the source code with
[sphinx-click](https://sphinx-click.readthedocs.io/) and `sphinx.ext.autodoc`. Docstrings follow the
numpy convention. When adding a new module, add an `automodule` entry for it to `docs/reference/api.md`.
