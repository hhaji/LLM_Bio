# LLM_Bio — Docker-First LLM Research Monorepo

> A practical repository structure and Claude Code development guide for independent LLM research projects, reproducible containerized experiments, and a read-only results dashboard.

## 1. Architecture and non-negotiable rules

- `LLM_Bio/` is the only Git repository. `projects/` contains independent scientific projects, not dashboard modules.
- Each research project owns its requirements (`PROJECT_SPEC.md`), source, tests, configurations, Docker build definition, dependency lock, and experiment launcher.
- The dashboard is a separate consumer of results. It never imports a project's training code or starts training jobs. It does not need a research `PROJECT_SPEC.md`; use its README, or a separate `DASHBOARD_SPEC.md` if UI requirements grow.
- All project software and quality tools are installed at **image build time**. Run all Python, package management, linting, testing, evaluation and training in containers. No host Python, Conda, virtualenv, Node application dependencies, pytest, Ruff, or ML packages.
- The host needs Docker Engine/Desktop and Compose, and (where relevant) a compatible NVIDIA driver and container runtime. Git and Claude Code can be existing host orchestration tools; if absolutely no additional host executables are desired, run Git and Claude Code in a dedicated development container instead (§8). Host GPU drivers cannot be replaced by a container image.
- Source, data, model weights, outputs, and credentials do not belong in the dependency-only research image. Bind-mount the source and approved data at runtime; persist outputs independently of disposable containers. Keep heavy/private artifacts outside Git.
- Separate project environments do not require different base images. Reuse a versioned compatible base where helpful, but each project controls its own final image and locked dependencies.

```mermaid
flowchart TD
    R[LLM_Bio: one Git repository] --> A[Project A: evaluation]
    R --> B[Project B: fine-tuning]
    R --> C[Project C: architecture research]
    A --> DA[Docker image A]
    B --> DB[Docker image B]
    C --> DC[Docker image C]
    DA --> S[Published results: versioned contract]
    DB --> S
    DC --> S
    S --> D[Dashboard container: read-only consumer]
```

## 2. Recommended directory tree

`project_a`, `project_b` and `project_c` are examples. The detailed structure under `project_a` is repeated for each independent research project. Empty optional directories can be omitted. Files marked optional should be created only when needed.

