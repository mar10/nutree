# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.
User-facing docs: <https://nutree.readthedocs.io/>.

## What this is

`nutree` is a pure-Python library to organize and query arbitrary Python objects
as a tree — with clones, diffing, serialization, and graph export.

- Python `>=3.10` (CI tests 3.10 – 3.15).
- Only runtime dependency: `typing_extensions`.
- Optional extras: `graph` (pydot, rdflib, graphviz), `random` (fabulist).
- Fully type annotated; ships `py.typed`.

## Setup and commands

The project uses [uv](https://docs.astral.sh/uv/) and tox (with `tox-uv`).

```sh
uv sync                                         # create .venv with dev dependencies

uv run pytest                                   # all tests (coverage enabled via pyproject addopts)
uv run pytest tests/test_core.py -k test_name   # a single test
uv run pytest -k test_bench --benchmarks        # slow benchmarks (skipped unless --benchmarks)

uv run ruff check nutree tests docs/jupyter     # lint      (= tox -e lint)
uv run ruff format nutree tests docs/jupyter    # format    (= tox -e format)
uv run ty check                                 # type check (= tox -e ty)

tox                                             # full matrix: lint, ty, py310..py315, coverage
tox -e py312 -- -k test_core                    # one interpreter, selected tests
tox -e docs                                     # build Sphinx docs to docs/sphinx-build/
```

Graph-export tests need the Graphviz `dot` binary on `PATH`.

## Layout

| Path | Contents |
| --- | --- |
| `nutree/node.py` | `Node` — wraps a `data` object; navigation, mutation, traversal |
| `nutree/tree.py` | `Tree` (container, lookup, (de)serialization, export entry points), `_SystemRootNode` |
| `nutree/typed_tree.py` | `TypedTree` / `TypedNode` (edges carry a `kind`), `ANY_KIND` |
| `nutree/common.py` | Exceptions, `IterMethod`, traversal control (`SkipBranch`, `SelectBranch`, `StopTraversal`), `DictWrapper`, type aliases, stream helpers |
| `nutree/diff.py` | `diff_tree()`, `DiffClassification` |
| `nutree/dot.py`, `mermaid.py`, `rdf.py` | Export to DOT/Graphviz, Mermaid, RDF |
| `nutree/fs.py` | `load_tree_from_fs()` |
| `nutree/tree_generator.py` | `build_random_tree()` and randomizers |
| `nutree/__init__.py` | Public API = `__all__`; version detection |
| `tests/` | pytest suite; `tests/fixture.py` holds shared helpers |
| `docs/sphinx/` | Sphinx sources (`ug_*.rst` = user guide, `rg_modules.rst` = API ref) |
| `docs/sphinx/llms.txt` | API summary for LLMs, published at the docs root |
| `docs/jupyter/` | `take_the_tour.ipynb` (rendered into the docs) |

## Key concepts and pitfalls

- A `Node` wraps arbitrary `data`. Nodes are looked up by `data_id`
  (default: `hash(data)`, customizable via `Tree(calc_data_id=...)`).
- The same data object may appear multiple times in a tree ("clones");
  `tree[x]` raises `AmbiguousMatchError` if there is more than one match.
- Every tree has a hidden system root; top-level nodes are its children.
- `Tree(check_dag=True)` (default) prevents duplicate data under the same parent and cycles.
- Nodes are always truthy, even without children; `len(node)` counts direct children,
  `len(tree)` counts all nodes.
- `Tree.find()` is deprecated — use `find_first()` / `find_all()`.
- Missing or wrongly typed parameters raise `TypeError` (not `ValueError`).
- `TypedTree` mirrors the `Tree` API with an extra `kind` argument; keep both in sync
  when changing shared behavior.

## Conventions

- New modules start with the copyright/license header (copy it from `nutree/tree.py`)
  and `from __future__ import annotations`. Annotate all new code; `ty` must pass.
- Ruff rules `B, E, F, G, I, T, UP` (see `pyproject.toml`): no `print()` in library code.
- Tests: reuse helpers from `tests/fixture.py` (`create_tree_simple()`,
  `create_tree_objects()`, `create_typed_tree_*()`, `check_content()`,
  `trees_equal()`, `WritableTempFile`, sample classes `Person` / `Department`).
  Coverage must stay `>= 95%` (`tox -e coverage`).
- User-visible changes get an entry under the unreleased section of `CHANGELOG.md`;
  prefix breaking changes with `BREAKING:` and deprecations with `DEPRECATE:`.
- When behavior or API changes, update the matching `docs/sphinx/ug_*.rst` page
  and `docs/sphinx/llms.txt`.

## Before finishing a change

- Run `uv run ruff format nutree tests docs/jupyter`,
  `uv run ruff check nutree tests docs/jupyter`, and `uv run pytest`.
- Prefer `uv run ...` over a bare `python` / `pytest` so the project venv is used.

## Don'ts

- Don't edit `[project].version` or `.github/workflows/release.yml` unless asked;
  releases are tag-driven (see `docs/sphinx/development.rst`).
- Don't commit generated output: `build/`, `dist/`, `docs/sphinx-build/`, `tests/temp/`.
