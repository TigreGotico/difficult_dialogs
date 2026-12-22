# Search, validate, export
<!-- agent-hint
covers: the argument library, the validator and the export formats
source: difficult_dialogs/library.py, difficult_dialogs/validators.py, difficult_dialogs/export/
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/library.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: cli.md
-->

This page tells you how to search a folder of arguments, check their quality and export them. Run the example from a clone of the repository.

## Example

```python
import tempfile, pathlib
from difficult_dialogs import ArgumentLibrary, ArgumentValidator
from difficult_dialogs.export import export_to_json, import_from_json

library = ArgumentLibrary("examples/sample_arguments").scan()
print(len(library), library.categories())
print(library.search("vaccines", limit=1)[0].argument.name)

argument = library.get("free will exists")
result = ArgumentValidator().validate(argument)
print(result.passed, round(result.score, 2))

path = pathlib.Path(tempfile.mkdtemp()) / "argument.json"
export_to_json(argument, path)
print(import_from_json(path).name)
```

```text
31 ['education', 'health', 'philosophy', 'science', 'society', 'technology']
vaccines are safe and effective
True 0.85
free will exists
```

## Library

The library reads `root/category/argument/` or `root/argument/`. A directory is an argument when it has `intro.dialog`.

| Call | Result |
| :--- | :--- |
| `search(query, category=, limit=10)` | Ranked `SearchResult` objects, by BM25 |
| `by_category(name)`, `categories()` | Arguments of a category, category names |
| `get(name)` | The argument with that name, or `None` |
| `scan(reload=True)` | Read the folder again |
| `watch(callback)` | Read again on each file change. Needs the `watch` extra |

The search drops results without a positive BM25 score. A word that is in exactly half of the arguments scores zero. In a very small library, a search can return nothing.

## Validation

`ArgumentValidator().validate(argument)` returns `passed`, `score` and `issues`. The score starts at 1.0. Each critical issue takes 0.3, each error 0.15 and each warning 0.05. An argument fails with an error, a critical issue, or a score below 0.5. `get_quality_label(score)` names the score.

The checks cover the intro and conclusion, the number of premises and statements, sources, the question fields and the branches. The contradiction check compares letters, not words. For example, "small" contains "all". Read its warnings with care.

## Export

| Function | Output |
| :--- | :--- |
| `export_to_json`, `export_library_to_json` | JSON |
| `export_to_markdown` | A Markdown review document |
| `export_to_sqlite` | A SQLite database, returned as `LibraryDatabase`. Call `close()` |
| `export_to_csv`, `export_library_to_csv` | One row for each statement |

All are in `difficult_dialogs.export`. The CSV columns are `argument_name`, `category`, `premise_name`, `statement_text`, `support_count`, `source_count`, `has_choices`, `on_agree` and `on_disagree`.

---
[← Solvers](choice-solver.md) · [Home](index.md) · [Branches and graphs →](GRAPHS.md)
