<img src="./assets/horizonte.png" width="100%" alt="Abimael Silva — software engineering and AI research in Mossoró, RN, Brazil">

# Abimael Silva

**AI Training & Systems Engineer** · Mossoró, RN, Brazil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-1f2937?style=flat-square&labelColor=111827&logo=linkedin&logoColor=e6edf3)](https://www.linkedin.com/in/abimeel-silva-61741b372/)
[![X](https://img.shields.io/badge/X-Follow-1f2937?style=flat-square&labelColor=111827&logo=x&logoColor=e6edf3)](https://x.com/Abimaelsilva140)
[![Repositories](https://img.shields.io/badge/GitHub-Repositories-1f2937?style=flat-square&labelColor=111827&logo=github&logoColor=e6edf3)](https://github.com/abimaeltech?tab=repositories)

I build the systems that train language models: data curation, tokenization, pre-training, supervised fine-tuning, preference alignment, reinforcement learning with verifiable rewards, parameter-efficient adaptation, quantization, evaluation, and training stability.

Founder and CEO of **Mentes Inovadoras School**. I develop applications for schools, study how to distribute AI inference across networked computers, and research knowledge graphs as a way to trace the relations behind a scientific hypothesis.

## AI Training Suite

A public collection of focused training-systems repositories. [`synthesis`](https://github.com/abimaeltech/synthesis) orchestrates synthetic-data generation, training, and teacher-student distillation across the pipeline.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
  <img alt="AI Training Suite Architecture" src="./assets/architecture-dark.svg" width="100%">
</picture>

The architecture diagram is an SVG image, so browser translation never reflows or clips its labels.

| Repository | Stage | Description |
| --- | --- | --- |
| [`synthesis`](https://github.com/abimaeltech/synthesis) | Orchestration | Synthetic data, Transformer training, and teacher-student distillation with resumable runs. |
| [`dataset-foundry`](https://github.com/abimaeltech/dataset-foundry) | Data | MinHash/SimHash dedup, quality filtering, benchmark decontamination, and sequence packing. |
| [`token-lab`](https://github.com/abimaeltech/token-lab) | Tokenization | Custom BPE training, Portuguese and code fertility analysis, and under-trained token detection. |
| [`pretrain-lite`](https://github.com/abimaeltech/pretrain-lite) | Pre-training | PyTorch Transformer engine with RoPE, RMSNorm, SwiGLU, GQA, and atomic checkpoints. |
| [`sft-forge`](https://github.com/abimaeltech/sft-forge) | SFT | Chat templates, assistant-only loss masking, leak-free packing, and domain perplexity reports. |
| [`align-kit`](https://github.com/abimaeltech/align-kit) | Alignment | DPO, ORPO, SimPO, and KTO with reward-margin and KL telemetry. |
| [`rlvr-gym`](https://github.com/abimaeltech/rlvr-gym) | RLVR | GRPO with verifiable rewards from math, JSON-schema, and code verifiers. |
| [`lora-bench`](https://github.com/abimaeltech/lora-bench) | PEFT | LoRA, rsLoRA, and DoRA profiling, plus linear/TIES merging and post-merge regression checks. |
| [`quant-lab`](https://github.com/abimaeltech/quant-lab) | Quantization | INT8/INT4 post-training quantization with calibration, error metrics, and latency measurement. |
| [`eval-harness-mini`](https://github.com/abimaeltech/eval-harness-mini) | Evaluation | Deterministic pass@k, structured-output checks, and checkpoint regression diffs. |
| [`train-sentinel`](https://github.com/abimaeltech/train-sentinel) | Stability | Loss-spike, gradient, NaN, and dead-neuron monitoring with checkpoint-rollback alerts. |

## Engineering Standards

- **Python 3.11+** packages with a `src/` layout and a console-script CLI.
- **CPU-verifiable** implementations in PyTorch, NumPy, and the standard library.
- **Reproducible runs**: seeded configs, manifests, and resumable checkpoints.
- **Verification gate**: behavioral tests, `ruff` linting, and formatting.

## Selected Projects

| Project | Focus | Summary |
| --- | --- | --- |
| [`coexum`](https://github.com/abimaeltech/coexum) | Distributed computing | Simulates how an orchestrator distributes inference tasks across computers on a network. |
| [`monitoramento-escolar2-0`](https://github.com/abimaeltech/monitoramento-escolar2-0) | Education | Next.js and TypeScript prototype for student registration, kiosk image comparison, and entry-log review. |
| [`LLMQUIMERA`](https://github.com/abimaeltech/LLMQUIMERA) | AI research | Knowledge graphs and neural networks for tracing biomedical hypotheses. [Read the PDF](https://github.com/abimaeltech/LLMQUIMERA/blob/main/LLM-Quimera.pdf). |

## Core Stack

![Python](https://img.shields.io/badge/Python-1f2937?style=flat-square&labelColor=111827&logo=python&logoColor=e6edf3)
![PyTorch](https://img.shields.io/badge/PyTorch-1f2937?style=flat-square&labelColor=111827&logo=pytorch&logoColor=e6edf3)
![NumPy](https://img.shields.io/badge/NumPy-1f2937?style=flat-square&labelColor=111827&logo=numpy&logoColor=e6edf3)
![TypeScript](https://img.shields.io/badge/TypeScript-1f2937?style=flat-square&labelColor=111827&logo=typescript&logoColor=e6edf3)
![JavaScript](https://img.shields.io/badge/JavaScript-1f2937?style=flat-square&labelColor=111827&logo=javascript&logoColor=e6edf3)
![React](https://img.shields.io/badge/React-1f2937?style=flat-square&labelColor=111827&logo=react&logoColor=e6edf3)
![Next.js](https://img.shields.io/badge/Next.js-1f2937?style=flat-square&labelColor=111827&logo=nextdotjs&logoColor=e6edf3)
![FastAPI](https://img.shields.io/badge/FastAPI-1f2937?style=flat-square&labelColor=111827&logo=fastapi&logoColor=e6edf3)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2937?style=flat-square&labelColor=111827&logo=postgresql&logoColor=e6edf3)
![Supabase](https://img.shields.io/badge/Supabase-1f2937?style=flat-square&labelColor=111827&logo=supabase&logoColor=e6edf3)
![Docker](https://img.shields.io/badge/Docker-1f2937?style=flat-square&labelColor=111827&logo=docker&logoColor=e6edf3)
