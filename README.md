# difficult_dialogs
<!-- agent-hint
covers: what the library does, install and first dialog
source: difficult_dialogs/__init__.py, difficult_dialogs/policy.py, pyproject.toml
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('README.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: docs/index.md
-->

difficult_dialogs runs a structured argument as a turn-by-turn dialog. You write the argument as plain-text files or in Python. A policy decides what the bot says after each user turn. The dialog needs no LLM. An LLM can write the argument files for you, or rephrase the replies.

## Install

Use Python 3.11 or later. The `--prerelease=allow` flag selects the alpha releases that these docs describe.

```bash
uv pip install --prerelease=allow difficult-dialogs
uv pip install --prerelease=allow "difficult-dialogs[server]"  # FastAPI and uvicorn
```

## Quickstart

```python
from difficult_dialogs import ArgumentBuilder, KnowItAllPolicy

argument = (
    ArgumentBuilder("exercise")
    .intro("Let's talk about exercise.")
    .conclusion("Thank you for the talk.")
    .premise("mood")
        .statement("Regular exercise improves mood.")
        .support("A short walk is enough to start.")
        .done()
    .build()
)

policy = KnowItAllPolicy(argument)
print(policy.start())
for turn in ["yes", "no", "yes"]:
    print(">", turn)
    print(policy.respond(turn).strip())
```

```text
Let's talk about exercise.
> yes
Regular exercise improves mood.
Do you agree? (yes/no)
> no
A short walk is enough to start.
Do you agree now? (yes/no)
> yes
Thank you for the talk.
```

The solver plugin also prints a deprecation warning. Set `OVOS_DEFAULT_LOG_LEVEL=ERROR` to hide it. The output above has that setting.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order |
| [Argument format](docs/argument-format.md) | The files of an argument |
| [Build and change arguments](docs/builder.md) | The Python builder, save, diff and merge |
| [Sessions](docs/sessions.md) | Run, save and restore a dialog |
| [Policies](docs/POLICIES.md) | What each policy does |
| [Solvers](docs/choice-solver.md) | Yes/no and multiple-choice matching |
| [Search, validate, export](docs/library.md) | Work with many arguments |
| [Branches and graphs](docs/GRAPHS.md) | Non-linear arguments |
| [Command line](docs/cli.md) | The `did` command |
| [LLM features](docs/llm.md) | Generate and rephrase |
| [REST server and web demos](docs/server.md) | The example applications |

## Related projects

- [emotion-algebra](https://github.com/TigreGotico/emotion-algebra): data about human emotions.
- [py-argmining](https://github.com/TigreGotico/py-argmining): argument mining tools.

## License

Apache-2.0. See [LICENSE](LICENSE).