```text
LLM_Bio/
├── .git/                                  # Only one Git repository
├── .gitignore                             # Secrets, datasets, weights, runs, local files
├── README.md                              # Platform overview and project index
├── CLAUDE.md                              # Common permanent rules for all components
├── CLAUDE.local.md                        # Optional private instructions; ignored
├── .mcp.json                              # Optional shared tool integrations
├── .github/
│   ├── CODEOWNERS                         # Review ownership by component
│   ├── pull_request_template.md           # Verification checklist
│   └── workflows/
│       └── ci.yml                         # Container-based checks
├── .claude/
│   ├── settings.json                      # Root-started Claude sessions
│   ├── settings.local.json                # Private settings; ignored
│   ├── rules/
│   │   ├── docker-only.md                 # No host dependency installation or execution
│   │   ├── scientific-validity.md         # Math, ML evaluation, leakage controls
│   │   ├── testing.md                     # Independent verification rules
│   │   ├── reproducibility.md             # Run provenance and experiment records
│   │   └── git-workflow.md                # Scope, branches, reviews
│   ├── skills/
│   │   ├── verify-function/SKILL.md
│   │   ├── review-code/SKILL.md
│   │   ├── run-experiment/SKILL.md
│   │   └── checkpoint-task/SKILL.md
│   ├── agents/
│   │   ├── code-reviewer.md
│   │   ├── test-engineer.md
│   │   ├── scientific-reviewer.md
│   │   └── docker-reviewer.md
│   └── hooks/
│       └── validate-code.sh               # Optional; delegates checks to Docker
├── docs/
│   ├── ARCHITECTURE.md                    # Boundaries and data flow
│   ├── PROJECT_REGISTRY.md                # Research projects, owners, links
│   ├── RESULTS_CONTRACT.md                # Versioned dashboard result interface
│   └── CLAUDE_CODE_GUIDE.md               # This guide
├── schemas/
│   └── run-summary.v1.schema.json         # Result metadata validation schema
├── templates/
│   ├── research-project/
│   │   ├── PROJECT_SPEC.md                # Blank requirements template, not a global spec
│   │   ├── CLAUDE.md
│   │   ├── START_PROMPT.md
│   │   ├── compose.yaml                   # Runtime mounts and service definitions
│   │   ├── .env.example                   # External storage paths, no secrets
│   │   └── docker/
│   │       ├── Dockerfile
│   │       ├── requirements.in           # Direct dependency choices
│   │       └── .dockerignore
│   ├── claude_settings.template.json      # Copied into every project session directory
│   └── dashboard_settings.template.json   # Copied into dashboard once
├── docker/                                # OPTIONAL common base image / agent tooling
│   ├── base/                              # Versioned common dependency image, if useful
│   │   ├── Dockerfile
│   │   └── requirements.lock
│   └── dev-agent/                         # Optional containerized Claude/Git tooling
│       └── Dockerfile
├── shared/                                # OPTIONAL reusable libraries, not research code
│   └── README.md                          # Explicit dependencies and versioning
├── scripts/
│   └── new-project.sh                     # Optional scaffold generator (shell only)
├── dashboard/
│   ├── README.md                          # How to launch and view experiment results
│   ├── CLAUDE.md                          # Dashboard-only guidance
│   ├── .claude/
│   │   └── settings.json                 # Dashboard permissions, generated once
│   ├── compose.yaml                       # Dashboard runtime, published results read-only
│   ├── .env.example                       # Results path and local port
│   ├── docker/
│   │   ├── Dockerfile                     # Dashboard's own dependency environment
│   │   ├── requirements.in                # If Python; use stack-specific equivalents otherwise
│   │   ├── requirements.lock
│   │   └── .dockerignore
│   ├── src/                               # Results loader, UI, visualization
│   └── tests/                             # Schema/loader/UI tests; synthetic fixtures
└── projects/
    ├── CLAUDE.md                          # Optional common LLM research instructions
    ├── project_a/
    │   ├── PROJECT_SPEC.md                # THIS project's full scientific/technical requirements
    │   ├── CLAUDE.md                      # THIS project's permanent Claude guidance
    │   ├── START_PROMPT.md                # THIS project's kickoff prompt
    │   ├── README.md                      # Docker-only commands and reproduction instructions
    │   ├── TASKS.md                       # Current tasks, progress, acceptance criteria
    │   ├── EXPERIMENTS.md                 # Experiment index and reproducibility references
    │   ├── .env.example                   # Runtime paths and safe defaults
    │   ├── .env                           # Local paths only; ignored by Git
    │   ├── .claude/
    │   │   ├── settings.json              # Actual project permissions and registered hooks
    │   │   ├── settings.local.json        # Optional private approvals; ignored
    │   │   ├── rules/                     # Optional project-specific guidance
    │   │   ├── skills/                    # Optional project-specific procedures
    │   │   └── agents/                    # Optional specialist agents
    │   ├── compose.yaml                   # Project's services, mounts, runtime configuration
    │   ├── compose.gpu.yaml               # Optional GPU override; match actual runtime
    │   ├── docker/
    │   │   ├── Dockerfile                 # Builds project dependency image
    │   │   ├── requirements.in           # Direct Python dependencies and dev tools
    │   │   ├── requirements.lock         # Resolved pins/hashes for target platform
    │   │   └── .dockerignore              # Build-context exclusions
    │   ├── pyproject.toml                 # Package/test/tool settings (no second lock system)
    │   ├── configs/
    │   │   ├── baseline.yaml
    │   │   └── proposed.yaml
    │   ├── src/
    │   │   └── project_a/
    │   │       ├── __init__.py
    │   │       ├── data.py
    │   │       ├── model.py
    │   │       ├── train.py
    │   │       ├── evaluate.py
    │   │       ├── metrics.py
    │   │       └── publish.py             # Writes the agreed run-summary format
    │   ├── tests/
    │   │   ├── unit/
    │   │   ├── integration/
    │   │   ├── regression/
    │   │   └── fixtures/                 # Tiny synthetic/public test data only
    │   ├── scripts/                       # Training/benchmark launchers, optional Slurm jobs
    │   └── docs/                          # Project-specific algorithms and design decisions
    ├── project_b/                         # Same core layout; different spec/image/lock
    └── project_c/                         # Same core layout; different spec/image/lock
```

External storage (example; actual paths are configurable and NOT tracked by Git):

```text
/absolute/path/llm-bio-storage/
├── datasets/                              # Approved dataset mounts; read-only in training
├── models/                                # Downloaded pretrained weights; read-only if possible
├── cache/                                 # Writable model/tokenizer/download caches
├── runs/                                  # Private working outputs and checkpoints
│   ├── project_a/<run_id>/
│   └── project_b/<run_id>/
└── published/                             # Sanitized results, no patient records or weights
    ├── project_a/<run_id>/
    │   ├── summary.json
    │   ├── metrics.csv
    │   └── figures/
    └── project_b/<run_id>/
```

This is a proposed filesystem interface for a simple first dashboard. If an existing MLflow tracking server already provides the required summaries, reuse it behind a read-only service account/API instead of creating a second mandatory result store. The interface must still be versioned and tested.

