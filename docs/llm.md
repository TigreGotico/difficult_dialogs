# LLM features
<!-- agent-hint
covers: argument generation and reply rephrasing with an LLM server
source: difficult_dialogs/llm/, difficult_dialogs/policy.py:LLMEnhancedPolicy
generated: no
verify: python3 -c "import ast,os,re,subprocess,sys;t=open('docs/llm.md').read();[exec(compile(ast.Module([n for n in ast.parse(c).body if isinstance(n,(ast.Import,ast.ImportFrom))],[]),'llm.md','exec')) for c in re.findall(r'\x60{3}python\n(.*?)\x60{3}',t,re.S)];p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',t,re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: cli.md
-->

An LLM server is needed only for this page. It can write an argument one time, or rephrase replies during a dialog.

## Example

When the server does not answer, the dialog keeps the original text. This example uses a closed port.

```python
from difficult_dialogs import ArgumentBuilder, KnowItAllPolicy, LLMEnhancedPolicy, LLMEnhancer

argument = (
    ArgumentBuilder("tea").intro("Tea?").conclusion("Bye.")
    .premise("p").statement("Tea is warm.").done()
    .build()
)
policy = LLMEnhancedPolicy(
    argument, KnowItAllPolicy(argument), LLMEnhancer("http://127.0.0.1:9"), style="friendly"
)
print(policy.start())
```

```text
Tea?
```

## Server

The client calls `<server>/v1/chat/completions`. Give the URL without `/v1`. It sends no API key. It works with a local server such as llama.cpp (`./llama-server -m model.gguf --port 8000`) or Ollama (`ollama serve`, port 11434).

## Generate

```python
from difficult_dialogs import ArgumentGenerator

generator = ArgumentGenerator("http://localhost:8000", model="my-model", timeout=300)
argument = generator.generate("Solar energy is cost effective", stance="pro", depth=1)
argument.save("arguments/solar")
```

Or use `did generate "Solar energy is cost effective" -s http://localhost:8000 -o arguments`.

- The prompt asks for `2 ** depth` premises. The default depth is 2 in Python and 1 in `did generate`.
- `include_counterarguments` writes support lines. It is on in Python. In `did generate` it needs `--counter`.
- `include_sources` asks for URLs. `--no-sources` stops it.
- `language` goes into the prompt.
- `did generate` also saves `argument.json` in each argument folder.
- `did generate` also takes `--stance`, `--force`, `--validate` and `--timeout` (default 120 seconds).

Read each generated argument before you use it. A model can invent a claim or a URL.

## Rephrase

`LLMEnhancer(url, model).rephrase(text, style=)` takes `conversational`, `formal`, `friendly` or `academic`. It keeps the original text on an error, or when the new text shares few words with it. It caches results. `LLMEnhancer` also has `explain()` and `summarize_exchange()`. `LLMClient` has `generate()`, `generate_json()` and `health_check()`.

---
[← Command line](cli.md) · [Home](index.md) · [REST server and web demos →](server.md)
