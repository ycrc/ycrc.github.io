# Local coding agents on Bouchet

YCRC provides **secure AI coding assistance for Bouchet using a locally hosted LLM with popular coding-agent interfaces**. Code and prompts sent to the model are processed locally without being sent to external AI providers.

The `local-coding-agents` module provides four coding-agent interfaces backed by the same YCRC-hosted model, currently Qwen3.8-Flash-Next. The agents run within a YCRC-configured security boundary while retaining access to common HPC development workflows.

To use, start a session in the [agent partition](aicodingtools.md#the-agent-partition) and:

```bash
module load local-coding-agents
```

## Choosing an agent

All four interfaces use the same local model. They differ primarily in how they plan work, interact with tools, and present results.

| Agent | Description |
| --- | --- |
| Pi | Fast and flexible. Recommended for most users. |
| Copilot | Consistent and structured. |
| Codex | Precise and task-focused. |
| Claude | Thorough and exploratory, but generally slower. |

> **YCRC administrators:** currently use the Claude harness only. Additional administrator-specific configurations are under development.

You can switch between interfaces without changing the underlying model or local-inference architecture.

## Getting started

Coding agents must run on a compute node. Start a session in the [agent partition](aicodingtools.md#the-agent-partition), then load the module:

```bash
module load local-coding-agents
```

Start the agent you want to use:

```bash
pi
```

or:

```bash
copilot
codex
claude
```

No account or API key with Anthropic, OpenAI, GitHub, or another commercial AI provider is required for these local agents.

Python, `pip`, and `pytest` are available inside the agent environment, so agents can run a project's tests directly (for example `python -m pytest`).

### If the agent reports that the model does not exist

YCRC occasionally updates the hosted model. A session that was started before an update may report that its model does not exist or is unavailable. Exit the agent and start it again (after `module load local-coding-agents` in a new shell); new sessions always use the current model.

### Busy periods

The model is shared by all users. When several people are using it at once, each user can have a limited number of requests in progress at a time; additional requests from the same user wait their turn, which can make a session with many parallel subagents slower. Your own scripts that [call the model directly](hosted-model-api.md) share this allowance, but can use at most three quarters of it, so a running batch job does not stall your agent sessions. In rare cases of very heavy use, a request may be refused with a "too many concurrent requests" message; the agents retry automatically.

## Reasoning effort

The model reasons before each answer, which helps it follow instructions reliably over long sessions. By default it reasons briefly, which keeps responses fast.

More reasoning gives the model more opportunity to work through difficult problems before answering. It increases response time and can generate substantially more output, which is usually unnecessary for routine coding work. Less reasoning, or none, makes simple tasks faster.

There are two ways to adjust it:

1. **For a session:** set the reasoning effort in the interface.
2. **For an individual task:** Claude and Pi can delegate that task to a separate reasoning agent.

### Set reasoning effort for a session

Each interface has its own setting:

| Interface | At startup | During a session |
| --- | --- | --- |
| Pi | `pi --thinking high` (`off`, `minimal`, `low`, `medium`, `high`, `xhigh`) | Shift+Tab cycles the level for the session; to keep a level as your default, choose it in Pi's thinking-level selector and press Ctrl+S |
| Claude | `claude --effort high` (`low`, `medium`, `high`, `max`) | `/effort` |
| Codex | `codex -c model_reasoning_effort=high` (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`) | `/model` |
| Copilot | `copilot --reasoning-effort high` (`low`, `medium`, `high`, `xhigh`) | |

The model has three reasoning levels, so neighboring settings may behave the same: `low` and `minimal` give brief reasoning, `medium` and `high` give more, and `xhigh` and `max` give the most. In Pi and Codex, `off` and `none` turn reasoning off.

Higher effort is most useful for tasks such as:

- Debugging behavior with a non-obvious cause
- Reasoning about an algorithm, numerical method, or statistical approach
- Planning a complicated multi-step refactor
- Checking work where a subtle mistake could be costly

For routine editing, file navigation, simple commands, and short questions, lower effort is usually faster and more appropriate.

### Delegate an individual task

Claude and Pi can use a different reasoning mode for an individual delegated task without changing the rest of the session.

Two managed agents are available:

| Agent | Purpose |
| --- | --- |
| `deep-reasoning` | Works through a difficult problem using extended reasoning |
| `quick-task` | Handles simple work with the default, brief reasoning |

How you access them depends on the interface:

| Interface | How to use a managed agent |
| --- | --- |
| Claude | Ask for `deep-reasoning` or `quick-task` directly, or let Claude select one automatically when appropriate. |
| Pi | Ask for `deep-reasoning` or `quick-task` explicitly. Pi does not select them automatically. |

For example:

```text
Use the deep-reasoning agent to work out why this job is being preempted.
```

The delegated task runs in its own context and returns its conclusion to the main session.

This works in either direction:

```text
Normal session
  └─ deep-reasoning → extended reasoning for one difficult task
```

or:

```text
High-effort session
  └─ quick-task → default reasoning for one routine task
```

This can be more efficient than raising the effort for an entire session when only part of the work benefits from it.

## Where agents can run

Start the agent in a **non-hidden subdirectory** of an allowed storage location, such as your home, project, scratch, or approved PI storage.

For example:

```bash
mkdir -p ~/my-analysis
cd ~/my-analysis
pi
```

The module will refuse to start from locations that do not meet its security requirements. Coding agents should not run on login nodes.

These restrictions limit the agent to the files and directories needed for your work and reduce unintended access to credentials, unrelated projects, and other users' data.

### Reading other directories

To let the agent read a directory outside the one you started it in, such as shared reference data, add `--bind` when starting it:

```bash
pi --bind /path/to/reference-data
claude --bind /path/to/data1,/path/to/data2
```

Your groups' `shared` directories (for example `/nfs/roberts/project/<group>/shared`) are available automatically, so they don't need `--bind`. When the agent starts, it prints a `Binding read-only:` line for each directory it can read this way.

Bound directories are read-only: the agent can read them but writes its results to the directory you started it in.

## HPC tools and workflows

The local agents are configured to work with common Bouchet workflows, including:

- Slurm job submission and monitoring
- Software modules
- Conda environments
- R and user-installed R packages
- Git and common command-line development tools
- Internet access, for example to install packages or clone repositories

Each command run by a coding agent starts in a fresh shell. Environment changes such as `module load`, `conda activate`, `export`, and `cd` therefore do not persist into the agent's next command. The agents are provided with YCRC-specific instructions for handling these workflows correctly.

For example, commands that depend on a module should load the module and run the program in the same shell command:

```bash
module load R/<version> && Rscript analysis.R
```

### Images

All four agents can read images, such as a screenshot of an error, a plot, or a figure from a paper. Save the image in the directory you started the agent in (or a directory added with `--bind`) and refer to it by its path, for example "Look at `results/loss.png` and tell me why training stalled." The agent can also view plots it creates itself. Large images use part of the conversation's context.

## Running an agent in a batch job

Each agent can also run a single task without interaction and exit, so you can run it from a batch job or a shell script:

| Agent | Non-interactive command | Machine-readable output |
| --- | --- | --- |
| Claude | `claude -p "task"` | `--output-format json` |
| Pi | `pi -p "task"` | `--mode json` |
| Codex | `codex exec "task"` | `--json` |
| Copilot | `copilot -p "task"` | `--output-format json` (one JSON object per line) |

Run batch agents in the `agent` partition, starting from the same kind of directory as an interactive session. Batch jobs count toward the partition's limit of 2 running sessions:

```bash
#!/bin/bash
#SBATCH --job-name=agent-task
#SBATCH --partition=agent
#SBATCH --mem=8G
#SBATCH --time=2:00:00

module load local-coding-agents
cd ~/my-analysis

claude -p "Run analysis.py on data.csv, fix any errors, and summarize the results in results.md"
```

In non-interactive mode the agent cannot ask you for approval. Actions that YCRC's policy would normally ask you about are refused, and the agent continues without them. Review what it changed when the job finishes.

Claude's JSON output includes a `total_cost_usd` field. It is Claude Code's estimate at commercial prices; using the YCRC-hosted model costs nothing.

Starting an agent takes a few seconds, so running an agent once per item is slow for large datasets. To process many items with the model, call it from your own code instead; see [Scripting with the YCRC-hosted model](hosted-model-api.md).

## Security and privacy

The local coding-agent environment is designed to give agents useful access to your research workflow without exposing everything your normal login account can access.

Important protections include:

- **Local AI inference.** Prompts and code sent to the model are processed by a YCRC-hosted model rather than a commercial AI provider.
- **Restricted filesystem visibility.** The agent sees its intended working area and selected directories required for supported tools rather than your unrestricted home and shared storage.
- **Credential protection.** Sensitive locations such as SSH credentials are not made available to the agent, and the launcher removes inherited environment variables that may contain credentials or tokens.
- **Shared storage protection.** The agent is restricted from browsing other users' project, scratch, or PI storage simply because your normal account may have group read access.
- **Read-only shared software.** YCRC-managed software under `/apps` is available for use but cannot be modified by the agent.
- **YCRC-specific policies.** The agents receive centrally managed instructions describing Bouchet storage, Slurm, GPU, module, Conda, and R policies.

The security boundary is implemented independently of the language model. The model is not relied upon to remember which parts of the cluster it should or should not access.

Use of the YCRC-hosted model is subject to its [acceptable use rules](hosted-model-api.md#acceptable-use).

## Using coding agents safely

Within its allowed environment, a local coding agent can take many of the same actions you would take in a terminal, including changing files, running programs, installing user software, accessing the network, and interacting with Slurm. This autonomy is intentional.

See [AI Coding Agents](aicodingtools.md#coding-agent-risks) for the risks that apply to coding agents generally. The local module is designed to reduce the agent's access to sensitive or unrelated parts of the cluster, but you should still review important changes, use version control when appropriate, and maintain backups of important data.

## Local agents versus commercial agents

The local module does **not** use the commercial models associated with the Pi, Copilot, Codex, or Claude interfaces. Those programs are being used as coding-agent interfaces to YCRC's locally hosted model.

If you specifically need a commercial model, see [Commercial Coding Agents](commercial-coding-agents.md) for information about YCRC's sandboxed commercial-agent beta and its different data-security considerations.
