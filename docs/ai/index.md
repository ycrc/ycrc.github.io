# AI at the Yale Center for Research Computing

This section documents supported workflows for running large language models and related AI tools on YCRC resources.

This documentation builds on existing YCRC documentation, including:

- Interactive and GUI interfaces: [Open OnDemand Remote Desktop](../clusters-at-yale/access/ood.md)
- Resource Scheduling (Interactive and Batch): [Slurm job scheduling](../clusters-at-yale/job-scheduling/index.md)
- Available Programs on YCRC systems: [software modules](../applications/modules.md)
- Resource Monitoring for Users: [Jobstats](../clusters-at-yale/job-scheduling/jobstats.md)

Most of these topics are covered in our Intro to HPC workshop and its [training video](https://www.youtube.com/watch?v=Wvao_o1ACBQ). New to Bouchet? The [Open WebUI assistant](open-webui.md#new-to-the-cluster) can also walk you through them on your own account.

## Scope

Covered workflows:

- Open-source inference using Hugging Face and Ollama
- Interactive usage via OpenWebUI, Terminals, and Jupyter Lab
- Calling the YCRC-hosted model from your own scripts and batch jobs
- GPU monitoring using Jobstats
- Multi-GPU usage on a single node
- Yale-managed access to closed-source models via Clarity
- Local and commercial AI coding-agent workflows and security guidance
- Fast batch inference and model serving with vLLM
- Resource recommendations
- Free Resources for Massive Scale Workflows

Future workflows:

- Retrieval-Augmented Generation (RAG)
- Fine-tuning and training

## Navigation guidance

Use the pages below based on your workflow and questions:

- **Where should my workflow run? What are some beginner tips about using LLMs on YCRC systems?**  
  See [Available Resources and Recommendations](resources.md) for guidance on clusters, GPU characteristics, and workflow placement.

- **Are my GPUs actually being used? Have I received an email from Jobstats about not using a GPU?**  
  See [GPU Monitoring with Jobstats](gpu-jobstats.md) for how to validate GPU utilization and memory usage.

- **I want to use Ollama, the YCRC recommended tool for inference**  
  See [Ollama](ollama.md) for supported usage and multi-GPU considerations.

- **I want structured practice and validation examples**  
  See [Exercises](exercises.md) for examples on using Ollama in Jupyter Notebooks.

- **I want to use Hugging Face**  
  See [Hugging Face](huggingface.md) for supported environment setup and AI workflows.

- **I want to call an LLM from my own scripts or batch jobs, without setting up a model or requesting GPUs**  
  See [Scripting with the YCRC-hosted model](hosted-model-api.md) for using the YCRC-hosted model with the OpenAI or Anthropic Python packages.

- **I want to run many prompts quickly or serve a model with an OpenAI-compatible API**  
  See [vLLM](vllm.md) for installation, batch inference, and serving a model in a Slurm job.

- **I want to use multiple GPUs**  
  See [Multi-GPU Usage in Miniconda Environments](miniconda-multigpu.md) for instructions and common issues.

- **I need more GPUs than the H200s and other GPUs available on YCRC systems**
  See [National AI Research Resource](nairr.md) for information about national free resources (with an application submission) for AI-focused research or
  research using AI tools.

- **I need access to closed-source models, but I want to make sure my data is secure (Claude, etc.)**  
  See [Clarity API](clarity.md) for Yale-managed access and usage guidance.

- **I want to use an AI coding agent**  
  See [AI Coding Agents](aicodingtools.md) to choose between YCRC-hosted local inference and commercial coding agents and to review coding-agent risks.

- **I want my coding-agent prompts and code processing to stay local to YCRC**  
  See [Local Coding Agents on Bouchet](local-coding-agents.md) for Pi, Copilot, Codex, and Claude interfaces backed by a YCRC-hosted model.

- **I want to use a commercial coding model**  
  See [Commercial Coding Agents](commercial-coding-agents.md) for data-classification guidance and information about YCRC's Claude-only sandbox beta and planned Claude Enterprise service.

- **I want a browser-based, chat-style interface**  
  See [Open WebUI on Bouchet](open-webui.md) for a chat interface to the YCRC-hosted model that can look up your jobs and files, run code, and read uploaded documents.


<!-- - **Something is not behaving as expected**  
  See [Troubleshooting and Best Practices](troubleshooting.md).-->
