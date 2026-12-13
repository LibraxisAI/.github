<p align="center">
  <img src="./assets/hero.png" alt="LibraxisAI — Local-first inference, Apple Silicon MLX, and clinical AI infrastructure." width="100%">
</p>

---

**LibraxisAI** is the mother engineering organization behind [Vetcoders](https://github.com/vetcoders) and [Loctree](https://github.com/Loctree). We build local-first inference engines, Apple Silicon MLX runtimes, open quantized weights, and clinical AI infrastructure designed to run on your own hardware — fast, auditable, and without cloud lock-in.

## What we build

On-device LLMs, VLMs, and speech pipelines for Apple Silicon — from low-level Swift/Metal runtimes and speculative decoding engines to standalone desktop studios and self-hosted inference servers.

<img src="./assets/stack-diagram.svg" alt="weights (hf) → mlx-swift-lm → mlx-audio → mtplx / omlx → local apps" width="100%">

## Flagship repositories

| Repository | Stack | What it does |
| --- | --- | --- |
| [**`mlx-swift-lm`**](https://github.com/LibraxisAI/mlx-swift-lm) | Swift · MLX | Native Apple Silicon LLM & VLM runtime in Swift (`MLXServiceContract`, guided generation, Whisper + vision) |
| [**`mlx-audio-swift`**](https://github.com/LibraxisAI/mlx-audio-swift) | Swift · MLX | Modular Swift SDK for on-device audio & speech processing with MLX |
| [**`mtplx-engine`**](https://github.com/LibraxisAI/mtplx-engine) | Python · MLX | Native Multi-Token Prediction (MTP) speculative decoding on Apple Silicon with zero external drafter ([mtplx.com](https://mtplx.com)) |
| [**`lu-mlx`**](https://github.com/LibraxisAI/lu-mlx) | TypeScript · MLX | All-in-one local AI desktop studio: chat, image & video generation, and coding agent — no Docker, no cloud ([locallyuncensored.com](https://locallyuncensored.com)) |
| [**`mlx-batch-server`**](https://github.com/LibraxisAI/mlx-batch-server) | Python · MLX | High-performance Apple Silicon MLX server with continuous batching, `/v1/responses` API, and VLM support |
| [**`omlx`**](https://github.com/LibraxisAI/omlx) | Python · MLX | Continuous-batching MLX inference server with SSD KV caching managed from the macOS menu bar ([omlx.ai](https://omlx.ai)) |
| [**`vllm-metal`**](https://github.com/LibraxisAI/vllm-metal) · [**`vllm-swift`**](https://github.com/LibraxisAI/vllm-swift) | Python · Swift | Apple Silicon Metal & `mlx-swift` hardware plugins for vLLM |

## Open weights on Hugging Face

We publish **43+ ready-to-run Apple Silicon MLX checkpoints** at [**huggingface.co/LibraxisAI**](https://huggingface.co/LibraxisAI) — including GPTQ-Hessian Q4/Q8 Whisper Large v3 / Turbo speech models, Polish BIGOS clinical LoRA checkpoints, and quantized Qwen / Gemma MLX builds.

## Evolution

<img src="./assets/timeline.svg" alt="LibraxisAI timeline · 2024 → today" width="100%">

## Family

- **builder lab** — [Vetcoders](https://github.com/vetcoders) · clinical systems (Vista), ClipDo, Pensieve, Codescribe, practical agent tools
- **sister** — [Loctree](https://github.com/Loctree) · structural code intelligence (`loct`), session memory (`aicx`), and the Vibecrafted operator surface

## Contact

- **General & partnerships** — [contact@libraxis.ai](mailto:contact@libraxis.ai)
- **Web** — [libraxis.com](https://libraxis.com)
- **Weights** — [huggingface.co/LibraxisAI](https://huggingface.co/LibraxisAI)
- **Security** — see [SECURITY.md](https://github.com/LibraxisAI/.github/blob/main/SECURITY.md)

## License

Per-repo. Most open-source inference tools and SDKs use **MIT** or **Apache 2.0**; some platform components use **BSL 1.1**. Check each repository's `LICENSE` file before using.

---

<p align="right">
  <sub>Warszawa, PL · Local-First Inference · © 2024–2026 LibraxisAI</sub>
</p>
