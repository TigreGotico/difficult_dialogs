# AGENTS.md

difficult_dialogs runs structured arguments as turn-by-turn dialogs.

## Map

- `difficult_dialogs/`: the package. `arguments.py` and `premises.py` hold the model and file format. `policy.py` holds the policies and `POLICY_REGISTRY`. `yesno.py` and `choices.py` load solver plugins. `cli.py` is `did`. `export/` and `llm/` are subpackages.
- `examples/`: sample arguments, the REST server demo and scripts.
- `web_demo/`: the Streamlit demo.
- `test/`: pytest suite.
- `docs/`: start at [docs/index.md](docs/index.md).

## Setup and tests

```bash
uv venv
uv pip install --prerelease=allow -e ".[dev]"
pytest test/test_policy.py   # run the files that your change touches
ruff check difficult_dialogs
```

CI runs the full suite on Python 3.11 to 3.14.

## Rules

- Pull requests target `dev`. Do not edit `difficult_dialogs/version.py` or `CHANGELOG.md`.
- `test/test_sample_arguments.py` checks each sample argument: at least 2 premises with statements, and no empty file.
- The test checks loaded premises only, so it does not find a directory without a premise file.
- The same test needs at least 30 sample arguments and at least 5 in each category.
- Docs code blocks that have a `text` output block are checked by the `verify` command in the page comment. Run it from the repository root after a change.
