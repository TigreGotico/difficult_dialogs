# Policies
<!-- agent-hint
covers: the reply rules of each policy, and custom or plugin policies
source: difficult_dialogs/policy.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/POLICIES.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: sessions.md, choice-solver.md
-->

A policy decides the reply to each user turn. The argument content is the same for all policies.

## Example

```python
from difficult_dialogs import ArgumentBuilder, get_policy

argument = (
    ArgumentBuilder("tea").intro("Tea?").conclusion("Bye.")
    .premise("p").statement("Tea is warm.").support("The cup is hot.").done()
    .build()
)
for name in ["knowitall", "silent", "teacher"]:
    policy = get_policy(name, argument)
    policy.start()
    policy.respond("yes")  # the reply is the statement
    print(name, "->", policy.respond("no").strip().splitlines()[0])
```

```text
knowitall -> The cup is hot.
silent -> Bye.
teacher -> Let me rephrase that more clearly.
```

## Built-in policies

| Name | Reply to agreement | Reply to disagreement |
| :--- | :--- | :--- |
| `knowitall` | Next statement | Support line. Then the sources and the conclusion, or the next statement without sources |
| `silent` | Next statement | Next statement |
| `socratic` | Next statement | A question. An unclear turn also gets a question |
| `debate` | Next statement | Support line with a challenge. With no support, it holds its position once or moves on |
| `exploratory` | Next statement | A neutral remark with support or sources |
| `maieutic` | Next statement | A question. It opens with a question, not with the intro |
| `skeptic` | A challenge. It marks the next statement as spoken and does not show it | A counter phrase and the next statement |
| `teacher` | Next statement as a summary | "Let me clarify" and the statement |
| `debater` | A defence phrase. It does not move on | Next statement |
| `minimalist` | A short word. It does not move on | A short form of the next statement |
| `adaptive` | As `knowitall` | As `knowitall`. After 3 disagreements in a row, as `exploratory` |
| `cooperative` | Next statement | An acknowledgement and the next statement |
| `multichoice` | Follows the choice | Follows the choice |

Notes:

- `debater` treats a turn of more than 10 characters as a counter-argument and moves on. It treats a short turn as yes or no.
- **A dialog can have no end.** See [Policies that do not finish](#policies-that-do-not-finish).
- `teacher` answers a turn with `?` with the next statement and does not mark it as spoken.
- `multichoice` shows the choices of a premise. For a premise without choices, disagreement gives a support line or the next statement. It shows no sources and adds no question.
- `maieutic` does not reset its state on a second `start()`. Make a new object.
- Several policies pick a phrase at random.

## Policies that do not finish

A loop that waits for `state.finished` can run for ever. It depends on the policy and on the user:

| Policy | It does not finish when the user |
| :--- | :--- |
| `debater`, `minimalist` | says anything: they never set `state.finished` |
| `socratic` | always disagrees, or always gives unclear replies or questions |
| `maieutic` | always disagrees |
| `teacher` | always disagrees, or always asks a question with `?` |
| `skeptic` | always gives unclear replies or questions |
| `exploratory`, `adaptive` | always disagrees, and the premise has sources |

Set a limit of turns in your loop, and call `end()` at the limit.

## Pick a policy

| Purpose | Policy |
| :--- | :--- |
| Persuade with support and sources | `knowitall` |
| Present without a dialog | `silent` |
| Practise critical thinking | `socratic`, `maieutic` |
| Practise a debate | `debate`, `debater`, `skeptic` |
| Discuss a controversial topic in a neutral tone | `exploratory`, `cooperative` |
| Explain a topic | `teacher` |

## Constructor policies

`get_policy` also passes keyword arguments, such as `lang="pt-PT"`.

- `AdaptivePolicy(argument, initial_policy=, fallback_policy=, switch_threshold=3)` takes policy classes. `set_policy(instance)` changes the active policy during a dialog.
- `MultiArgumentPolicy([(first, "silent"), (second, "knowitall")])` runs arguments in sequence. It also takes a list of arguments.
- `WebhookPolicy(argument, webhook_url, fallback_policy=, timeout=10.0)` posts each turn to your endpoint. It sends `argument`, `user_input`, `current_premise` and `transcript`, and reads `{"response": "..."}`. If the request fails, the fallback policy replies. It is not in the name registry.
- `LLMEnhancedPolicy` rephrases another policy. See [LLM features](llm.md).

## Custom policy

Subclass `BasePolicy` and write `handle_input`. It gets the user text and returns the reply. This policy waits for a confirmation before each statement:

```python
from difficult_dialogs import ArgumentBuilder
from difficult_dialogs.policy import BasePolicy

class ConfirmPolicy(BasePolicy):
    def handle_input(self, user_input):
        if user_input.strip().lower() not in ("yes", "y", "ok"):
            return "Please confirm before we continue."
        result = self._get_next_statement()
        if result is None:
            self.state.finished = True
            return str(self.argument.conclusion)
        premise, statement = result
        return f"{statement} Continue?"

argument = (
    ArgumentBuilder("tea").intro("Tea?").conclusion("Bye.")
    .premise("p").statement("Tea is warm.").done()
    .build()
)
policy = ConfirmPolicy(argument)
print(policy.start())
for text in ["what?", "yes", "ok"]:
    print(policy.respond(text))
print(policy.state.finished)
```

```text
Tea?
Please confirm before we continue.
Tea is warm. Continue?
Bye.
True
```

Set `state.finished` yourself, as in the example. No other code sets it, except `end()`. These methods help:

| Method | Result |
| :--- | :--- |
| `_get_next_statement()` | `(premise, text)` or `None`, and marks it as spoken |
| `_peek_next_statement()` | A next statement, without the mark. It ignores the branches of the graph, so with `on_agree` or `on_disagree` it can differ from `_get_next_statement()` |
| `_get_support()` | One unused support line, or `None` |
| `_get_sources()` | The sources of the current premise |
| `_check_five_w(text)` | An answer for a question word, or `None` |

A package can add a policy to `POLICY_REGISTRY` with an entry point. `did debate` does not offer plugin policies.

```toml
[project.entry-points."difficult_dialogs.policies"]
my_policy = "my_package.policy:MyPolicy"
```

---
[← Sessions](sessions.md) · [Home](index.md) · [Solvers →](choice-solver.md)
