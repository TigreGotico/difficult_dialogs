# Command line
<!-- agent-hint
covers: the did commands and their options
source: difficult_dialogs/cli.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/cli.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: library.md, server.md
-->

The package installs `did`, also named `difficult-dialogs`. Run `did <command> --help` for its options. The paths below are in a clone of the repository.

## Example

```bash
d=$(mktemp -d)/tea
mkdir -p $d/warmth
echo "Tea?" > $d/intro.dialog
echo "Bye." > $d/conclusion.conclusion
echo "Tea is warm." > $d/warmth/warmth.premise
did graph $d
did score examples/i_think_therefore_i_am
did stats examples/sample_arguments/science
```

```text
graph TD
    warmth["warmth\n(1 stmt)"]
✅ i think therefore i am: 100%  [EXCELLENT]
Arguments:    5
Premises:     10
Statements:   59
Edges:        0 (explicit)
Max depth:    2
Branching:    0.0 edges/premise
Choices:      0 premises with choices
Languages:    0
```

## Commands

| Command | Effect |
| :--- | :--- |
| `debate DIR` | Run a dialog. `quit`, `exit` or `q` ends it |
| `new [-o DIR]` | Ask for the parts of an argument and save it |
| `validate PATH [-v]` | Check each argument below a path. Exit 1 on a failure |
| `score DIR` | One-line score. Exit 2 on a failure |
| `list [PATH]` | List arguments. Default `./examples/sample_arguments` |
| `stats PATH` | Count premises, statements, edges, choices and languages |
| `graph DIR [-f mermaid\|dot\|json] [-o FILE]` | Print the premise graph |
| `diff A B` | Compare two arguments. Exit 0 also when they differ |
| `export DIR FILE [-f json\|sqlite\|db\|csv]` | Export a library. `--no-validation`, `--stats` |
| `replay FILE` | Print a JSON transcript or a saved state |
| `solvers` | List the solver plugins |
| `generate TOPIC...` | Write arguments with an LLM. See [LLM features](llm.md) |
| `serve [--host] [--port]` | Start the example server. See [server](server.md) |

## `debate` options

| Option | Effect |
| :--- | :--- |
| `-p NAME` | Policy, default `knowitall`. All names in [Policies](POLICIES.md) except `multichoice` |
| `--input-file FILE` | Take user turns from a file |
| `--save-transcript FILE` | Write a Markdown transcript |
| `--watch` | Report file changes |

## Limits

- `did new` saves the intro and the conclusion only. It does not save the premises. Use the files or the [builder](builder.md).
- `did debate` prints the conclusion two times at the end.
- When the lines of `--input-file` end before the dialog, `did` reads from the keyboard.
- `replay` does not read the Markdown of `--save-transcript`. Give it the output of `export_transcript_to_json`.
- `--watch` reads the files again, but the running dialog keeps the first version.
- `validate` counts an excellent argument also as good and fair.

---
[← Branches and graphs](GRAPHS.md) · [Home](index.md) · [LLM features →](llm.md)
