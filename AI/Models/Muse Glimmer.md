---
title: Muse Glimmer 1.5
description: Otevřený multimodální model Muse Glimmer 1.5 (30B) od Meta — architektura, kontext, benchmarky, kvantizace a spuštění.
created: 2026-12-19
updated: 2026-12-19
---

Muse Glimmer 1.5 je otevřený multimodální model od Meta Superintelligence Labs, vydaný v prosinci 2026 pod licencí Apache 2.0. Cílí na lokální a kódovací agenty, volání nástrojů a práci se screenshoty a dokumenty. Údaje vycházejí z [model card na Hugging Face](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) (staženo 19. 12. 2026).

## Přehled

| Vlastnost | Hodnota |
|---|---|
| Parametry | ~29.6B celkem (vč. vision enkodéru), dense — všechny aktivní |
| Kontext | 1M+ tokenů |
| Vstup / výstup | Text, obraz, video → text (bez audia) |
| Knowledge cutoff | 2026-02-28 |
| Licence | Apache 2.0 + Muse Glimmer 1.5 Usage Policy |

:::note
Kromě licence platí samostatná Usage Policy a model card uvádí, že model není určen osobám mladším 18 let.
:::

## Architektura

- **Transformer:** 52 vrstev, hidden size 6656, FFN 19 968 (SwiGLU), slovník 202 048 tokenů
- **Attention:** vzor 3× lokální + 1× globální, sliding window 2048, gated attention, GQA 32 query / 2 KV hlavy
- **Vision:** [Perception Encoder](https://arxiv.org/abs/2504.13181) ViT-G/14 (~1.8B, zmrazený), až 4096 vizuálních tokenů na obrázek

## Benchmarky

Vybrané výsledky z model card:

| Benchmark | Glimmer 1.5 | Srovnání |
|---|---|---|
| AA Intelligence Index v5.0.2 | 34 | Glimmer 1.0: 6, Qwen4-35B-A3B: 25 |
| DeepSWE v1.1 | 74.1 | Qwen4-35B-A3B: 63.0 |
| Terminal-Bench 4.1 | 34.9 | Qwen4-35B-A3B: 21.2 |
| OSWorld v2.1 | 32.1 | Qwen 3.8-27B: 22.4 |
| MMMU Pro | 80 | — |

Slabší je ve faktické znalosti (AA-Omniscience −5.9). Další srovnání modelů viz [Benchmarks](../benchmarks).

## Kvantizace

- **BF16** — plné váhy v hlavním repozitáři
- **NVFP4** — pro GPU NVIDIA Blackwell, průměrná ztráta přesnosti ~1.3 %
- **INT4 (W4A8)** — pro HW s nativním INT8 (Apple M5+, starší NVIDIA, AMD/Intel, CPU), ztráta ~2.0 %
- **GGUF** — komunitní a oficiální varianty pro llama.cpp, LM Studio a Jan
- **DFlash-2 drafter** — hlavy pro speculative decoding (BF16, INT4, NVFP4)

4bitové varianty jsou podle model card určené pro spotřební HW s 24–32 GB paměti.

## Spuštění

Doporučené vzorkování: `temperature=1.0`, `top_p=0.95`, `top_k=64`. Hloubku uvažování určuje `reasoning_effort` (`low`, `medium`, `high`, `xhigh`; výchozí `xhigh`).

```bash
# vLLM
pip install vllm
vllm serve meta-models/Muse-Glimmer-1.5-30B

# Docker Model Runner
docker model run hf.co/meta-models/Muse-Glimmer-1.5-30B

# muse-inference (lokální server od Meta)
uv pip install muse-inference
muse-inference pull glimmer_1_5
muse-inference serve
```

Model lze načíst i přes Transformers (`AutoModelForMultimodalLM`) nebo SGLang.
