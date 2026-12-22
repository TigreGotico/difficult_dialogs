# difficult_dialogs documentation
<!-- agent-hint
covers: the reading order of the docs
source: docs/
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/index.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: ../README.md
-->

difficult_dialogs holds a conversation around a fixed argument, so the claims come from the argument. The policies add fixed phrases and questions of their own.

```mermaid
flowchart LR
    A[Argument files or builder] --> B[Argument] --> C[Policy]
    U[User turn] --> C --> R[Reply]
```

An LLM policy wrapper and a webhook policy can send other text. See [LLM features](llm.md) and [Policies](POLICIES.md).

## Quickstart

```bash
uv pip install --prerelease=allow difficult-dialogs
```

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

Set `OVOS_DEFAULT_LOG_LEVEL=ERROR` to hide the deprecation warning of the solver plugin.

## Pages

| Page | What you get there |
| :--- | :--- |
| [Argument format](argument-format.md) | The files that make an argument |
| [Build and change arguments](builder.md) | The Python builder, save, diff and merge |
| [Sessions](sessions.md) | The dialog loop, saved state and transcripts |
| [Policies](POLICIES.md) | The reply rules of each policy, and custom policies |
| [Solvers](choice-solver.md) | How user text becomes yes, no or a choice |
| [Search, validate, export](library.md) | A library of arguments, quality checks and export formats |
| [Branches and graphs](GRAPHS.md) | Branches between premises, and graph output |
| [Command line](cli.md) | Each `did` command |
| [LLM features](llm.md) | Argument generation and reply rephrasing |
| [REST server and web demos](server.md) | The applications in `examples/` and `web_demo/` |

## Good and bad fits

The library fits guided conversations with approved content: a debate tutor, patient education, support answers, or an offline device. It does not fit open conversation, live information, or creative writing.
