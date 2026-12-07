# Agentic AI Workshop

This workshop introduces AI agents and shows how to use them for research computing workflows on Yale's clusters. You will practice launching an agent on Bouchet, guiding its work, and checking its actions and results.

## Learning Goals

By the end of the workshop, you will be able to:

- Explain how coding agents work and how they differ from chatbots.
- Launch a YCRC-provided coding agent on a compute node.
- Guide an agent with project context, instructions, and reusable skills.
- Review agent actions and validate code, analyses, and results.
- Protect research data and make agent-assisted workflows reproducible.

## Get Started on Bouchet

Coding agents must run on a compute node, not a login node. The workshop uses the `agent` partition and the `local-coding-agents` module.

1. Request an allocation on the `agent` partition:

	```bash
	salloc -p agent --mem=8G -t 4:00:00
	```

	The workshop exercises do not require a GPU.

2. Load the module and start the agent. 

	```bash
	module load local-coding-agents
	claude
	```

## Workshop Exercises

The exercise repository contains five hands-on activities:

- **Troubleshoot a Slurm job:** inspect error logs, explain why a batch job failed, and propose a fix.
- **Explore permission modes:** compare how agent modes control file edits and command execution.
- **Improve a prompt:** compare a vague request with one that specifies context, constraints, and expected output.
- **Create a plotting skill:** use reusable project instructions to make consistent scientific figures.
- **Run a research workflow:** analyze and plot daily temperature data, then review the assumptions and results.

Follow the `README.md` in each exercise directory. Work through one exercise at a time. For current partition limits, available interfaces, and security details, see [Local Coding Agents on Bouchet](../ai/local-coding-agents.md) and [AI Coding Agents](../ai/aicodingtools.md).

## Useful Links

- [Workshop Slides](https://docs.google.com/presentation/d/1gvbLGmVaRYoLe_dyqfiBS7H3DXO_QmIWqKgaeoLCN2U/edit?slide=id.h73631fc8041d2f49_1_121#slide=id.h73631fc8041d2f49_1_121)

- [Hands-on Exercise Repository](https://github.com/ycrc/workshop_agenticAI)

- [Slash Commands Cheat Sheet](https://drive.google.com/file/d/1WVQx0V94ideY1bY6K869b3BhDhC-NxiR/view?usp=drive_link)

