# Codex and Claude

# **1.&#x20;**`CLAUDE.md`**&#x20;and&#x20;**`AGENTS.md`

I recommend keeping only permanent, frequently applicable instructions in these files and moving detailed project information into separate Markdown files.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+2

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

## **Recommended content**

The following Markdown template can be used for both agents at the project level.

```
# Permanent Project Instructions

## General Rules
- Follow existing coding conventions.
- Avoid unnecessary modifications.
- Preserve existing functionality.
- Ask before destructive operations.

## Development Rules
- Follow the established environment configuration.
- Do not install dependencies without approval.
- Avoid unnecessary complexity and duplication.

## Context and Token Efficiency
- Read only task-relevant files.
- Avoid loading large files unnecessarily.
- Keep tool outputs and responses concise.
- Do not repeat information unnecessarily.

## Validation
- Run relevant tests after changes.
- Never fabricate results.
- Report failures and limitations.

## Project References
- PROJECT_SPEC.md: Objectives and architecture.
- CONTEXT.md: Current project state.
- EXPERIMENTS.md: Experiment configurations.
- RESULTS.md: Experimental results.

Read reference files only when relevant.
```

## **What should be stored separately?**

| File                      | Content                                    |
| ------------------------- | ------------------------------------------ |
| `CLAUDE.md` / `AGENTS.md` | Permanent instructions                     |
| `PROJECT_SPEC.md`         | Objectives, architecture, technology stack |
| `README.md`               | Installation and execution instructions    |
| `CONTEXT.md`              | Current project state                      |
| `RESEARCH_LOG.md`         | Research decisions and findings            |
| `EXPERIMENTS.md`          | Experiment configurations                  |
| `DATASET_CARD.md`         | Dataset information                        |
| `EVAL_PLAN.md`            | Evaluation methodology                     |
| `RESULTS.md`              | Experimental results                       |

## **Best approach when using both agents**

Maintain the shared rules in `AGENTS.md`.

In `CLAUDE.md` just simply write:**:**

```
@AGENTS.md

# Claude-Specific Instructions

- Add Claude-specific rules here if necessary.
```

Claude Code officially supports this approach. Recent versions (2.1.277+) can also read `AGENTS.md` directly under certain conditions.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs



**Recommended size:** 30–80 lines for permanent instructions. Anthropic officially recommends staying below 200 lines.

# **2. TokenEconomizer for Desktop Applications**

[Official GitHub repository](https://github.com/microsoft/TokenEconomizer?utm_source=chatgpt.com)

## **Common preparation**

Run once in your system terminal:

```
mkdir -p ~/tools
cd ~/tools
git clone https://github.com/microsoft/TokenEconomizer.git
```

Requirements: Git and Python 3.10+.

## **Claude Code Desktop**

### **Installation**

Open Claude Desktop → **Code** → select your local project.

Enter these commands in the Claude Code prompt, replacing the path with your actual absolute path:

```
/plugin marketplace add /absolute/path/to/TokenEconomizer
/plugin install tokeneconomizer@tokeneconomizer
```

Alternatively, use **+ → Plugins → Browse plugins** after registering the marketplace.

Select **User scope** to enable it across all projects. Start a new session.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **Initialization**

```
/tokeneconomizer:status
/tokeneconomizer:toolprune refresh-catalog
```

### **Usage**

```
/tokeneconomizer:status
/tokeneconomizer:config
/tokeneconomizer:microskills
/tokeneconomizer:toolprune
```

## **Codex Desktop**

### **Installation**

Register the marketplace in your system terminal:

```
codex plugin marketplace add ~/tools/TokenEconomizer
```

Then:

1. Restart Codex Desktop.
2. Open **Plugins Directory**.
3. Select the `tokeneconomizer` marketplace.
4. Install TokenEconomizer.
5. Review and approve its hooks.
6. Start a new session.

OpenAI officially supports installing local marketplace plugins through its desktop application.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://developers.openai.com\&sz=32)

OpenAI Developers+1



If the marketplace is unavailable in the desktop interface, try installing through the terminal:

```
codex plugin add tokeneconomizer@tokeneconomizer
```

### **Usage**

Enter these commands in the Codex prompt:

```
$tokeneconomizer:status
$tokeneconomizer:config
$tokeneconomizer:microskills
$tokeneconomizer:toolprune
```

## **3. Recommended TokenEconomizer settings**

| Mechanism    | Default | Recommendation |
| ------------ | ------- | -------------- |
| Tool pruning | ON      | ON             |
| Loop guard   | ON      | ON             |
| Micro-skills | OFF     | Initially OFF  |

## **4. Check statistics without consuming model tokens**

**Claude Code:**

```
~/.tokeneconomizer/bin/te --host claude status
```

**Codex:**

```
~/.tokeneconomizer/bin/te --host codex status
```

Run these commands from your project directory.

**Important limitations:**

- Desktop plugin installation is officially supported, but Microsoft's TokenEconomizer documentation primarily verifies CLI workflows. Full desktop compatibility is not independently confirmed.
- These instructions assume local desktop sessions, not cloud sessions.
- Do not delete the cloned TokenEconomizer repository.
- TokenEconomizer works automatically once its hooks are functioning.

**Official references:**

- [Claude Code instruction files](https://code.claude.com/docs/en/memory?utm_source=chatgpt.com)
- [Claude Code plugin installation](https://code.claude.com/docs/en/plugins/install?utm_source=chatgpt.com)
- [Codex context optimization](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra?utm_source=chatgpt.com)
- [TokenEconomizer installation and usage](https://github.com/microsoft/TokenEconomizer/blob/main/plugin/README.md?utm_source=chatgpt.com)
