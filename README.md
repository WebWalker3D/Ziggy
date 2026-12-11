# Ziggy

**Small model. Deep specialization. Evidence-driven engineering.**

[![Base model](https://img.shields.io/badge/base-Qwen3--1.7B-5865F2)](https://huggingface.co/Qwen/Qwen3-1.7B)
[![License](https://img.shields.io/badge/license-CPAL--1.0-blue)](LICENSE)
[![Quantum Leap](https://img.shields.io/badge/ecosystem-Quantum%20Leap-2563eb)](https://github.com/WebWalker3D/Quantum-Leap)
[![Status](https://img.shields.io/badge/status-experimental%20training-orange)](#development-status)

Ziggy is a compact, domain-specialized AI being developed by **Blaine Bouvier** for the Quantum Leap networking ecosystem. Built on Qwen3-1.7B, Ziggy is intended to become a locally deployable installation assistant, diagnostic specialist, host optimizer and networking research agent.

The objective is not to build another general-purpose chatbot or to compete with frontier models on broad benchmarks. It is to teach a small model to understand Quantum Leap deeply enough to investigate real failures, make evidence-backed recommendations and eventually design, test and refine new networking mechanisms.

> The goal is not just to teach Ziggy what Quantum Leap is. It is to teach Ziggy how to engineer within Quantum Leap.

## Development status

**Active experimental training — December 11, 2026.** This repository establishes the standalone Ziggy project. Training infrastructure and curated material currently live in [Quantum Leap Core](https://github.com/WebWalker3D/Quantum-Leap-Core/tree/main/training). Experimental adapters are being evaluated. No qualified Ziggy checkpoint, standalone inference runtime or production-ready autonomous agent is being released here yet.

| Property | Design |
| --- | --- |
| Base model | [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) |
| Parameter budget | 1.7 billion; larger models are outside the current deployment target |
| Training | Domain-focused supervised fine-tuning and LoRA experiments |
| Knowledge scope | Quantum Leap, Shard-Rush, Core, Quantum Content Server and related networking engineering |
| Deployment target | Local, resource-conscious inference on ordinary hosts; exact requirements remain to be measured |
| Tool strategy | Deterministic utilities, source inspection, structured diagnostics and optional REA |
| Research objective | Novel, implementable protocol designs supported by reproducible evidence |

## Why 1.7B?

Quantum Leap is intended to run on diverse systems, not just machines with large dedicated AI accelerators. Ziggy should be practical for the people deploying the protocol, without requiring a frontier-model subscription or excessive local memory.

Rather than increasing parameter count to compensate for every weakness, Ziggy is being trained to recognize which problems require external evidence or exact computation. Arithmetic belongs in deterministic calculators; configuration validity belongs in executable planners; protocol claims belong in versioned source and tests.

The small model must learn to select those tools, supply accurate inputs, interpret their results and identify when it lacks enough evidence. Compact deployment and useful capability per training token take priority over generic benchmark scores. CPU-only inference and quantized deployment are targets, not yet qualified performance claims.

## What Ziggy is being trained to do

| Area | Intended capability |
| --- | --- |
| Installation | Select components, validate deployment plans, identify prerequisites and prevent conflicting configurations. |
| Troubleshooting | Diagnose handshake, transfer, trust, content-serving and runtime failures using source and observed evidence. |
| Host optimization | Interpret CPU, memory, storage and network measurements; propose bounded, reversible tuning. |
| Protocol engineering | Reason about transport state, framing, scheduling, flow control, congestion, resource limits and interoperability. |
| Data delivery | Understand Shard-Rush, incremental manifests, verified-block recovery, delta transfers and proposed model-streaming mechanisms. |
| Content serving | Understand QCS/QLHttp framing, limits, runtime adapters and deployment dependencies. |
| Security | Respect authenticated session invariants, replay protection, cryptographic limits and explicit authorization. |
| Investigation | Use structured tools to inspect authorized local artifacts and reconcile conflicting claims with evidence. |
| Research | Invent mechanisms, quantify tradeoffs, produce falsifiable experiments and revise designs based on results. |

These are curriculum and deployment objectives, not a claim that a single trained checkpoint already satisfies every requirement.

## An engineering model, not a documentation chatbot

Ziggy's training emphasizes an iterative research method:

1. **Identify:** Establish a concrete limitation using the current implementation and measurements.
2. **Invent:** Propose a mechanism that addresses the limitation rather than merely restating existing features.
3. **Challenge:** Examine failure modes, security invariants, ownership, resource bounds and compatibility.
4. **Calculate:** Use deterministic tools to evaluate costs, limits and expected gains.
5. **Experiment:** Specify a bounded, reproducible test with a baseline and correctness oracle.
6. **Refine:** Revise or abandon the design when the evidence contradicts it.

The training program includes failed approaches as well as successful ones. A persuasive explanation is not a substitute for a working mechanism. Novelty relative to Quantum Leap is also distinct from novelty relative to existing networking research.

Research directions include adaptive stream aggregation, verified-block scheduling, congestion control, session overhead reduction, incremental manifest construction, verified model streaming and failure recovery. Proposed mechanisms must be distinguished from existing protocol features. Improvements must not silently weaken authentication, integrity, authorization, congestion fairness or resource bounds.

## Training philosophy

Ziggy's supervised curriculum is built around Quantum Leap material rather than large, unrelated coding or general-purpose instruction datasets. The training pipeline uses pinned source revisions, source-reviewed examples, executable witnesses, exact tokenizer accounting, assistant-only labels, length-aware batching and targeted coverage replay.

The program measures the untouched base model before training and evaluates candidates separately for factual accuracy, tool decisions, evidence reconciliation, exact inputs, final-answer fidelity, engineering design and authorization. New examples address diagnosed failures rather than repeating entire corpora indiscriminately.

For the public preparation snapshot, corpus inventory, reproduction commands and evaluation methodology, see the [training program](https://github.com/WebWalker3D/Quantum-Leap-Core/blob/main/training/README.md). The repository's checked-in preparation documentation and current experimental training runs may represent different development stages.

### Preliminary experimental results

The following are reported development-run observations as of December 11, 2026, not independent benchmarks or final qualification results.

| Evaluation | Stock Qwen3-1.7B | Experimental Ziggy |
| --- | ---: | ---: |
| Select verified evidence over a conflicting draft | 0/72 | 68/72 |
| Select the worksheet and transcribe exact inputs | 0/72 | 72/72 |
| Complete the offline worksheet-to-answer workflow | Not reported | 72/72 |
| Unaided calculations, best sweep checkpoint | Not reported | 5/72 |

The offline worksheet-to-answer result was reported for a single 1.7B adapter across all 72 cases: selecting the worksheet, extracting inputs, and preserving the verified output in the final answer. The worksheet itself performs deterministic computation.

Other rows may represent different checkpoints. These results do not establish unified model competence, production reliability or unseen-task generalization. Development suites have been used repeatedly to guide training. Independent sealed evaluation and deployment-model regression testing remain necessary. The run has also exposed weaknesses in valid-plan acceptance, exact framing limits, retention across training rounds, unaided arithmetic and authorization decisions.

## Tools and evidence

The intended deployment architecture keeps the model separate from authority to execute operations:

- Ziggy identifies what information or computation it needs.
- A host-controlled tool interface validates the requested operation, inputs and authorization.
- Deterministic utilities or approved analysis tools produce bounded evidence.
- Ziggy interprets the result, distinguishes observations from inferences and recommends the next action.
- Changes are subject to explicit operator policy, validation and rollback requirements.

The model must never be the sole enforcement mechanism for permissions or cryptographic invariants. Model-generated shell text, artifact contents and tool output are not authority to perform operations.

### REA — Reverse Engineer Anything

[REA](https://rea.tools) is an optional supporting investigation capability. Quantum Leap Core already contains a [structured REA bridge](https://github.com/WebWalker3D/Quantum-Leap-Core/blob/main/docs/REA.md) for bounded inspection of authorized local artifacts, including ELF dependencies, Rust binary metadata, hardening indicators, static JavaScript graphs and optional configured decompilation providers.

Ziggy is being trained to select the smallest decisive inspection, connect observations to the correct version and target, acknowledge incomplete coverage and verify proposed corrections. Source code and existing tests take precedence when they provide the answer more directly.

The bridge is not a complete Ziggy inference host or an unrestricted execution interface. REA is optional, separately installed and subject to explicit configuration.

## Quantum Leap ecosystem

| Project | Role |
| --- | --- |
| [Quantum Leap](https://github.com/WebWalker3D/Quantum-Leap) | Experimental post-quantum-protected transport and networking tools |
| [Shard-Rush](https://github.com/WebWalker3D/Shard-Rush) | Verified, sharded and incremental data transfer |
| [Quantum Content Server](https://github.com/WebWalker3D/QLHttp-Server) | Native QLHttp content serving |
| [Quantum Leap Core](https://github.com/WebWalker3D/Quantum-Leap-Core) | Distribution, host management, calibration and Ziggy training infrastructure |
| **Ziggy** | Specialized local AI for the operation and development of the ecosystem |

The long-term vision is for Ziggy to support the entire lifecycle: install Quantum Leap, understand the host, diagnose failures, recommend measured improvements and contribute experimentally supported protocol designs.

## Roadmap

- Consolidate installation, source-grounded reasoning, diagnostics, deterministic tool workflows, design and authorization into a single qualified 1.7B candidate.
- Evaluate unfamiliar problem formulations and independently prepared, held-out protocol engineering tasks.
- Train and test complete bounded REA investigations against real, authorized artifacts.
- Qualify quantized local inference, memory footprint, latency and tool-runtime requirements on representative hosts.
- Integrate Ziggy into Quantum Leap Core as an optional local model-driven assistant without replacing deterministic validation or granting unrestricted privileges.
- Release reproducible model artifacts with base-model provenance, evaluation results, known limitations and applicable notices.
- Evaluate original networking proposals using independent baselines, simulations and controlled network experiments before considering adoption.

## Getting started

Ziggy's standalone distribution is still in development. To explore the existing curriculum, CPU preparation pipeline and experimental training runner, start with [Quantum Leap Core's training guide](https://github.com/WebWalker3D/Quantum-Leap-Core/blob/main/training/README.md). For current Core installation and diagnostics, see the [Core README](https://github.com/WebWalker3D/Quantum-Leap-Core).

There is no Ziggy installation command or model download in this repository yet. Core's existing deterministic calibration agent is not Ziggy, and installing Core does not automatically install a trained Ziggy model.

## Limitations

Ziggy is an experimental small-model research project. It can misunderstand source code, choose incorrect tools, hallucinate implementation details and propose unsafe or unworkable changes. A trained model is not a security boundary, and model output is not proof of protocol correctness. No claims of production readiness, independent security audit, general networking expertise or demonstrated novel inventions are made at this stage.

## License

Ziggy's original project materials are released under the [Common Public Attribution License Version 1.0 (CPAL-1.0)](LICENSE).

**Ziggy by Blaine Bouvier**  
Copyright (c) 2026 Blaine Bouvier.

The upstream [Qwen3-1.7B base model](https://huggingface.co/Qwen/Qwen3-1.7B) is distributed under Apache-2.0. [REA](https://github.com/morluto/rea) and other third-party components retain their respective licenses. CPAL-1.0 applies to Ziggy's original covered material and does not replace upstream license obligations. Future model and adapter distributions will include applicable provenance, licensing and notices.

---

**Ziggy — built to understand, investigate and improve Quantum Leap.**
