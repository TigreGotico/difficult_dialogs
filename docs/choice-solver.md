# Solvers
<!-- agent-hint
covers: how user text becomes yes, no or a choice
source: difficult_dialogs/yesno.py, difficult_dialogs/choices.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/choice-solver.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: POLICIES.md
-->

Policies use one solver for yes or no, and one solver for multiple choice. This page tells you how to change them.

## Example

```python
from difficult_dialogs import parse_choices_file, parse_choice, parse_yes_no, set_solver

options = parse_choices_file("A) I agree\nB) I disagree [disagree]")
print(parse_choice("2", options).label)

class Spanish:
    def match_yes_or_no(self, text, lang):
        words = text.lower().split()
        return True if "sí" in words else False if "no" in words else None

set_solver(Spanish())
print(parse_yes_no("sí", "es-ES"), parse_yes_no("quizás", "es-ES"))
```

```text
B
True None
```

## Log messages

The solver plugins print deprecation warnings to standard output. Set `OVOS_DEFAULT_LOG_LEVEL=ERROR` to hide them. The outputs in these docs have that setting.

## Yes or no

`parse_yes_no(text, lang)` returns `True`, `False` or `None`. It uses a plugin from the `opm.agents.yesno` entry-point group. The default is `ovos-yes-no-plugin`, which the package installs. Without a plugin, the call raises `RuntimeError`.

- `set_solver(object)` takes an object with `match_yes_or_no(text, lang)`.
- `configure("plugin-name")` selects a plugin.
- `list_solvers()` returns the installed plugins.

Give a policy the user language with `lang=`. The default is `en-US`. An unclear turn counts as agreement for some policies.

## Multiple choice

`parse_choice(text, options, lang)` tries these matches in order:

1. The label.
2. The label and then a space or punctuation.
3. The number of the option, from 1.
4. The start of the option text, with 3 characters or more.
5. The `opm.solver.multiple_choice` plugin.

The package installs `ovos-solver-bm25-plugin`, so step 5 is active. That plugin can return an option for text that matches none. For example, unrelated text can select an option.

To change the matcher, use `difficult_dialogs.choices.set_solver(object)` or `configure_choice_solver("plugin-name")`. You can also give one policy its own matcher: `MultiChoicePolicy(argument, choice_solver=object)`. The object has `match_choice(text, options, lang)` and returns a `ChoiceOption` or `None`.

---
[← Policies](POLICIES.md) · [Home](index.md) · [Search, validate, export →](library.md)