## 3. File descriptions and responsibilities

### Repository-level files (created once)

| File | Purpose | Priority |
|---|---|---|
| `README.md` | Overview, project registry links, commands for launching independent projects and dashboard. | Essential |
| `CLAUDE.md` | Short shared instructions: Docker-only execution, Git discipline, privacy, scientific validation. | Essential |
| `.gitignore` | Excludes generated outputs, credentials, datasets, models and private settings. | Essential |
| `.claude/settings.json` | Enforced Claude tool permissions and registered hooks when starting Claude at this root. | If using root sessions |
| `.claude/rules/` | Modular common guidance; use scoped rules to avoid unnecessary context. | Recommended |
| `.claude/skills/` | Reusable workflows loaded when invoked or relevant. | Recommended |
| `.claude/agents/` | Independent specialist agents. | Recommended |
| `.claude/hooks/` | Deterministic scripts explicitly registered in settings; not auto-enabled by directory name. | Optional |
| `templates/` | Blank project documents, Docker skeleton and settings templates. | Essential for multiple projects |
| `docs/PROJECT_REGISTRY.md` | Project ID, research goal, owner, status, path, result contract version. | Recommended |
| `docs/RESULTS_CONTRACT.md` and `schemas/` | Shared output format; decouples dashboard from research code. | Essential for dashboard integration |
| `.github/workflows/ci.yml` | Builds the affected project image and runs validation in Docker, not host Python. | Recommended |
| `.github/CODEOWNERS` | Identifies reviewers for each project, shared code, dashboard and CI. | Recommended for teams |
| `.mcp.json` | Optional approved integrations, e.g. issue tracker; never commit credentials. | Optional |

### Every LLM research project (created independently)

| File | Purpose | Priority |
|---|---|---|
| `PROJECT_SPEC.md` | Full technical and scientific requirements for this project alone. Fill in the actual hypothesis, architecture, baselines, datasets, training, evaluation, resource limits and acceptance criteria. | Essential |
| `CLAUDE.md` | Permanent project-specific guidance, directories and approved Docker commands. Do not repeat global rules. | Essential |
| `START_PROMPT.md` | First instruction to Claude; ask it to read the spec, propose a plan, and wait for approval. Not automatically loaded. | Recommended |
| `README.md` | User-facing project purpose and exact build/test/train/evaluate/publish commands. | Essential |
| `TASKS.md` | Current development tasks and acceptance criteria; concise continuation state. | Recommended |
| `EXPERIMENTS.md` | Index of runs, commit IDs, dataset/model versions, configurations, metrics, limitations. | Recommended |
| `.claude/settings.json` | Actual project permission configuration; generate from `claude_settings.template.json`, then customize. | Essential for project-started sessions |
| `docker/Dockerfile` | Installs all required software, including test and lint tools, inside the image. | Essential |
| `docker/requirements.in` | Direct dependency requirements; use an equivalent existing manifest if already established. | Recommended |
| `docker/requirements.lock` | Pinned resolved dependencies, preferably with hashes; generate using a container and match Python/platform/CUDA. | Essential |
| `docker/.dockerignore` | Controls image build context; do not send private files to the builder. | Essential |
| `compose.yaml` | Defines image, runtime mounts, entrypoints, environment, network and service. | Essential |
| `compose.gpu.yaml` | Separate GPU options when hardware varies, e.g. CPU CI versus NVIDIA worker. | Optional |
| `.env.example` | Documents storage paths and other safe runtime configuration. | Recommended |
| `pyproject.toml` | Package metadata and pytest/Ruff settings; keep dependency ownership consistent with the selected lock workflow. | Recommended |
| `configs/` | Baseline and proposed experimental hyperparameters, seeds, splits and model choices. | Essential |
| `src/` | Implementation of this specific research idea. | Essential |
| `tests/` | Independently specified tests and small synthetic fixtures. | Essential |
| `scripts/` | Repeatable commands and job launchers; invoke them in the appropriate container. | Recommended |
| `docs/` | Mathematical derivations, architecture decisions, protocol details. | As needed |

### Dashboard (created once, not a research project)

| File | Purpose |
|---|---|
| `README.md` | Dashboard operation and scope: browse/filter/compare results. |
| `CLAUDE.md` | Rules for UI and results ingestion; no changes to research training code. |
| `.claude/settings.json` | Copy from `dashboard_settings.template.json` once and tailor to dashboard-only commands. |
| `compose.yaml`, `docker/Dockerfile`, dependency lock | Independent containerized dashboard environment. |
| `src/`, `tests/` | Result loader, charts, filters, contract validation, synthetic tests. |
| `DASHBOARD_SPEC.md` (optional) | UI requirements if necessary; not a research `PROJECT_SPEC.md`. |

