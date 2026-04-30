# CLAUDE.md

Guidance for Claude (and other AI assistants) working in this repository.

> **Read first:** `AGENTS.md` (top-level), then any scoped `AGENTS.md` in the
> directory you are editing. Scoped files override general guidance:
> - `verifiers/AGENTS.md` — core library contributor rules
> - `verifiers/envs/AGENTS.md` — environment class organization (core /
>   integrations / experimental)
> - `environments/AGENTS.md` — building installable environment modules
>   (mirror of `docs/environments.md`)
> - `tests/AGENTS.md` — testing notes (use `uv run pytest`, not `pytest`)
>
> The `AGENTS.md` files under `environments/` and `assets/agents/` are
> auto-synced from `docs/environments.md` via `scripts/sync.py` — edit the
> docs source, not the generated mirrors.

## What this repo is

**Verifiers** is a library for creating environments to train and evaluate
LLMs. An environment bundles three things: a *dataset* of inputs, a *harness*
(rollout loop, tools, sandboxes, context management), and a *rubric* that
scores rollouts. Environments are used for RL training, capability evals,
synthetic data generation, and harness experimentation. The library
integrates with the Prime Intellect [Environments Hub], [prime-rl], and
Hosted Training.

[Environments Hub]: https://app.primeintellect.ai/dashboard/environments
[prime-rl]: https://github.com/PrimeIntellect-ai/prime-rl

## Repository layout

```
verifiers/
├── verifiers/              # Core library (the published package)
│   ├── envs/               # Environment classes
│   │   ├── singleturn_env.py, multiturn_env.py
│   │   ├── tool_env.py, stateful_tool_env.py
│   │   ├── sandbox_env.py, python_env.py, env_group.py
│   │   ├── integrations/   # Lazy-loaded third-party wrappers
│   │   │                   #   (TextArena, ReasoningGym, Browser, OpenEnv)
│   │   └── experimental/   # Less stable: GymEnv, MCPEnv, CliAgentEnv,
│   │                       #   ComposableEnv, HarborEnv, RLMEnv, OpenCode*
│   ├── parsers/            # Parser, XMLParser, ThinkParser, MaybeThinkParser
│   ├── rubrics/            # Rubric, RubricGroup, MathRubric, JudgeRubric
│   ├── rl/                 # Trainer + vLLM inference utilities (extras=rl)
│   ├── clients/            # OpenAI / Anthropic / renderer client adapters
│   ├── cli/                # Source of truth for prime CLI plugin commands
│   │   ├── commands/       # eval, gepa, install, init, setup, build
│   │   └── plugins/prime.py
│   ├── scripts/            # Thin wrappers that call into verifiers/cli
│   │                       #   (vf-eval, vf-train, vf-tui, vf-build, …)
│   ├── serve/              # Env server (multi-worker)
│   ├── decorators.py       # @cleanup, @stop, @teardown
│   ├── errors.py           # vf.Error hierarchy (ModelError, ToolError, …)
│   ├── types.py            # Messages, State, DatasetBuilder, Environment
│   └── utils/              # data, logging, config, path, thread, save
├── environments/           # Reference + bundled environment modules
│                           #   (gsm8k, math_python, wordle, mmmu, mcp_*,
│                           #    *_harbor, openenv_*, browser_*, …)
├── packages/renderers/     # Editable workspace dep (verifiers depends on it)
├── configs/                # Example endpoint, eval, gepa, rl, local configs
├── docs/                   # Mintlify-published documentation
├── tests/                  # 380+ pytest tests + conftest with MockClient
├── skills/                 # Bundled .prime/skills/ workflow templates
├── scripts/sync.py         # Regenerates AGENTS.md mirrors from docs
├── pyproject.toml          # uv project; dynamic version from __init__.py
└── .pre-commit-config.yaml # ruff (commit) + ty (pre-push, py3.13)
```

## Setup & dev environment

