# Vintage LLMs
#### One question, every era.

<p align="center"><img src="figures/workbench.png" width="100%" alt="Workbench"></p>

Vintage LLMs is a local workbench that serves **25 public historical-era language models** behind one OpenAI-compatible API and one dashboard. Their knowledge cut-offs range from the 15th century to 2024, in English, French/Latin, German and Classical Chinese. One question is rendered into the right prompt for each model, translated into the model's language and period, and every answer is checked for fit to the model's own era and for knowledge from after its cut-off.

All 25 models load and answer through five loader adapters, with 0 disabled.

---

*Source code is kept private and is available on request.*

### The pieces

**One API for different checkpoints.** `GET /v1/models` and `POST /v1/chat/completions` over standard Hugging Face folders, locally converted checkpoints, a nanochat checkpoint, ChronoGPT and a Baichuan-based model.

| Adapter | Serves |
|---|---|
| `hf` | standard Hugging Face folders |
| `converted` | locally converted checkpoints |
| `nanochat` | a nanochat checkpoint |
| `chrono` | ChronoGPT |
| `baichuan` | a Baichuan-based model |

**Prompt rendering.** Per-model chat, continuation or raw prompts from three YAML profiles.

**Translation.** The question goes into each model's language with a period register; answers are translated back into Russian.

**Era-fit judging.** A five-criterion rubric (coherence, era fit, cut-off purity, genre fit, confident fabrication), scored 1 to 5. Rubric version 3 fixed an earlier fault where the judge confused era fit with archaism.

**Anachronism detection in two passes.** A stop-list of 258 terms, then a second pass.

**Model manager.** Per-card placement, pinning and LRU unloading.

**Run engine.** A database with 7 tables, one queue and one worker, time estimates that learn from measured load and generation times, server-sent events and a CLI.

**Controllers.** `tools.py` defines 21 tools once; `mcp_server.py` exposes them over MCP and `qwen_controller.py` runs a local tool-calling loop. The controller model is a Qwen3.6-35B-A3B GGUF (UD-Q4_K_M) as a separate llama.cpp service on one card.

**Dashboard.** A single-file HTML dashboard.

### Numbers

<p align="center"><img src="figures/controller_and_latin.png" width="92%" alt="Controller VRAM and Latin cross-entropy"></p>

| | |
|---|---|
| Vintage models working, none disabled | 25 |
| Behaviour categories confirmed by real output | 25 of 25 |
| Controller VRAM, transformers vs llama.cpp GGUF | about 68 GB on 3 cards vs **22.14 GB on 1 card** |
| TongGu vs WenyanGPT cross-entropy, same classical Chinese paragraph | **1.395** vs 3.690 nats |
| LatinGPT cross-entropy: Caesar / Vulgate / Cicero | 0.40 / 1.06 / 0.86 nats |
| Stop-list (158 terms) on 24 real answers | 3 true marks, 0 false |
| Stop-list (258 terms) on 20 classical Latin answers | 0 false marks |
| Judge era fit for the modern control model | 1 before, 5 under rubric v3 |
| Run time estimate after self-measurement | 11.8 s estimated, 11 s actual |
| Pinned model, cold vs warm request | 21.5 s vs 0.9 s |
| 5 models on 5 adapters with two cards busy | 5 answered, 0 errors |
| Non-blocking `ask` vs `wait_run` for 10 models | 0.02 s vs 88.6 s |

The three true stop-list marks came from TongGu (Classical Chinese) answers that used modern terms against its cut-off.

### Models and terms

All served weights are third-party public checkpoints, some converted locally to a loadable format, each under its own licence. The dashboard uses the Inter font.

*Copyright © 2026 Serghei Brinza. All rights reserved.*