Do not create an overarching `PROJECT_SPEC.md` that mixes the scientific objectives of different projects. Global platform architecture belongs in `docs/ARCHITECTURE.md`.

## 4. Claude Code configuration and context

| File | Behavior |
|---|---|
| `CLAUDE.md` | Standing guidance; ancestor instructions are available to nested sessions, and nested instructions are read when relevant. Guidance, not a security policy. |
| `CLAUDE.local.md` | Optional private instructions; keep out of Git. |
| `.claude/settings.json` | Actual permissions, hook registration and settings for the session's primary working directory. |
| `.claude/settings.local.json` | Private preferences/approvals. Check actual loaded settings; do not assume isolation from other components. |
| `.claude/rules/*.md` | Modular guidance; optional `paths:` scoping. |
| `.claude/skills/<name>/SKILL.md` | Reusable procedural instructions. Prefer skills over duplicating older `.claude/commands/*.md` commands. |
| `.claude/agents/*.md` | Specialist agent definitions with separate context and selected tools. |
| `.claude/hooks/*.sh` | Shell scripts triggered only if registered in settings. |
| `.mcp.json` | External integrations; verify scope and approvals with `claude mcp list`. |

Start each session from the component it edits. Shared `.claude/settings.json` is read from the primary working directory, not automatically inherited from the monorepo root. Keep common instructions at the root, but instantiate settings for each child session. Verify root/nested skill and agent discovery on your installed CLI with `/skills` (if available), `/agents`, `/memory`, `/status`, `/permissions`, and `/hooks`. A containerized agent that sees only the project directory will not see ancestor rules unless they are explicitly provided. Never assume that a nested permission file constrains a root-started session.

### 4.1 Root `CLAUDE.md` (copy-ready)

```markdown
# LLM_Bio — Shared rules

- This is a monorepo of independent LLM research projects. Dashboard only consumes results.
- Work within the assigned component. Ask before changing another component or the shared results contract.
- Read the target project's PROJECT_SPEC.md and relevant TASKS.md before planning.
- Docker-only: install dependencies at image build time. Never install Python, Node, packages, or testing tools on the host.
- Run Python, tests, linters, training, evaluation and package-lock generation inside the appropriate container.
- Preserve dependency locks, dataset versions, split IDs, seeds, model/config IDs and Git commit provenance.
- Do not read raw private data or model weights into the AI context. Use synthetic fixtures for development.
- Add independent correctness tests, not just tests that repeat implementation logic.
- Never claim a test passed without executing it. Report the command, exit status and remaining uncertainty.
- Ask before expensive GPU jobs, downloads, destructive operations, image publishing, pushing or deployment.
- Keep changes focused. Use Git worktrees for parallel tasks and PR/CI review before merging.
```

### 4.2 `templates/research-project/PROJECT_SPEC.md`

```markdown
# Project Specification: <PROJECT_NAME>

## Project Requirements (fill for this project)
- Project ID, owner, scientific question and hypothesis:
- Scope and non-goals:
- Proposed algorithm/architecture and mathematical formulation:
- Baselines and controlled ablations:
- Data sources, licenses, versions, schema and access restrictions:
- Tokenizer, preprocessing and train/validation/test protocol:
- Model sizes, training objectives, budgets and hyperparameters:
- Evaluation metrics, benchmarks and statistical comparisons:
- CPU/GPU, VRAM, runtime and storage constraints:
- Docker base, Python/PyTorch/CUDA compatibility, locked dependencies:
- Expected output and version of published results contract:
- Deliverables and measurable acceptance criteria:

## Independent Verification
- Reference calculations, unit tests and edge cases:
- Shape, masking, numerical precision and gradient tests:
- Data leakage and contamination checks:
- Integration/regression tests and synthetic smoke run:
- Matched-token and matched-compute comparisons where applicable:
- Human review and go/no-go criteria:
```

The actual file in each project is the source of truth for that project's research design. The reusable template has no project-specific scientific claims. Do not automatically import the entire specification into every session if it is long; explicitly read the sections needed.

### 4.3 Research project `CLAUDE.md`

```markdown
# Project-specific instructions
- Scope: this project only.
- Read PROJECT_SPEC.md for requirements; TASKS.md for current work.
- Use compose.yaml and docker/ as the environment source of truth.
- Run tests with `docker compose run --rm research python -m pytest`.
- Run lint with `docker compose run --rm research python -m ruff check src tests`.
- Never use host pip/conda/python, or install dependencies into a running research container as a permanent fix.
- Validate equations and tensor shapes against independent examples. Check leakage, masks and metric definitions.
- Run a small synthetic smoke experiment before requesting approval for a full run.
- Publish only approved aggregate results according to docs/RESULTS_CONTRACT.md at the repo root.
```