```bash
uv sync                           # CPU-only dev
uv sync --all-extras              # add RL / training (torch, vllm, flash-attn)
uv sync --extra ta                # TextArenaEnv only
uv sync --extra rg                # ReasoningGymEnv only
uv sync --extra browser           # BrowserEnv only
uv sync --extra openenv           # OpenEnv integration only
uv run pre-commit install         # one-time per clone (commit + push hooks)
```

Python 3.13 is recommended for CI parity with the `ty` type-check gate.
The published package supports `>=3.10,<3.14`.

## The pre-commit gate (must pass)

`uv run pre-commit install` registers two hook stages (see
`.pre-commit-config.yaml`):

| Stage      | Hook            | Command                                            |
|------------|-----------------|----------------------------------------------------|
| pre-commit | `ruff check`    | `uv run ruff check --fix`                          |
| pre-commit | `ruff format`   | `uv run ruff format`                               |
| pre-commit | `sync-agents-md`| `uv run python scripts/sync.py` (when docs touched)|
| pre-push   | `ty`            | `uv run --python 3.13 ty check verifiers`          |

Before sending a PR, run the same checks the hooks run:
```bash
uv run ruff check --fix .
uv run ruff format .
uv run pre-commit run --all-files
uv run pytest tests/
```

`ty` excludes `environments/` (see `[tool.ty.src]` in `pyproject.toml`); only
the core library is type-gated on push.

## Tests

```bash
uv run pytest tests/                       # all (380+ tests)
uv run pytest -n auto tests/               # parallel
uv run pytest tests/test_envs.py -k math_python   # filter
uv run pytest tests/ -xvs                  # debug; stop on first fail
uv run pytest tests/ --cov=verifiers       # coverage
```

**Always use `uv run pytest`** — bare `pytest` skips dev dependencies and
will miss test infra (`reasoning-gym`, `textarena`, `openenv-core`,
`stagehand`, `aiohttp`, `nltk`, `python-dotenv`). See `tests/AGENTS.md`.

`tests/conftest.py` provides a `MockClient` that implements the `Client`
interface so environments can be exercised without real API calls. Pytest
markers: `slow`, `integration`, `unit`, `asyncio`, `parsers`, `rubrics`,
`environments`. `asyncio_mode = "auto"` — async test functions don't need
`@pytest.mark.asyncio`.

## CLI surface

`pyproject.toml` declares console scripts under `[project.scripts]`:
`vf-eval`, `vf-gepa`, `vf-init`, `vf-install`, `vf-setup`, `vf-build`,
`vf-rl`, `vf-train`, `vf-tui`, `vf-vllm`, `prime-rl`. These are thin
wrappers around `verifiers.cli.commands.*`.

The `prime` CLI consumes the plugin exported by
`verifiers.cli.plugins.prime.get_plugin()`. **When adding new prime-facing
commands, put logic in `verifiers/cli/commands/` and export through
`PrimeCLIPlugin`.** Keep `verifiers/scripts/*` as thin compatibility wrappers.

The canonical eval path is `prime eval run` — it auto-saves results so they
appear in the private Evaluations tab and `prime eval tui`. Don't add
`--skip-upload` unless the user explicitly asks.

## Core conventions (apply everywhere)

- **Fail fast, fail loud.** No defensive programming, no silent fallbacks.
  Missing API key → raise `vf.MissingKeyError` (use `vf.ensure_keys([...])`
  at the top of `load_environment`). Validate at boundaries; trust internal
  code.
- **Single clear path > parallel options.** Aggressively delete deprecated
  paths in repo-internal workflows unless there is an explicit long-term
  contract. Don't guard dead code — delete it.
- **Naming.** snake_case methods/vars, PascalCase classes, UPPER_CASE
  constants. Do **not** prefix private methods with `_` unless asked.
- **Typing.** Explicit types preferred. `cast(...)` and `assert` for
  narrowing are fine. Avoid `# type: ignore` without strong justification.
- **Comments.** Default to none. Only document non-obvious *why*: hidden
  invariants, workarounds, surprising behavior.
