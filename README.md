# Vintage LLMs

Vintage LLMs is a local workbench that serves 25 public historical-era language models behind one OpenAI-compatible API and one dashboard. Their knowledge cut-offs range from the 15th century to 2024, in English, French/Latin, German and Classical Chinese. It renders one question into the right prompt for each model, translates it into the model's language and period, and checks every answer for fit to the model's own era and for knowledge from after its cut-off. All 25 models loaded and answered through five loader adapters, with 0 disabled.

## In short

- 25 third-party historical-era models plus 1 controller model, served through 5 loader adapters.
- A 35B controller model fitted on one 24 GB card: 22.14 GB as a llama.cpp GGUF, against about 68 GB across three cards under transformers.
- Anachronism stop-list of 258 dated terms (grown from 158); the 158-term version gave 3 true marks and 0 false on 24 real answers.
- 21 controller tools defined once and shared by an MCP server and a local tool-calling loop.

<p align="center"><img src="figures/vram_and_latin.png" width="85%" alt="VRAM of the 35B controller under transformers and llama.cpp, and LatinGPT cross-entropy on three Latin texts."></p>
<p align="center"><em>VRAM of the 35B controller under transformers and llama.cpp, and LatinGPT cross-entropy on three Latin texts.</em></p>

## What it does

- **One API for different checkpoints:** `GET /v1/models` and `POST /v1/chat/completions` over standard Hugging Face folders, locally converted checkpoints, a nanochat checkpoint, ChronoGPT and a Baichuan-based model.
- **Prompt rendering:** per-model chat, continuation or raw prompts from three YAML profiles.
- **Translation:** the question is translated into each model's language with a period register, and answers are translated back into Russian.
- **Era-fit judging:** a five-criterion rubric (coherence, era fit, cut-off purity, genre fit, confident fabrication), scored 1 to 5. Rubric version 3 fixed an earlier fault where the judge confused era fit with archaism.
- **Anachronism detection in two passes:** a stop-list of 258 terms, then a second pass.
- **Dashboard:** a single-file HTML dashboard.

## Architecture

- `server.py` (FastAPI): OpenAI-compatible endpoints, the five adapters (`hf`, `converted`, `nanochat`, `chrono`, `baichuan`) and a model manager with per-card placement, pinning and LRU unloading.
- Run engine (`runs_db.py`, `runs_core.py`, `runs_api.py`, `runs.py`): database with 7 tables, one queue and one worker, time estimates that learn from measured load and generation times, server-sent events, and a CLI.
- Controllers: `tools.py` defines each tool once; `mcp_server.py` exposes them over MCP and `qwen_controller.py` runs a local tool-calling loop.
- Controller model: a Qwen3.6-35B-A3B GGUF (UD-Q4_K_M) under llama.cpp in its own environment, behind a small HTTP service as a separate llama.cpp service on one card.
- Judging: `judge.py`, `criteria/default.yaml` (rubric version 3) and `anachronisms.yaml`.

## Results

| Result | Value |
|---|---|
| Vintage models working, none disabled | 25 |
| Behaviour categories confirmed by real output | 25 of 25 |
| Controller VRAM, transformers vs llama.cpp GGUF | about 68 GB on 3 cards vs 22.14 GB on 1 card |
| TongGu vs WenyanGPT cross-entropy on the same classical Chinese paragraph | 1.395 vs 3.690 nats |
| LatinGPT cross-entropy: Caesar / Vulgate / Cicero | 0.40 / 1.06 / 0.86 nats |
| Stop-list (158 terms) on 24 real answers | 3 true marks, 0 false |
| Stop-list (258 terms) on 20 classical Latin answers | 0 false marks |
| Judge era fit for the modern control model | 1 before, 5 under rubric v3 |
| Run time estimate after self-measurement | 11.8 s estimated, 11 s actual |
| Pinned model, cold vs warm request | 21.5 s vs 0.9 s |
| 5 models on 5 adapters with two cards busy | 5 answered, 0 errors (after a fix; 4 and 1 before) |
| Non-blocking `ask` vs `wait_run` for 10 models | 0.02 s vs 88.6 s |

The three true stop-list marks came from TongGu (Classical Chinese) answers that used modern terms against its cut-off.

## Status and limitations

- No model was trained in this project; all weights are third-party public checkpoints, some converted locally to a loadable format.
- Model weights and the controller environment are not redistributed and must be downloaded or converted again. Without them the server and dashboard start, but no model loads; a GPU smoke test of this copy is pending.
- There is no unit-test suite. Verification is done by scripts that need the model weights and by recorded live checks in the stage reports.
- Package versions are not pinned in a lock file.
- Open issues: the controller needs a manual unload before judging when its card holds leftovers; the stop-list has not had a large false-positive stress test; Latin coverage is thin; pass-2 highlighting can be coarse.
- The server binds to the local machine by default and has no authentication.

## Licence

The served models are third-party checkpoints under their own licences, which are not recorded in the project; check each model's own card before use. The dashboard uses the Inter font (third-party). No model weights are included.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
