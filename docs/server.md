# REST server and web demos
<!-- agent-hint
covers: the example server and the Streamlit demos
source: examples/server.py, web_demo/app.py, examples/streamlit_demo.py
generated: no
verify: python3 -c "import os,re,subprocess,sys;p=re.findall(r'\x60{3}(python|bash)\n((?:(?!\x60{3}).)*?)\x60{3}\n\n\x60{3}text\n(.*?)\x60{3}',open('docs/server.md').read(),re.S);e=dict(os.environ,OVOS_DEFAULT_LOG_LEVEL='ERROR');sys.exit(not p or any(subprocess.run([sys.executable if l=='python' else 'bash','-c',c],capture_output=True,text=True,env=e).stdout!=o for l,c,o in p))"
see: cli.md
-->

`examples/server.py` shows one way to put a policy behind HTTP. It is a demo, not part of the installed package. This page needs a clone.

## Example

This example calls the application in the same process. It needs the `server` extra and `httpx<1`.

```python
import sys
sys.path.insert(0, "examples")
from fastapi.testclient import TestClient
from server import app

client = TestClient(app)
body = {"argument_path": "examples/i_think_therefore_i_am", "policy": "knowitall"}
created = client.post("/sessions", json=body)
session = created.json()["session_id"]
reply = client.post(f"/sessions/{session}/chat", json={"message": "yes"})
print(created.status_code, reply.json()["finished"])
print(client.delete(f"/sessions/{session}").status_code)
```

```text
201 False
204
```

## Run

```bash
uv pip install --prerelease=allow -e ".[server]"
did serve --host 127.0.0.1 --port 8080
```

| Endpoint | Effect |
| :--- | :--- |
| `POST /sessions` | Start: `argument_path`, `policy` |
| `POST /sessions/{id}/chat` | Send `message` |
| `GET /sessions/{id}` | Transcript and progress |
| `GET`, `PUT /sessions/{id}/state` | Read or restore the state |
| `DELETE /sessions/{id}` | Remove the session |
| `GET /arguments?args_dir=` | List arguments below a folder |
| `WebSocket /sessions/{id}/ws` | A dialog of [text messages](#websocket) |

### WebSocket

1. Create the session with `POST /sessions`, then connect. For an unknown session, the server refuses the connection with HTTP 403.
2. The server sends the intro first.
3. Send each user turn as plain text. The server sends one reply for each turn.
4. The server ends the connection after the reply with `finished` set to `true`.

Each message from the server is JSON text with four fields:

```python
import json, sys
sys.path.insert(0, "examples")
from fastapi.testclient import TestClient
from server import app

client = TestClient(app)
body = {"argument_path": "examples/i_think_therefore_i_am", "policy": "knowitall"}
session = client.post("/sessions", json=body).json()["session_id"]
with client.websocket_connect(f"/sessions/{session}/ws") as socket:
    intro = json.loads(socket.receive_text())
    socket.send_text("yes")
    reply = json.loads(socket.receive_text())
print(sorted(intro))
print(intro["finished"], intro["progress_covered"], reply["progress_covered"])
```

```text
['finished', 'progress_covered', 'progress_total', 'response']
False 0 1
```

### Limits

The server has no authentication and no session limit. It reads any server path that a client sends. Sessions stay in memory. Add these protections before you expose it.

## Web demos

Both demos read `examples/sample_arguments/` in the clone. Install the package first.

```bash
uv pip install --prerelease=allow -e .
uv pip install -r web_demo/requirements.txt
streamlit run web_demo/app.py
streamlit run examples/streamlit_demo.py
```

The "Adaptive" policy of `web_demo/app.py` raises `TypeError`.

---
[← LLM features](llm.md) · [Home](index.md)
