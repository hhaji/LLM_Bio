# Shortcuts and Special Commands in Claude
These are **keyboard shortcuts and special commands in Claude Code**, primarily used when working with Claude inside a terminal.

Some shortcuts in your slide are outdated. I checked them against the current Claude Code documentation.

## **1. Overview of the commands**

| Command       | Function                          | Current status     |
| ------------- | --------------------------------- | ------------------ |
| `Shift + Tab` | Switch permission modes           | Available          |
| `#`           | Save an instruction to memory     | Removed            |
| `!`           | Execute a Bash command directly   | Available          |
| `@`           | Add a file or folder to context   | Available          |
| `Esc`         | Interrupt Claude                  | Available          |
| `Esc` twice   | Rewind the conversation or code   | Available          |
| `--resume`    | Resume a previous session         | Available          |
| `Ctrl + R`    | Search previous prompts           | Changed from slide |
| `/vibe`       | Not a documented standard command | Unverified         |
| `Ctrl + O`    | Display detailed transcript       | Available          |

## **2. Detailed explanation with examples**

### **1.&#x20;**`Shift + Tab`**&#x20;— Change permission mode**

You can control how independently Claude is allowed to modify your code.

Pressing `Shift + Tab` cycles between available permission modes.

**Manual mode (**`default`**)**

Claude requests approval for actions that require permission.

**Accept Edits mode (**`acceptEdits`**)**

Claude can automatically approve file edits.

**Plan mode (**`plan`**)**

Claude investigates your code and prepares a plan without implementing changes.

Additional modes, such as `auto` and `bypassPermissions`, may be available depending on your configuration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



For example, you ask Claude:

```
Refactor my training pipeline and add cross-validation.
```

In manual mode, Claude may ask permission before editing files. In Accept Edits mode, it can modify files without asking each time. In Plan mode, it first investigates and proposes an implementation.

You can also start Claude directly in Plan mode:

```
claude --permission-mode plan
```

### **2.&#x20;**`#`**&#x20;— Create a memory**

In older versions, you could use `#` to save a permanent instruction.

For example:

```
# Always use PyTorch instead of TensorFlow.
```

Claude would save the instruction in a memory file.

However, this shortcut was removed in Claude Code version **2.0.70** in December 2025.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



Now you can simply tell Claude:

```
Add the following instruction to CLAUDE.md:
Always use PyTorch instead of TensorFlow.
```

There are two important locations:

| File                  | Scope                                |
| --------------------- | ------------------------------------ |
| `~/.claude/CLAUDE.md` | Instructions for all your projects   |
| `./CLAUDE.md`         | Instructions for the current project |

You can also use:

```
/memory
```

to access and manage memory files.

**Difference from&#x20;**`settings.json`**:** `CLAUDE.md` provides instructions to the AI, whereas `settings.json` controls Claude Code's configuration, permissions, environment variables and other settings.

### **3.&#x20;**`!`**&#x20;— Enter Bash mode**

This allows you to execute Linux or macOS terminal commands directly inside Claude Code, without asking Claude to execute them.

For example:

```
! ls -la
```

```
! git status
```

```
! nvidia-smi
```

```
! python train.py
```

The interesting feature is that **the command output is automatically added to Claude's context**, so Claude can analyze the results.

For example, you can execute:

```
! python train.py
```

If an error occurs, Claude can see the error and help you fix it.

You

`! python train.py`

Terminal output

ModuleNotFoundError: No module named 'torch'

Claude

PyTorch is missing from your Python environment. Check which virtual environment is currently active.

The command is executed directly under your authority, without requiring Claude's approval.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs



### **4.&#x20;**`@`**&#x20;— Add a file or folder to context**

This is particularly useful when working on large projects.

Suppose your project has the following structure:

