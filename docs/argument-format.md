# Argument format
<!-- agent-hint
covers: the directory layout and file types of an argument
source: difficult_dialogs/arguments.py, difficult_dialogs/premises.py, difficult_dialogs/choices.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/argument-format.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: builder.md
-->

An argument is a directory of text files. The library reads and writes them with the encoding of the system locale. Use a UTF-8 locale for text outside ASCII. This page lists each file and how the library reads it.

## Example

```python
import pathlib, tempfile
from difficult_dialogs import Argument

root = pathlib.Path(tempfile.mkdtemp()) / "tea_is_good"
premise = root / "warmth"
premise.mkdir(parents=True)
(root / "intro.dialog").write_text("Let's talk about tea.\n")
(root / "conclusion.conclusion").write_text("Enjoy your cup.\n")
(premise / "warmth.premise").write_text("Tea warms you.\nTea is calm.\n")
(premise / "warmth.why").write_text("The water is hot.\n")

argument = Argument.from_directory(root)
print(argument.name)
print(argument.intro)
print([s.text for s in argument.get_premise("warmth").statements])
```

```text
tea is good
Let's talk about tea.
['Tea warms you.', 'Tea is calm.']
```

## Layout

```
argument_name/
├── intro.dialog              # opening text
├── conclusion.conclusion     # closing text
└── premise_name/             # one directory for each premise
    ├── premise_name.premise  # statements, one per line
    ├── premise_name.support  # replies to disagreement
    ├── premise_name.source   # citations or URLs
    ├── premise_name.what     # also .why .how .when .where .who
    ├── premise_name.choices  # multiple-choice options
    ├── premise_name.on_agree        # name of the next premise
    ├── premise_name.on_disagree     # name of the next premise
    └── premise_name.translations.json
```

- The argument name is the directory name, with a space for each underscore.
- The premise name is the name of its directory.
- The loader selects the field from the file extension. Give the files the directory name, as `save()` does.
- `intro.dialog` and `conclusion.conclusion` are read as one text each.
- In the other text files, each non-empty line is one entry.
- A premise without a `.premise` line is not loaded.

**Premise order.** The loader takes the premise directories in the order that the file system returns. That order is not always alphabetical. To keep one order for agreement and disagreement, link each premise with both `on_agree` and `on_disagree`. Start the chain at the first premise in load order, or see the limit of `entry_point` in [Branches and graphs](GRAPHS.md).

## Questions about a premise

The `what`, `why`, `how`, `when`, `where` and `who` files hold answers. Most policies answer with one of these lines when the user text contains the word. The match is on letters, not on whole words. For example, "show me" contains "how".

## Choices

`MultiChoicePolicy` uses the `.choices` file. Each line has this form: `LABEL) text [outcome] -> premise_name`.

```
A) I agree completely -> economic_angle
B) I agree with doubts
C) I disagree [disagree]
D) I need more context [clarify]
```

The outcomes are `agree`, `disagree`, `clarify` and `skip`. Without an outcome, the label sets it: A and B mean agree, C means disagree, D means clarify, E means skip. Other labels mean agree. A missing label gets the next letter. Lines that start with `#` are comments.

## Translations

A file named `<premise_name>.translations.json` holds text for more languages:

```json
{"es-ES": {"statements": ["El té calienta."], "why": ["El agua está caliente."]}}
```

`Premise.get_statements("es-ES")` returns the `statements` list of that language. A file such as `warmth.es-ES.why` adds translated lines for one field. It stores them under the extension name. Thus `warmth.es-ES.premise` does not change the result of `get_statements`. The policies speak the default statements only. `save()` does not write translations.

---
[Home](index.md) · [Build and change arguments →](builder.md)
