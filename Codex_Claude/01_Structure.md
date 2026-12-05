# Codex and Claude

## **1.&#x20;**`CLAUDE.md`**&#x20;and&#x20;**`AGENTS.md`

I recommend keeping only permanent, frequently applicable instructions in these files and moving detailed project information into separate Markdown files.&#x20;

## **Claude Code Desktop**

| File                   | Content                                                   |
| ---------------------- | --------------------------------------------------------- |
| `~/.claude/CLAUDE.md`  | Permanent rules for all projects                          |
| `./CLAUDE.md`          | Permanent rules for all components of the current project |
| `./.claude/rules/*.md` | Component-specific or path-specific rules                 |

## **Codex Desktop**

| File                    | Content                                                   |
| ----------------------- | --------------------------------------------------------- |
| `~/.codex/AGENTS.md`    | Permanent rules for all projects                          |
| `./AGENTS.md`           | Permanent rules for all components of the current project |
| `./subfolder/AGENTS.md` | Component-specific rules                                  |

## **1. Recommended structure for&#x20;**`LLM_Bio`

```
LLM_Bio/
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── .gitignore
│
├── dashboard/
│   ├── README.md
│   ├── container.def
│   ├── container.sif
│   ├── requirements.txt
│   ├── src/
│   └── scripts/
│
└── projects/
    ├── llm_dna/
    │   ├── AGENTS.md
    │   ├── CLAUDE.md
    │   ├── README.md
    │   ├── PROJECT_SPEC.md
    │   ├── CONTEXT.md
    │   ├── RESEARCH_LOG.md
    │   │
    │   ├── container.def
    │   ├── container.sif
    │   ├── requirements.txt
    │   │
    │   ├── configs/
    │   ├── docs/
    │   │   ├── DATASET_CARD.md
    │   │   └── EVAL_PLAN.md
    │   ├── src/
    │   ├── scripts/
    │   ├── tests/
    │   ├── data/
    │   ├── outputs/
    │   ├── checkpoints/
    │   └── reports/
    │
    └── another_project/
```

# **2. Purpose of each file**

| File               | Purpose                                             | Update frequency           |
| ------------------ | --------------------------------------------------- | -------------------------- |
| `AGENTS.md`        | Permanent instructions                              | Rarely                     |
| `CLAUDE.md`        | Imports `AGENTS.md`                                 | Rarely                     |
| `README.md`        | Installation, structure and execution               | Occasionally               |
| `PROJECT_SPEC.md`  | Scientific objectives, methodology and architecture | Rarely                     |
| `CONTEXT.md`       | Current progress, problems and next steps           | Frequently                 |
| `RESEARCH_LOG.md`  | Scientific decisions, failures and findings         | After significant findings |
| `DATASET_CARD.md`  | Dataset, preprocessing and splits                   | When data changes          |
| `EVAL_PLAN.md`     | Evaluation protocols and metrics                    | Rarely                     |
| `container.def`    | Reproducible container definition                   | When environment changes   |
| `container.sif`    | Executable SingularityCE image                      | After rebuilding           |
| `requirements.txt` | Python dependencies installed inside the image      | When dependencies change   |
| `configs/*.yaml`   | Experiment configurations                           | Per experiment             |

| Item | Recommendation |
|---|---|
| Root `AGENTS.md` | Put rules shared by every project here: container use, dependency installation, logging, and the dashboard results format. |
| Project `AGENTS.md` | Put the task-to-file reading guide and project-specific rules here. Repeating root instructions costs context and creates two places to maintain them. |
| `README.md`        | Installation, structure and execution               |
| `PROJECT_SPEC.md`  | Scientific objectives, methodology and architecture |
| `CONTEXT.md` | Keep only the current state, blocker, latest relevant run ID, and next action. Replace stale entries at handoff. |
| `RESEARCH_LOG.md` | **What did we learn, and why did we change direction?** Record the decision or finding, supporting run IDs, and consequence. | 
| `docs/DATASET_CARD.md` | **What data did we use, and how did we prepare it?** Record the source, version, preprocessing, deduplication, split rules, and sample counts. |
| `EVAL_PLAN.md` | Update it **before a protocol change**. Include the baseline, dataset revision and split, prompt, number of examples, metric, and checkpoint selection rule. Evaluate the original and fine-tuned model under the same conditions. |
| `container.def` and `container.sif` | Commit the definition and dependency specifications. Ignore `*.sif` in Git and record the image SHA-256 for each run. For reproducible rebuilds, also pin the base image by digest and lock transitive dependencies. |
| `EXPERIMENTS.md` | **Optional.** Add it when you have a backlog of hypotheses. Put the exact settings of an experiment in `configs/*.yaml`. |
| `RESULTS.md` | **Optional.** Use `reports/RESULTS.md` for interpretations across runs. Have each run write its numeric results to `outputs/<run_id>/summary.json`. The dashboard and both agents can read that same file. |

