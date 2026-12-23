# Build and change arguments
<!-- agent-hint
covers: the builder API, load, save, diff and merge
source: difficult_dialogs/builder.py, difficult_dialogs/arguments.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/builder.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: argument-format.md
-->

This page tells you how to make an argument in Python, and how to compare and combine arguments.

## Example

```python
import tempfile
from difficult_dialogs import Argument, ArgumentBuilder

old = (
    ArgumentBuilder("climate")
    .intro("Let's discuss climate.")
    .conclusion("We must act.")
    .premise("cause")
        .statement("People cause warming.")
        .why("CO2 traps heat.")
        .done()
    .build()
)
folder = tempfile.mkdtemp()
old.save(folder)

new = Argument.from_directory(folder)
new.get_premise("cause").add_statement("The effect is measured.")
print(old.diff(new)["modified_premises"])

cost = ArgumentBuilder("cost").premise("cost").statement("Delay costs money.").done().build()
print(Argument.merge(old, cost, name="both").premise_names)
```

```text
{'cause': {'added_statements': ['The effect is measured.'], 'removed_statements': []}}
['cause', 'cost']
```

## Builder methods

| `ArgumentBuilder` | Effect |
| :--- | :--- |
| `intro(text)`, `conclusion(text)` | Set the opening and closing text |
| `entry_point(name)` | Set the first premise |
| `premise(name)` | Start a premise, returns a `PremiseBuilder` |
| `add_premise(premise)` | Add a `Premise` object |
| `build()` | Return the `Argument` |

| `PremiseBuilder` | Effect |
| :--- | :--- |
| `statement`, `support`, `source` | Add a line to the field |
| `what`, `why`, `how`, `when`, `where`, `who` | Add an answer |
| `description(text)` | Set the label of the premise |
| `on_agree`, `on_disagree`, `branch(on_agree=, on_disagree=)` | Set the next premise |
| `choice(text, outcome, next_premise, label)` | Add a choice |
| `done()` | Register the premise and return to the argument builder |
| `build()` | Register the premise and return the `Premise` |

A premise is registered only by `done()` or `build()`. The builder keeps the first premise of each name.

## Load and save

`Argument.from_directory(path)` loads a directory. `argument.save(path)` writes one. Without a path, `save()` writes to the directory that the argument came from. `save()` does not write `entry_point`, translations or premise descriptions. It also drops a non-default outcome of a choice that has a target.

`argument.to_dict()` and `Argument.from_dict(data)` convert to and from a dict.

## Diff and merge

`a.diff(b)` returns the keys `meta`, `added_premises`, `removed_premises` and `modified_premises`. The last one compares statements only.

`Argument.merge(a, b, ...)` takes two or more arguments. `on_conflict` is `keep_first` (default), `keep_last` or `error`.

## Truth values

A `Premise` is true when all its statements are agreed, and an `Argument` when all its premises are true. `Statement.agree()` and `disagree()` set the value. The policies do not change it. They keep agreement in `state.user_agrees`.

## Errors

`load()` raises `ArgumentLoadError` for a path that is not a directory. `save()` raises `ArgumentSaveError` without a path. Both come from `difficult_dialogs.exceptions` and derive from `DifficultDialogsError`.

---
[← Argument format](argument-format.md) · [Home](index.md) · [Sessions →](sessions.md)
