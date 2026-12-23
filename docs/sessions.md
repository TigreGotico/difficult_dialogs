# Sessions
<!-- agent-hint
covers: the dialog loop, progress, saved state and transcripts
source: difficult_dialogs/policy.py, difficult_dialogs/export/transcript.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/sessions.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: POLICIES.md
-->

A policy object holds one dialog with one user. This page tells you how to run it, save it and read its transcript.

## Example

```python
from difficult_dialogs import ArgumentBuilder, get_policy, export_transcript_to_json

argument = (
    ArgumentBuilder("tea").intro("Tea?").conclusion("Bye.")
    .premise("p").statement("Tea is warm.").done()
    .build()
)
policy = get_policy("knowitall", argument)
policy.start()
policy.respond("yes")
saved = policy.state.to_dict()

resumed = get_policy("knowitall", argument)
resumed.restore_state(saved)
print(resumed.respond("yes"), resumed.state.finished, resumed.progress())
print([turn["role"] for turn in export_transcript_to_json(resumed)])
```

```text
Bye. True (1, 1)
['bot', 'user', 'bot', 'user', 'bot']
```

## The loop

1. Make a policy: `KnowItAllPolicy(argument)` or `get_policy(name, argument)`.
2. Call `start()`. It returns the opening text. Make a new object for each dialog, because `maieutic`, `MultiArgumentPolicy` and `LLMEnhancedPolicy` do not reset fully.
3. Call `respond(text)` for each user turn. It records the turn and returns the reply.
4. Stop when `state.finished` is true, or after a limit of turns that you set. `debater` and `minimalist` never set it, and five other policies do not set it when the user always disagrees. See [Policies that do not finish](POLICIES.md#policies-that-do-not-finish). At the limit, call `end()`.

`handle_input(text)` gives a reply without the transcript entries that `respond` adds. `end()` marks the dialog as finished and returns the conclusion.

Two other forms exist:

- `run_sync()` is a generator. Call `next()` for the opening text, then `send(text)` for each turn.
- `stream(queue)` is an async generator that reads user turns from an `asyncio.Queue`. When the dialog ends, it yields the conclusion two times.

## Saved state

`save_state(path)` writes a JSON file and `load_state(path)` reads it. For a database, use `state.to_dict()` and `restore_state()`. Load the same argument before you restore. The state does not hold the argument, or the private counters of a policy. `MultiArgumentPolicy` and `LLMEnhancedPolicy` keep the dialog progress in an inner policy, so their saved state cannot resume a dialog.

## Transcript

`export_transcript_to_json(policy)` returns a list of turns. `export_transcript_to_markdown(policy, title=...)` returns Markdown text. Both accept a path to write. `MultiArgumentPolicy` and `LLMEnhancedPolicy` record a user turn two times when you call `respond()`.

---
[← Build and change arguments](builder.md) · [Home](index.md) · [Policies →](POLICIES.md)