- **Async everywhere on the rollout hot path.** `setup_state`, `env_response`,
  reward functions, and tools must not block the event loop. Sync I/O blocks
  *all* concurrent rollouts. Use `asyncio.sleep`, `httpx.AsyncClient`,
  `AsyncOpenAI`, `aiofiles`, or `asyncio.to_thread()`. CPU-bound (>50ms) →
  `ProcessPoolExecutor`. See `docs/environments.md` "Performance".
- **Small, surgical diffs.** One change per PR. Backward-compat is desirable
  only when cheap; otherwise delete cleanly.
- **No new core dependencies.** Use `[project.optional-dependencies]` extras
  for non-essential features.

## Environment authoring (when editing under `environments/`)

Each environment is a self-contained installable package. Required:

1. A `load_environment(...) -> vf.Environment` entry point.
2. A `pyproject.toml` declaring `verifiers>=…` and any deps. Include
   `pyproject.toml` in `[tool.hatch.build].include` so metadata ships with
   the wheel.
3. Validation via `prime eval run <env-name> -n 5 -m <model>` before sharing.

Pick the right base class — see the table in `verifiers/AGENTS.md`:

| Use case                            | Base class                |
|-------------------------------------|---------------------------|
| Single response Q&A                 | `SingleTurnEnv`           |
| Games / simulations / custom proto  | `MultiTurnEnv`            |
| Stateless Python tools              | `ToolEnv`                 |
| MCP server tools                    | `MCPEnv` (experimental)   |
| Per-rollout state (sandbox, db)     | `StatefulToolEnv`         |
| Container shell                     | `SandboxEnv`              |
| Persistent Python REPL              | `PythonEnv`               |
| Multi-task collection               | `EnvGroup`                |

**Never override `rollout()`** — it's the public loop contract. Override
`setup_state`, `env_response`, `get_prompt_messages`, `render_completion`,
or use `@vf.stop` / `@vf.cleanup` / `@vf.teardown` instead.

State keys you can rely on by default: `prompt`, `completion`, `responses`,
`turn`, `timing`, `task`, `info`. Anything else, your env must set
explicitly.

Configuration policy: hardcode dataset names / URLs / defaults; reserve
`load_environment` args for genuinely essential customization; reserve
environment variables for API keys (and document them in the env's README).

## Documentation

User-facing docs live in `docs/` and are published via Mintlify
(`docs/mint.json`, `.readthedocs.yaml`). Key pages:

- `docs/overview.md` — quickstart and golden path
- `docs/environments.md` — environment authoring (source of truth for
  `environments/AGENTS.md` and `assets/agents/*` mirrors)
- `docs/evaluation.md` — running evals
- `docs/training.md` — RL training
- `docs/development.md` — contributor walkthrough
- `docs/reference.md`, `docs/faqs.md`

When changing public API or behavior, update the relevant page. The
`sync-agents-md` pre-commit hook runs `scripts/sync.py` to regenerate the
AGENTS.md mirrors whenever `docs/environments.md`, `assets/agents/*.md`,
or `scripts/sync.py` is touched.

## Risk and authorization

- This repo ships sandboxed code execution (`SandboxEnv`, `PythonEnv`,
  `CliAgentEnv`) and intercepting proxies. Treat any change touching the
  sandbox lifecycle, env-var allowlisting (`PROTECTED_ENV_VARS`), or
  network interception as security-sensitive.
- **Never commit secrets.** Environments validate keys at load time; tests
  use `MockClient`. If a `.env` or credentials file appears, ask before
  staging it.
- Avoid destructive git operations (force push, hard reset, branch
  deletion) without explicit permission. Push to the assigned working
  branch (`claude/add-claude-documentation-C4Pcp` for this session), never
  directly to `main`.

## Quick reference

```bash
# scaffold + try a new env
prime env init my-env
prime env install my-env
prime eval run my-env -n 5 -m openai/gpt-4.1-mini
prime eval tui                    # browse local eval results

# local dev loop on the core library
uv run ruff check --fix .
uv run pytest tests/ -k <pattern>
uv run --python 3.13 ty check verifiers
uv run pre-commit run --all-files
```