### 4.4 `START_PROMPT.md`

```markdown
Read PROJECT_SPEC.md, CLAUDE.md, README.md, TASKS.md (if present) and the relevant shared rules.
Inspect the project's Dockerfile, dependency lock and Compose configuration.
Do not install anything on the host or run Python outside Docker.

First propose a concise plan: requirements, files to change, tests, dependencies,
compute budget, potential problems and acceptance criteria.
Wait for approval before implementation. Then implement small changes, execute
independent containerized verification, and report actual results. Ask before
full training, GPU allocation, downloading datasets or changing shared contracts.
```

### 4.5 `templates/claude_settings.template.json`

```json
{
  "permissions": {
    "defaultMode": "default",
    "allow": ["Bash(git status)", "Bash(git diff)", "Bash(git diff --stat)"],
    "ask": ["Bash(docker *)", "Bash(git push *)", "Bash(sbatch *)"],
    "deny": [
      "Bash(pip *)", "Bash(pip3 *)", "Bash(conda *)",
      "Bash(python *)", "Bash(python3 *)", "Bash(uv *)",
      "Bash(pytest *)", "Bash(ruff *)", "Bash(npm *)",
      "Read(//**/.env)", "Read(~/.ssh/**)", "Read(//**/secrets/**)",
      "Bash(rm -rf *)"
    ]
  }
}
```

This is a conservative **host-orchestrated Claude** template: Docker commands require approval; direct host package and Python commands are denied by matching patterns. Copy it to `projects/<name>/.claude/settings.json`. Use the dashboard template once in `dashboard/.claude/settings.json` (start with the same restrictions, then customize). For root-started sessions create an equivalent root policy.

These patterns are not an exhaustive sandbox: wrappers, absolute command paths, other tools and broader permission sources may behave differently. Docker access itself can confer extensive host privileges. Review all settings sources; do not mount the Docker socket inside an untrusted agent or research container. Use OS isolation and least-privilege mounts. Do not expose patient data or credentials to the agent. For Claude running *inside* a development container, adapt the policy to the commands appropriate to that container (not the host-oriented deny list above).

## 5. Docker architecture and example configuration

### 5.1 Build context and dependency strategy

Each project builds its environment from `docker/` only. Project source is mounted at runtime, not copied into the dependency image. This matches a dependency-only image workflow and avoids rebuilding whenever code changes. Use one lock workflow, e.g. hash-pinned pip requirements or your existing containerized lock generation. Maintain target-specific locks when CPU/AMD64/ARM64/CUDA packages differ. An image tag alone is not an immutable reproducibility record: record image ID/digest and dependency lock hash.

Illustrative `docker/Dockerfile` for a CPU-compatible Python 3.12 project; choose an approved pinned base and the actual CUDA/PyTorch wheel source for GPU projects:

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /workspace/project
COPY requirements.lock /tmp/requirements.lock
RUN python -m pip install --no-cache-dir --require-hashes -r /tmp/requirements.lock
CMD ["python", "-m", "pytest", "-q"]
```

`requirements.in` lists project-specific packages and tools (`torch`, `transformers`, `datasets`, `pytest`, `hypothesis`, `ruff`, etc. where needed). `requirements.lock` must be genuinely resolved with hashes before building; do not invent hashes or use this Dockerfile with an unprepared lock. Generate the lock using a dedicated container/tooling image for the same target platform. For your existing Ubuntu/PyTorch/CUDA image, keep its compatible Dockerfile and lock workflow rather than replacing them with this CPU illustration.

Example `docker/.dockerignore`:

```dockerignore
*
!Dockerfile
!requirements.lock
```

Extend the allowlist when the Dockerfile needs other reviewed build inputs. Because context is `./docker`, the repository root, research data and weights are not sent as build context.

### 5.2 Project `compose.yaml` (illustrative)

```yaml
services:
  research:
    image: ${RESEARCH_IMAGE:-llm-bio-project-a:dev}
    build:
      context: ./docker
      dockerfile: Dockerfile
    working_dir: /workspace/project
    environment:
      PYTHONPATH: /workspace/project/src
      HF_HOME: /cache/huggingface
      PYTHONDONTWRITEBYTECODE: "1"
    volumes:
      - ./:/workspace/project:ro
      - ${DATA_DIR:?set DATA_DIR}:/data:ro
      - ${MODEL_DIR:?set MODEL_DIR}:/models:ro
      - ${CACHE_DIR:?set CACHE_DIR}:/cache
      - ${RUN_DIR:?set RUN_DIR}:/runs
      - ${PUBLISH_DIR:?set PUBLISH_DIR}:/published
    command: ["python", "-m", "pytest", "-q", "-p", "no:cacheprovider"]