**ML_Project/**

src/

model.py

train.py

evaluation.py

data/

README.md

You can write:

```
Explain the architecture in @src/model.py
```

Or reference multiple files:

```
Compare @src/train.py and @src/evaluation.py
```

Or reference an entire directory:

```
Review @src/ and identify potential bugs.
```

When you type `@`, Claude Code provides file path autocomplete.

The advantage is that you explicitly identify which files Claude should focus on rather than relying entirely on Claude to locate them.

### **5.&#x20;**`Esc`**&#x20;— Interrupt Claude**

Imagine that you ask Claude to refactor your entire project, but you notice that it is taking the wrong approach.

Press:

`Esc`

Claude interrupts its current operation, and you can provide a new instruction:

```
Do not modify the model architecture.
Only modify the training function.
```

**Important:** Pressing `Esc` does not automatically undo changes that Claude has already made.

### **6. Double&#x20;**`Esc`**&#x20;— Rewind history**

Press `Esc` twice when the prompt is empty to open the rewind menu.

This allows you to return to an earlier checkpoint.

Example conversation history

1. Analyze the original model.
2. Add cross-validation.
3. Change the loss function.
4. Modify the model architecture.
5. The new architecture produces incorrect results.

**Rewind to checkpoint 3**

Return to the state before changing the architecture.

Depending on the available checkpoint options, you can restore code, restore the conversation, restore both, or summarize from a previous message.

However, not all external changes or Bash operations can be undone through checkpointing.

#### `--resume`**&#x20;— Continue a previous session**

If you close Claude Code and want to continue working later, use the following command in your terminal:

```
claude --resume
```

Or simply:

```
claude -r
```

This allows you to select a previous session.

To continue the most recent conversation in the current directory:

```
claude --continue
```

Or:

```
claude -c
```

You can also use `/resume` from inside Claude Code.

### **7.&#x20;**`Ctrl + R`**&#x20;— Search previous prompts**

Your slide says that this shortcut enables verbose output. However, its current function is to search your prompt history.

For example, suppose you previously asked Claude:

```
Implement stratified five-fold cross-validation.
```

Press `Ctrl + R` and type:

```
cross-validation
```

Claude Code searches your previous prompts.

**For verbose output, use&#x20;**`Ctrl + O`**&#x20;instead.**

This displays the detailed transcript, including tool calls and execution information.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs



### **8.&#x20;**`/vibe`**&#x20;— Vibe coding**

This appears to be an older demonstration command or an Easter egg. I could not verify it as a supported command in the current official documentation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.ty1er.com\&sz=32)

Ty1er: Playbook for Systems Admin+1



Vibe coding generally refers to describing what you want in natural language and allowing the AI to handle the implementation.

For example:

```
Build a complete machine learning pipeline with
Optuna hyperparameter optimization, cross-validation,
MLflow logging, and performance visualization.
```

You do not need a special command to do this.

## **3. Other useful Claude Code commands**

For programming and machine learning projects, I would also recommend learning these:

| Command        | Function                                         |
| -------------- | ------------------------------------------------ |
| `/init`        | Generate a project `CLAUDE.md`                   |
| `/memory`      | Manage persistent instructions and memories      |
| `/clear`       | Start with a fresh conversation context          |
| `/compact`     | Summarize the conversation to free context space |
| `/context`     | Inspect context window usage                     |
| `/model`       | Switch between available Claude models           |
| `/plan`        | Enter planning mode                              |
| `/permissions` | Manage tool permissions                          |
| `/diff`        | Review code modifications                        |
| `/rewind`      | Return to a previous checkpoint                  |
| `/agents`      | Manage specialized subagents                     |
| `/mcp`         | Manage MCP servers                               |
| `/config`      | Configure Claude Code                            |
| `/keybindings` | Customize keyboard shortcuts                     |
| `/help`        | Display available commands and help              |

## **4. Recommended workflow**

For a complex Python or machine learning project, I recommend the following sequence:

`/init`

Initialize project instructions

`@src/`

Identify the relevant source files

`/plan`

Analyze the problem and design a solution

**Review and approve the plan**

**Accept Edits mode**

Implement the approved solution

`! pytest -v`

Execute tests and analyze results

`/diff`

Review all modifications

**Git commit**

Save the verified implementation

For research code, especially, I recommend **Plan mode before implementation** rather than immediately allowing Claude to modify everything.

Official documentation:

- [Interactive mode and keyboard shortcuts](https://code.claude.com/docs/en/interactive-mode?utm_source=chatgpt.com)
- [Claude Code commands](https://code.claude.com/docs/en/commands?utm_source=chatgpt.com)
- [Memory and CLAUDE.md](https://code.claude.com/docs/en/memory?utm_source=chatgpt.com)
- [CLI reference](https://code.claude.com/docs/en/cli-reference?utm_source=chatgpt.com)