# **3. Root-level instructions**

These rules apply to all projects and the dashboard.

## **Codex Desktop**

`LLM_Bio/AGENTS.md`

```
# Permanent Workspace Rules

## Architecture
- Each project must remain independent.
- Dashboard only reads and visualizes project results.
- Maintain Git at the workspace root.

## Environment
- Use SingularityCE exclusively.
- Each project and dashboard has its own container image.
- Never install project dependencies on the host.
- Install dependencies through container definition files.
- Execute all project-related code inside its container.

## Development
- Do not modify unrelated projects.
- Do not overwrite existing experimental results.
- Use reproducible configurations.
- Run relevant tests before full execution.

## Token Efficiency
- Read only task-relevant files.
- Avoid loading large datasets, logs, or checkpoints.
- Keep responses and command outputs concise.
- Read additional documentation only when necessary.
```

```
# Workspace rules

## Architecture
- Maintain one Git repository at the workspace root.
- Keep projects independent. Limit changes to the requested project and any shared files the task requires.
- The shared dashboard reads completed results from projects/*/outputs/*/summary.json.
- When changing the summary format, check docs/RUN_FORMAT.md and update both the writer and reader.

## Environment
- Use SingularityCE. Each project and the dashboard has its own image.
- Run training, evaluation, tests, and dashboard code inside the corresponding image.
- Install project and dashboard dependencies during image builds using container.def and requirements.txt. Keep them off the host.

## Experiments
- Use a new run ID for each experiment. Preserve earlier results.
- Save the exact config, seed, code revision, model and dataset revisions or hashes, and image checksum with each run.
- Compare base and fine-tuned models using the same benchmark examples and evaluation protocol.
- After changing code or configuration, run a relevant test or smoke run before a full experiment.

## Token efficiency
- Read only the files and sections needed for the task. When working from the workspace root, check the target project's AGENTS.md.
- Use targeted searches, summaries, small samples, and log tails. Keep full datasets, predictions, and logs on disk.
- Report the run ID, relevant metrics or error excerpt, and artifact paths.
```

## **Claude Code Desktop**

`LLM_Bio/CLAUDE.md`

```
@AGENTS.md
```

# **4. Project-level instructions**

These rules apply specifically to `llm_dna`.

## **Codex Desktop**

`LLM_Bio/projects/llm_dna/AGENTS.md`

```
# Permanent Project Rules

## Context
- Read CONTEXT.md at the beginning of a new task.
- Read PROJECT_SPEC.md when scientific context is needed.
- Read other documentation only when relevant.

## Experiments
- Use YAML configurations for hyperparameters.
- Execute all experiments inside the project container.
- Run smoke tests before full training.
- Track all experiments automatically using MLflow.
- Record seeds, Git commits, dataset versions, and model revisions.
- Preserve previous checkpoints and results.
- Prevent data leakage.

## Documentation
- Update CONTEXT.md after significant progress.
- Record important findings and failures in RESEARCH_LOG.md.
- Follow the evaluation protocol in docs/EVAL_PLAN.md.
```

## **Claude Code Desktop**

`LLM_Bio/projects/llm_dna/CLAUDE.md`

```
@AGENTS.md
```

Prefer opening `LLM_Bio` as the workspace and directing the agent to the relevant project, so workspace-wide and project-specific instructions can both apply.

# **5. Container management**

From the individual project directory:

**Build:**

```
singularity build --fakeroot container.sif container.def
```

**Run training:**

```
singularity exec --nv --cleanenv container.sif \
    python src/train.py --config configs/lora.yaml
```

**Run dashboard:**

```
singularity exec --cleanenv container.sif \
    python src/app.py
```

The build command assumes fakeroot is configured. The execution commands assume these entry-point scripts exist.

# **6. Automatic versus manual documentation**

| Information            | Management        |
| ---------------------- | ----------------- |
| Permanent instructions | `AGENTS.md`       |
| Current project state  | `CONTEXT.md`      |
| Scientific lessons     | `RESEARCH_LOG.md` |
| Hyperparameters        | YAML              |
| Experimental results   | MLflow            |
| Code history           | Git               |
| Environment            | SingularityCE     |
| Results visualization  | Dashboard         |

Do not maintain `EXPERIMENTS.md` and `RESULTS.md` manually if MLflow already records this information.

# **7. Root&#x20;**`.gitignore`

```
**/*.sif
**/__pycache__/
**/data/
**/checkpoints/
**/outputs/
**/mlruns/
**/.cache/
```

**Recommended size:** 30–80 lines for permanent instructions. Anthropic officially recommends staying below 200 lines.