```

This service uses read-only source for execution. Edit source through the authorized editor/Claude session, not the training process. Set explicit output destinations (`/runs` for private artifacts, `/published` for sanitized exports). A read-only source tree also means test tools cannot write caches there: disable caches or redirect them to `/tmp`, `/cache` or `/runs`. Run as a suitable non-root UID/GID where the image permits it and pre-create host storage paths with the appropriate ownership. For CPU CI mount only synthetic fixture directories; never use production datasets. Mount only needed data paths, not entire storage or home directories.

`.env.example` (replace the placeholders with real absolute paths; unique IDs for parallel runs):

```dotenv
RESEARCH_IMAGE=llm-bio-project-a:dev
DATA_DIR=/path/to/storage/datasets/project_a
MODEL_DIR=/path/to/storage/models/project_a
CACHE_DIR=/path/to/storage/cache/project_a
RUN_DIR=/path/to/storage/runs/project_a
PUBLISH_DIR=/path/to/storage/published/project_a
```

Optional `compose.gpu.yaml` on a compatible NVIDIA Docker host:

```yaml
services:
  research:
    gpus: all
```

`gpus: all` is an example, not a recommendation to allocate every shared GPU. Select approved device(s) on multi-user hosts. If your installed NVIDIA runtime requires `runtime: nvidia` and `NVIDIA_VISIBLE_DEVICES`, adapt the override to the working configuration rather than assuming `gpus:` will work. Docker Desktop on macOS does not expose an NVIDIA CUDA GPU to a Linux container; use a compatible remote Linux GPU host for CUDA experiments. Slurm clusters may require Apptainer or Pyxis/Enroot instead of a Docker daemon; reuse the image when supported but adapt launch commands and mounts.

### 5.3 Run everything in Docker

From `projects/project_a/` (after creating the lock, source, tests and external directories, copying `.env.example` to `.env`, and setting paths):

```bash
docker compose config --quiet
docker compose build research
docker compose run --rm research python -m pytest -q -p no:cacheprovider
docker compose run --rm research python -m ruff check --no-cache src tests
docker compose run --rm research python -m pytest tests/unit/test_metrics.py::test_macro_f1 -q -p no:cacheprovider
docker compose -f compose.yaml -f compose.gpu.yaml run --rm research \
  python -m project_a.train --config configs/baseline.yaml
```

The function name, training module and CLI arguments are examples; implement the real interfaces in each project. For multiple worktrees or simultaneous branches set distinct Compose project names (`docker compose -p llmbio-a-feature1 ...`), image tags if builds differ, and run/output paths. A Compose project name alone does not isolate shared bind mounts, GPU allocations or image tags.

### 5.4 Dashboard consumes outputs only

In dashboard Compose, use the dashboard's own image, its own application port, and a read-only published-results mount:

```yaml
services:
  dashboard:
    build:
      context: ./docker
    image: llm-bio-dashboard:dev
    working_dir: /workspace/dashboard
    environment:
      RESULTS_DIR: /results
    volumes:
      - ./src:/workspace/dashboard/src:ro
      - ${PUBLISHED_ROOT:?set PUBLISHED_ROOT}:/results:ro
    ports:
      - "127.0.0.1:8501:8501"
