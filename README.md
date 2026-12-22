[![GhostHarness — A portable workspace for local coding models.](docs/spotlight/cover.png)](https://hammadshakeelai.github.io/GhostHarness/)

![Python · GGUF · Agent systems](docs/spotlight/badges.svg)

# GhostHarness

Follow a coding request from repository context to model selection, then inspect the checkpoint before continuing. The browser demo lets you explore that workflow without downloading model weights.

**[Explore the simulation](https://hammadshakeelai.github.io/GhostHarness/)** · [Local setup](#local-setup) · [Architecture](#architecture) · [Full guide](GUIDE.md)

[![The hosted simulation shows a task log beside the code editor. It does not run a local model.](docs/spotlight/preview.png)](https://hammadshakeelai.github.io/GhostHarness/)

_The hosted simulation shows a task log beside the code editor. It does not run a local model._

## Where the work happens

In the browser, inspect the editor and task timeline. In the local project, follow how the router selects a model and the checkpoint module records progress.

[Configuration](core/config.py) · [Model routing](core/dynamic_router.py) · [System tests](tests/system_test.py)

> The hosted interface is simulated. Local runs depend on your model files, runtime and hardware. Use an isolated test repository and review the launcher before granting tool or filesystem access.

## Local setup

Use a disposable workspace. Review the launcher and configuration before starting. Windows users can inspect and run `run_lab.bat`.

```sh
python -m pip install -r requirements.txt
bash scripts/launch.sh --gui
```

<details>
<summary>Run a project check</summary>

```sh
python -m compileall -q core web
```

</details>

## Architecture

```mermaid
flowchart LR
    A["Repository map"] --> B["Model router"] --> C["Agent loop"] --> D["Checkpoint"]
    D -->|Resume| B
    style B fill:#b99aff,color:#102032,stroke:#516172
```

| Follow the implementation | Source |
|---|---|
| Repository context | [`core/repo_map.py`](core/repo_map.py) |
| Model selection | [`core/dynamic_router.py`](core/dynamic_router.py) |
| Checkpoint handling | [`core/checkpoint.py`](core/checkpoint.py) |

---

[Full technical guide](GUIDE.md) · [License](LICENSE)
