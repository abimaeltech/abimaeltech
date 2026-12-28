<img src="./assets/horizonte.png" width="100%" alt="Abimael Silva — software engineering and AI research in Mossoró, RN, Brazil">

# Abimael Silva

**AI Training & Systems Engineer** · Mossoró, RN, Brazil

I build the systems that train language models: data curation, tokenization, pre-training, supervised fine-tuning, preference alignment, reinforcement learning with verifiable rewards, parameter-efficient adaptation, quantization, evaluation, and training stability.

I am the founder and CEO of **Mentes Inovadoras School**. I develop applications for schools, study how to distribute AI inference across networked computers, and research knowledge graphs as a way to trace the relations behind a scientific hypothesis.

[LinkedIn](https://www.linkedin.com/in/abimeel-silva-61741b372/) · [X](https://x.com/Abimaelsilva140) · [All repositories](https://github.com/abimaeltech?tab=repositories)

## AI Training Suite

The suite is a public collection of focused training-systems repositories covering orchestration and each stage of the stack. [`synthesis`](https://github.com/abimaeltech/synthesis) orchestrates synthetic-data generation, training, and teacher distillation across the pipeline.

## Architecture

```mermaid
flowchart TB
    SYN["synthesis: training and distillation orchestration"]

    subgraph S1["1. Data"]
        DF["dataset-foundry"]
    end
    subgraph S2["2. Tokenization"]
        TL["token-lab"]
    end
    subgraph S3["3. Pre-training"]
        PL["pretrain-lite"]
    end
    subgraph S4["4. SFT"]
        SF["sft-forge"]
    end
    subgraph S5["5. Alignment / RLVR"]
        AK["align-kit"]
        RG["rlvr-gym"]
    end
    subgraph S6["6. LoRA / Quantization"]
        LB["lora-bench"]
        QL["quant-lab"]
    end
    subgraph S7["7. Eval / Stability"]
        EH["eval-harness-mini"]
        TS["train-sentinel"]
    end

    SYN -.-> S1
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

Data flows from curation through tokenization, pre-training, and SFT. Alignment and RLVR feed adaptation and quantization, with evaluation and stability checks at the end of the run. `synthesis` coordinates training and distillation across those stages.

## Repositories

| Repository | Pipeline stage | Description |
| --- | --- | --- |
| [`synthesis`](https://github.com/abimaeltech/synthesis) | Orchestration | Synthetic-data generation, Transformer training, and teacher-to-student distillation, with paired sampling experiments and resumable runs. |
| [`dataset-foundry`](https://github.com/abimaeltech/dataset-foundry) | Data | LLM training-data curation: MinHash/SimHash deduplication, quality filtering, benchmark decontamination, and sequence packing. |
| [`token-lab`](https://github.com/abimaeltech/token-lab) | Tokenization | Custom BPE tokenizer training, multilingual fertility analysis for Portuguese and code, and under-trained token detection. |
| [`pretrain-lite`](https://github.com/abimaeltech/pretrain-lite) | Pre-training | Modern Transformer pre-training engine in PyTorch with RoPE, RMSNorm, SwiGLU, GQA, and atomic checkpoints. |
| [`sft-forge`](https://github.com/abimaeltech/sft-forge) | SFT | Supervised fine-tuning with chat templates, assistant-only loss masking, leak-free packing, and domain perplexity reports. |
| [`align-kit`](https://github.com/abimaeltech/align-kit) | Alignment | Preference optimization in PyTorch: DPO, ORPO, SimPO, and KTO, with reward-margin and KL telemetry. |
| [`rlvr-gym`](https://github.com/abimaeltech/rlvr-gym) | RLVR | GRPO with verifiable rewards from deterministic math, JSON-schema, and code verifiers. |
| [`lora-bench`](https://github.com/abimaeltech/lora-bench) | PEFT | LoRA, rsLoRA, and DoRA profiler for memory and throughput, plus linear/TIES adapter merging and post-merge regression checks. |
| [`quant-lab`](https://github.com/abimaeltech/quant-lab) | Quantization | Post-training INT8/INT4 per-channel and per-group quantization with activation calibration, error metrics, and latency measurement. |
| [`eval-harness-mini`](https://github.com/abimaeltech/eval-harness-mini) | Evaluation | Deterministic checkpoint evaluation with pass@k, structured-output checks, and regression diffs between checkpoints. |
| [`train-sentinel`](https://github.com/abimaeltech/train-sentinel) | Stability | Training-stability monitor for loss spikes, gradient explosions, NaNs, dead neurons, and checkpoint-rollback alerts. |

## Engineering practice

The suite is built as systems software that can be inspected and rerun on a CPU.

- **Python 3.11+** with clean packaging, a `src/` layout, and a console-script CLI for each package.
- **CPU-verifiable implementations** in PyTorch, NumPy, and the standard library, with the training math written in the open.
- **Reproducible CLI and API design**: seeded runs, explicit configs, manifests, and resumable checkpoints.
- **Testing and static checks** as the verification gate: behavioral tests, `ruff` linting, and formatting.

## Other work

| Project | Focus | Summary |
| --- | --- | --- |
| [`coexum`](https://github.com/abimaeltech/coexum) | Distributed computing | Prototype that simulates how an orchestrator distributes inference tasks across computers on a network. |
| [`monitoramento-escolar2-0`](https://github.com/abimaeltech/monitoramento-escolar2-0) | Education | Next.js and TypeScript prototype for student registration, kiosk image comparison, and entry-log review. |
| [`LLMQUIMERA`](https://github.com/abimaeltech/LLMQUIMERA) | AI research | Research proposal on knowledge graphs and neural networks for tracing biomedical hypotheses. [Read the PDF](https://github.com/abimaeltech/LLMQUIMERA/blob/main/LLM-Quimera.pdf). |

## Stack

Python · PyTorch · NumPy · TypeScript · JavaScript · React · Next.js · FastAPI · PostgreSQL · Supabase · Docker