```

Set the actual image `CMD`/entrypoint and port to match your dashboard framework (8501 is illustrative). The dashboard must bind to the container interface, not its internal loopback. Use no GPU by default, no Docker socket, no raw datasets, no training code mounts and no write permission to research outputs. Start with `docker compose up -d --build` from `dashboard/` once its implementation is ready. The dashboard may show all published runs from multiple worktrees or remote jobs once results have been transferred to the configured storage. Docker bind mounts do not automatically synchronize remote servers.

## 6. Results contract and dashboard integration

Use a stable, versioned `summary.json` for each run. The following fields are an example, not actual experimental results:

```json
{
  "schema_version": "1.0",
  "project_id": "project_a",
  "run_id": "baseline-seed42-example",
  "status": "completed",
  "git_commit": "<actual commit SHA>",
  "working_tree_dirty": false,
  "image_digest": "<actual image ID or digest>",
  "dependency_lock_sha256": "<actual lock hash>",
  "dataset_version": "<actual version>",
  "model_id": "<actual identifier>",
  "config_id": "baseline",
  "seed": 42,
  "metrics": {"validation_loss": 2.5},
  "artifacts": {"metrics_csv": "metrics.csv"}
}
```

Document metric definitions and units, status values, timestamps, model/tokenizer revisions, split IDs and artifact fields in `docs/RESULTS_CONTRACT.md`. Define an actual JSON Schema in `schemas/run-summary.v1.schema.json` and validate on publish and ingestion. The dashboard should display missing metrics as unavailable, not zero, and avoid ranking incomparable datasets or protocols. Use safe relative paths; reject traversal/symlinks escaping the results directory. Publish files atomically (summary last) so partial runs are not misreported. Never publish individual patient records, secrets, raw inputs or model weights. A run with uncommitted code should record that fact (and preserve a safe diff if reproducibility requires it).

## 7. Shared skills, agents, hooks and validation

| Type | Name | Responsibility |
|---|---|---|
| Skill | `verify-function` | Inspect target function and directly related dependencies; compute independent expected outputs; run targeted tests in Docker. |
| Skill | `review-code` | Compare scoped changes against the specification and acceptance criteria. |
| Skill | `run-experiment` | Check data/config, compute budget, Docker environment; smoke test and request approval before full run. |
| Skill | `checkpoint-task` | Save short progress summary to TASKS.md and record run references. |
| Agent | `code-reviewer` | Independent read-only review of relevant source and tests. |
| Agent | `test-engineer` | Write independent tests and execute approved Docker checks. |
| Agent | `scientific-reviewer` | Check mathematical logic, leakage, baseline fairness, tensor shapes, statistics. |
| Agent | `docker-reviewer` | Audit dependency locks, image compatibility, permissions, volumes and reproducibility. |

Example `.claude/skills/verify-function/SKILL.md`:

```markdown
---
name: verify-function
description: Independently verify a specific function or algorithm against its requirements.
disable-model-invocation: true
---
Target: $ARGUMENTS
1. Locate the symbol and only its relevant requirements/dependencies.
2. State invariants, inputs, outputs and edge cases.
3. Create independent expected values or reference implementation; avoid circular tests.
4. Run the targeted pytest test via docker compose run --rm research.
5. Report exact command, exit status, failures and unverified assumptions.
Do not modify unrelated code or install anything on the host.
```

Example `.claude/agents/code-reviewer.md`:

```markdown
---
name: code-reviewer
description: Reviews scoped research changes for correctness and missing tests; never edits.
tools: Read, Grep, Glob
model: sonnet
---
Review the supplied files against PROJECT_SPEC.md and the acceptance criteria.
Identify defects with file/line references, missing independent tests and risks.
Do not edit files, claim execution or request access to private datasets.
Return a concise prioritized report.
```

A read-only reviewer cannot run tests itself. A separate testing agent needs authorized Bash access to execute Docker. The model alias is illustrative. Use agents only when justified, not for every edit.

**Hooks:** Do not run `python` or `ruff` directly on the host from hooks. If adding a hook, register it explicitly in the session's settings and use a reviewed shell wrapper that resolves the target component and invokes its containerized checks. Avoid auto-starting containers on each file write unless you have tested the cost and behavior. A `PostToolUse` hook runs after an edit and cannot prevent it; required CI is the merge gate. No automatic hooks are enabled by the starter policy above.

**Testing stack (installed in images):** pytest, Hypothesis, Ruff, optional mypy, pytest-cov, `torch.testing.assert_close`, and NumPy reference checks. For LLM research also test causal masks, padding, position IDs, gradient flow, deterministic evaluation, data splits, tokenizer compatibility, and compute budget accounting. For new architecture research compare matched token counts and matched FLOPs where relevant. Use tiny synthetic CPU tests in regular CI, GPU runs only when authorized.

**Token efficiency:** short root instructions, scoped rules, search specific symbols instead of reading entire files, load project specs only as necessary, pass compact diffs and test evidence to reviewers, invoke skills on demand, and keep run artifacts/weights out of context.

## 8. Where Claude Code itself runs

Recommended if Claude Code and Git already exist on the host: Claude edits the tracked source from `projects/<name>/` and calls Docker to execute all research code. The host never needs a research package or runtime. This is not a filesystem security boundary: Claude can access files its OS user can access, and Docker access is privileged.

```bash
cd LLM_Bio/projects/project_a
claude --permission-mode plan
```

If you also want **Claude Code and Git themselves containerized**, create a separate development-agent image (`docker/dev-agent/`) with the supported CLI and Git installed inside it. Mount only the necessary checkout and safe instructions, use a non-root user and secure runtime authentication, and do not bake credentials into images. If it must see root `.claude` assets, supply the relevant checked-out root hierarchy or materialize approved shared configuration into its mount. Avoid exposing the host Docker socket: a socket is not safe merely because it is mounted read-only. Either keep Docker job orchestration with a trusted operator, or design a separately reviewed restricted job runner. Another option is a per-project development image containing Claude Code plus the same locked research environment, where tests run directly *inside* that container; separate research images remain lean. These are alternatives, not requirements. The exact CLI installation, credential and mount workflow must be chosen for your existing environment. This guide does not claim to have installed or launched a containerized Claude session.

## 9. Git collaboration and CI

Initialize Git once at `LLM_Bio/`, never inside individual projects. Commit source, Dockerfiles, dependency locks, configuration, specs, templates, tests and shared Claude policy. Do not commit images or artifacts. Git worktrees enable concurrent agents to edit independent checkouts:

```bash
# From LLM_Bio, after the initial commit:
git worktree add -b project-a/new-model ../LLM_Bio-project-a main
git worktree add -b project-b/evaluation ../LLM_Bio-project-b main
```

Launch Claude inside the assigned component of each worktree. Use separate Compose names, image tags and run IDs as needed. External storage paths should be absolute so dashboard can see published results independent of the checkout; use unique run IDs to avoid collisions. Never assume Git worktrees isolate GPUs, host files, database state or credentials. Use protected `main`, required PR review and actual CI checks. A monorepo does not create per-project read confidentiality.

CI should detect changed components; build their actual dependency images and run containerized lint/unit/integration tests with synthetic data. Changes to shared code, templates or the results contract must validate affected consumers. Never configure a passing placeholder workflow. GPU training belongs in separate explicitly budgeted jobs. `CODEOWNERS` requires branch protection/rulesets to enforce reviews.

Example root `.gitignore`:

```gitignore
# Credentials and local configuration
.env
.env.*
!.env.example
CLAUDE.local.md
.claude/settings.local.json
.claude/agent-memory-local/
.claude/worktrees/
secrets/
private_data/
# Generated environments/cache
__pycache__/
*.py[cod]
.venv/
.pytest_cache/
.ruff_cache/
.mypy_cache/
.coverage
htmlcov/
node_modules/
.DS_Store
# Research outputs, if accidentally created under projects
/projects/*/data/
/projects/*/models/
/projects/*/runs/
/projects/*/checkpoints/
/projects/*/outputs/
/results/
mlruns/
ray_results/
*.safetensors
*.ckpt
*.pth
*.pt
```

Check existing tracked files and Git history separately; `.gitignore` is not retroactive and is not a security mechanism.

## 10. Creating a new research project

1. Copy the blank project templates into a new `projects/<name>/` directory; never overwrite an existing project.
2. Fill its `PROJECT_SPEC.md` with the actual research idea, mathematical requirements and acceptance criteria.
3. Choose a base image, resolve the project's dependency lock inside a container, and configure its Compose mounts and resource requirements.
4. Copy `templates/claude_settings.template.json` to that project's `.claude/settings.json`. Add the dashboard settings once only.
5. Create synthetic fixtures, initial tests, config files and a unique project ID. Update the registry.
6. Start a project-scoped Claude session in plan mode and ask it to read `START_PROMPT.md`.
7. Build the image, implement the algorithm, test in containers, run a smoke experiment and then approved full experiments.
8. Publish aggregate results to the contract; dashboard discovers or reads them without changes to training code.

Minimal files to start: root `README.md`, `CLAUDE.md`, `.gitignore`, shared templates; per research project `PROJECT_SPEC.md`, `CLAUDE.md`, `START_PROMPT.md`, `.claude/settings.json`, `README.md`, `compose.yaml`, `docker/Dockerfile`, dependency lock, `src/`, `configs/`, `tests/`. Add skills and agents once at the root; add dashboard as an independent results consumer. Root settings are needed if launching a root session.

## 11. References and implementation status

- [Claude Code settings and precedence](https://code.claude.com/docs/en/settings)
- [Claude Code instructions and memory](https://code.claude.com/docs/en/memory)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [Docker Compose build specification](https://docs.docker.com/reference/compose-file/build/)
- [Docker Compose project names](https://docs.docker.com/compose/how-tos/project-name/)
- [Docker Compose run](https://docs.docker.com/reference/cli/docker/compose/run/)
- [Git worktree](https://git-scm.com/docs/git-worktree)

**Implementation status:** This is a revised design guide, not an installed repository. The dashboard framework, actual project specifications, GPU machine/runtime, dependency locks, storage paths and existing images have not been inspected in the live development environment. Docker/Claude execution examples are templates, not tested deployments. Choose the existing compatible dependency image and platform-specific GPU configuration; no host research installations are assumed. The results-file contract is my recommended initial design, not a requirement supplied by the user. If MLflow is already in use, it may replace that storage interface. No actual source files, Docker images, Git repositories, or project settings have been changed.
