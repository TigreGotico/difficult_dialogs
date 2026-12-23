# Branches and graphs
<!-- agent-hint
covers: branches between premises and graph output
source: difficult_dialogs/graph.py, difficult_dialogs/export/graph.py, difficult_dialogs/arguments.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/GRAPHS.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: argument-format.md, cli.md
-->

`on_agree`, `on_disagree` and choices turn a list of premises into a graph. This page shows how to draw it.

## Example

```python
from difficult_dialogs import ArgumentBuilder, to_mermaid

argument = (
    ArgumentBuilder("demo")
    .premise("claim").statement("Exercise helps.")
        .branch(on_agree="evidence", on_disagree="mechanism").done()
    .premise("mechanism").statement("It changes body chemistry.").done()
    .premise("evidence").statement("Studies report it.").done()
    .build()
)
print(to_mermaid(argument.to_graph()), end="")
```

```text
graph TD
    claim["claim\n(1 stmt)"]
    mechanism["mechanism\n(1 stmt)"]
    evidence["evidence\n(1 stmt)"]
    claim -->|"agree"| evidence
    claim -->|"disagree"| mechanism
```

## Next premise

After the statements of a premise, policies other than `multichoice` select the next one:

1. The `on_agree` or `on_disagree` target.
2. The target of a choice with that outcome.
3. The next premise in load order.
4. Any premise that the dialog has not used.

A cycle does not repeat a premise. A dialog can end before it uses every premise, for example when `knowitall` shows the sources.

In `multichoice`, a choice with a `-> target` jumps to that premise at once.

**Limit.** With `entry_point` set to a premise that has `on_agree`, the dialog does not mark that premise as used. It can then end early and skip other premises.

The validator reports a cycle as critical, and a missing target as an error.

## Draw the sample arguments

Run this from a clone to print one Mermaid graph for each sample argument:

```bash
for d in examples/sample_arguments/*/*; do did graph "$d"; done
```

`to_dot` and `to_graph_json` give Graphviz and JSON output. A graph with branches shows the branch edges only.

---
[← Search, validate, export](library.md) · [Home](index.md) · [Command line →](cli.md)
