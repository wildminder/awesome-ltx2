# Awesome LTX-2

A curated list of models, text encoders, and tools for the LTX-2 video generation suite.

![ltx-logo](https://github.com/user-attachments/assets/3e5471d1-8f0c-4cce-96a5-f487919878ed)


<div align="center">

[![Telegram][telegram-shield]][telegram-url]
[![X][x-shield]][x-url]

</div>

<details>
<summary><b>Table of Contents</b></summary>

* [Apps & Tools](#apps)
* [Models](#models)
  * [Checkpoints](#checkpoints)
    * [silveroxides Quantizations (mxfp8)](#ckpt-silveroxides)
    * [Distilled LoRA](#ckpt-distilled-lora)
    * [TenStrip Distilled LoRA Experiments](#ckpt-tenstrip-distilled-lora)
    * [Spatial Upscaler](#ckpt-spatial-upscaler)
    * [Temporal Upscaler](#ckpt-temporal-upscaler)
  * [Merges](#merges)
  * [Finetunes](#finetunes)
    * [DaSiWa](#finetune-dasiwa)
    * [10Eros](#finetune-10eros)
    * [10Eros Max (MiniMax-H3 grafts)](#finetune-10eros-max-h3)
    * [Sulphur-2-base](#finetune-sulphur)
    * [PinkCherry NSFW](#finetune-pinkcherry)
    * [colinb83 NSFW (LTX-2.5 full FT)](#finetune-colinb83-nsfw)
    * [Stubelius Remix (Stuubs)](#finetune-stubelius)
    * [EllaPriest45 (model mirror)](#finetune-ellapriest45)
  * [GGUF Quantized Models](#gguf)
  * [MLX (Apple Silicon)](#mlx)
* [Text Encoders](#text-encoder)
  * [Comfy-Org Optimized Encoders](#text-encoder)
  * [Gemma-3-12b-it GGUF (stock encoder)](#enc-gemma3-gguf)
  * [Gemma-3-12b-it QAT (Lightricks)](#enc-gemma3-qat)
  * [Gemma-3-12b Abliterated](#enc-abliterated)
  * [Gemma-3-12b IT Heretic](#enc-heretic)
  * [Gemma-4-12b (LTX-2.5 Text Encoders)](#enc-gemma4)
* [Separated Components](#split)
  * [Diffusion Models (Transformer Only)](#split)
  * [VAE (Video & Audio)](#components-vae)
  * [Embedding Connectors & Text Projection](#components-embed)
  * [LTX-2.5 Diffusers Layout (Lightricks)](#components-diffusers)
  * [LTX-2.5 Diffusers Layout (Rin247 MECHA Forge quants)](#components-diffusers-quants)
  * [LTX-2.3 Diffusers Layout (VideoGym SFT)](#components-diffusers-videogym)
* [LoRA](#lora)
  * [Enchancer, special](#lora)
  * [Styles](#lora-styles)
  * [Special](#lora-special)
  * [ID-LoRA (Identity-Driven In-Context LoRA)](#lora-id-lora)
* [ComfyUI Nodes](#nodes)
  * [Custom Node Collections](#nodes)
* [LoRA Training](#training)
  * [Primary Local Training Tools](#training)
  * [Cloud Training Platforms](#training-cloud)
  * [Essential Dataset & Captioning Tools](#training-dataset)
  * [Training Requirements Summary](#training-requirements)
* [Workflow & Technical Notes](#wf)
  * [RuneXX](#wf)
  * [Lightricks](#wf-lightricks)
  * [vrgamedevgirl84](#wf-vrgamedevgirl84)
  * [TenStrip](#wf-tenstrip)
  * [CQdesign](#wf)
  * [Ydudjsb](#wf-ydudjsb)
  * [embriotapir](#wf-embriotapir)
  * [lvladikov](#wf-lvladikov)
  * [BennyDaBall](#wf-bennydaball)
  * [OrientLuna](#wf-orientluna)
  * [ComfyUI](#wf-comfyui)

</details>

<a id="intro"></a>

## Intro

* [LTX official Blog](https://ltx.io/blog)
* ComfyUI official [blogpost](https://blog.comfy.org/p/ltx-2-open-source-audio-video-ai)
* [Prompting Guide for LTX-2](https://ltx.io/model/model-blog/prompting-guide-for-ltx-2)
* [LTX-2 in ComfyUI Chattable KB](https://notebooklm.google.com/notebook/4f07f98c-75b6-4278-bde1-906f9899b60c)

<a id="apps"></a>

## ▓ Apps & Tools

### LTX2.3-Multifunctional

**LTX2.3-Multifunctional** is a desktop-optimized version of LTX that lowers GPU requirements and simplifies usage. It integrates all features including image-to-video, text-to-video, start/end frames, lip-sync, video enhancement, and image generation into a single application.

**Key Features:**
- **Lower GPU Requirements**: Only needs 24GB VRAM (vs 32GB for standard desktop version)
- **All-in-One Interface**: No complex ComfyUI workflows or error-prone nodes
- **Features**: T2V, I2V, start/end frames, lip-sync, video enhancement, image generation, LoRA support
- **Multi-Frame Insertion**: Two modes for generating long videos
- **Easy Setup**: No third-party software required, just install LTX desktop

**Downloads & Resources:**
- [HuggingFace](https://huggingface.co/dx8152/LTX2.3-Multifunctional) | [GitHub](https://github.com/hero8152/LTX2.3-Multifunctional) | [ComfyUI Node](https://github.com/supart/ComfyUI_TY_LTX_Desktop_Bridge) | [Tutorial](https://youtu.be/rM_wUogtrOU)

### O2noor LTX-2.5 Int4 Tile-Train (Beta)

**O2noor LTX-2.5 Int4 Tile-Train** is a ComfyUI node pack for **LoRA training on LTX-2.5 22B distilled** using tiled training across multiple GPUs with as little as **18 GB VRAM** per card. The base is fully self-contained quantized weights (bnb-NF4 DiT, Gemma-4-12b text encoder — run in 8-bit LLM.int8 spread over 2 GPUs during captioning only, freed for training; works on 12 GB cards).

**Downloads & Resources:**
- [Node pack (GitHub)](https://github.com/A4ax/comfyui-LTX-2.5-Tile-train-LoRa--On-multi-Gpus-low-VRAM-18-gb-Beta) | [Model weights (HF)](https://huggingface.co/o2noor/comfyui-LTX-2.5-Tile-train-LoRa-On-multi-Gpus-low-VRAM-18-gb-Beta) — includes `ltx-2.5-22b-distilled-bnb-nf4` (10.45 GB), `embeddings_processor_bf16` (6.34 GB), `gemma4-12b-with-proj-ltx-2.5-bf16` (26.26 GB), video + audio VAEs, plus int2 experimental variants

### elismasilva LTX 2 Image Custom Blocks (Modular Diffusers)

Custom [Modular Diffusers](https://huggingface.co/docs/diffusers/main/en/modular_diffusers/overview) blocks that extend **LTX 2 Image** (elismasilva's image-only LTX-2.3) with **image-to-image**, plus a unified **`AutoBlocks`** pipeline that folds t2i and i2i into one — the workflow is chosen automatically from the inputs you pass (`prompt` → text-to-image; `prompt + image` → image-to-image with optional `strength`). Code-only repo (`trust_remote_code`); loads components from the [`ltx2.3-image-base`](https://huggingface.co/elismasilva/ltx2.3-image-base) weights repo. Apache-2.0.

**Downloads & Resources:**
- [Custom blocks (HF)](https://huggingface.co/elismasilva/ltx2.3_image_custom_blocks) | Image-only checkpoints: [ltx2.3-image-comfyui](https://huggingface.co/elismasilva/ltx2.3-image-comfyui) (ComfyUI) · [ltx2.3-image-base](https://huggingface.co/elismasilva/ltx2.3-image-base) (diffusers)

### WanGP LTX-2 Model Pack (DeepBeepMeep)

The complete set of **LTX-2 / 2.3 / 2.5 weights used by [WanGP](https://github.com/deepbeepmeep/Wan2GP)** — DeepBeepMeep's low-VRAM video app (down to ~6 GB VRAM, old-GPU friendly, auto-downloads the model variant matching your architecture). **169 files, ~984 GB total**, pre-packaged so no manual ComfyUI file layout is needed.

**What's inside:**
- **Main transformers (repo root)** — LTX-2.5 22B `dev` / `distilled` in bf16 (38.0 GB), int8-convrot (19.5 GB) and nvfp4 (14.7 GB); LTX-2.3 22B `dev` / `distilled` / `distilled-1.1` bf16 (38.0 GB) plus quanto bf16-int8 (19.5 GB) and nvfp4 (13.5 GB); LTX-2 19B `dev` / `distilled` full (43.3 GB), fp8 (27.1 GB), fp4 (20.0 GB) and diffusion-model variants; `Q4_K_M` / `Q6_K` / `Q8_0` "light" GGUFs (13.0–20.6 GB)
- **Third-party audio models** — JoyAI-Echo (bf16 + quanto), Scenema, DramaBox, `ltx23_echoVid-ltxAud_surgical_fp8`, plus Kokoro TTS, Seed-VC, Whisper, HuBERT, BigVGAN, Sherpa
- **Shared / offloadable components** — video + audio embeddings connectors (bf16 / int8-convrot / nvfp4), text embedding projection, video + audio VAEs, vocoder, spatial **and** temporal upscalers x2
- **Text encoders** — **both** `gemma4-12b-ltx-v1` for LTX-2.5 (bf16 23.8 GB / int8-convrot 12.9 GB) and `gemma-3-12b-it-qat-q4_0` for LTX-2 / 2.3 (24.4 GB + quanto 13.2 GB)
- **LoRAs** — LTX-2.5 IC-LoRAs (refine-details, ingredients, **SDR-To-HDR** + its `scene-emb`, deblur, decompression, pixel-spatial-upscaler), LTX-2.3 IC-LoRAs (ingredients, in-outpainting, outpaint, refocus, uncompress, ungrade, HDR + `scene-emb`, union-control, pixel-spatial-upscaler, detailer), LTX-2 IC-LoRAs (detailer, union-control, canny/depth/pose control), `distilled-lora-450` / `-384`, celebvhq **ID-LoRAs** (LTX-2 and 2.3), Edit-Anything reference, Licon-MSR (2.3 V1/V2, 2.5 V1 + slot embeddings), VBVR-I2V, OmniNFT RL-LoRAs
- **Manifest** — [`LTX-2.5-MANIFEST.md`](https://huggingface.co/DeepBeepMeep/LTX-2/blob/main/LTX-2.5-MANIFEST.md) documents the LTX-2.5 runtime set, incl. the note that Dev/Distilled connectors are shared only after equality verification and the official NVFP4 transformer needs its own BF16 connector pair

**Downloads & Resources:**
- [WanGP (GitHub)](https://github.com/deepbeepmeep/Wan2GP) | [Model pack (HF)](https://huggingface.co/DeepBeepMeep/LTX-2)

### LTX-2 Marking (VideoSeal / PixelSeal / AudioSeal)

The **weights and configs** for the opt-in, post-hoc invisible marking used by [LTX-2](https://github.com/Lightricks/LTX-2): **PixelSeal** (VideoSeal family) for video frames and **AudioSeal** for stereo PCM. MIT licensed, `pytorch` library. This is **not** a generator model - there is nothing to run or train against it, only to download.

| File | Purpose | Size | Download |
| :--- | :--- | :---: | :---: |
| `pixelseal.pth` | PixelSeal embedder + extractor weights (256-bit payload, 256 px processing size) | 308.95 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2-Marking/resolve/main/pixelseal.pth) |
| `audioseal_generator.pth` | AudioSeal 16-bit generator (embed) | 58.81 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2-Marking/resolve/main/audioseal_generator.pth) |
| `audioseal_detector.pth` | AudioSeal 16-bit detector | 34.67 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2-Marking/resolve/main/audioseal_detector.pth) |

**How it fits together** - the LTX-2 loader (`create_markers`) requires **all five model files** (the three above plus `pixelseal.yaml`, the PixelSeal model card describing the architecture, and `videoseal_attenuation.yaml`, the JND attenuation channel map) in one directory; the code that embeds and detects lives in `packages/ltx-pipelines/src/ltx_pipelines/marking` in the [LTX-2 repo](https://github.com/Lightricks/LTX-2). The `.pth` files are PyTorch pickles - verify the SHA-256 sums printed on the model card after download.

**Enable it** with `--marker-root-path path/to/marking` on the generation, editing and text-to-audio CLIs; omit the flag to leave pixels and PCM unchanged. Video generation and the HDR paths mark video while the text-to-audio path marks only audio, and detection returns `MarkDetectResult(detected, bit_accuracy, p_value, payload)` - video marks are judged on every 8th decoded frame at `log10(p_value) < -6`, audio over the full stereo track.

◦ The marks are a **robust invisible signal**, not a cryptographic signature: a detected mark means the clip came from an LTX-2 pipeline with marking enabled, while the absence of a mark does **not** prove a clip was not generated.

### Revelio — sparse edit-map image/video editing

**Revelio** (*Fantastic Tokens and Where to Edit Them*, [arXiv:2612.11698](https://arxiv.org/abs/2612.11698)) predicts a sparse **edit map** in one forward pass, then regenerates only those latent tokens and copies the rest from the input — unedited pixels stay exact and the DiT cost follows the size of the edit. Its LTX branch, `revelio.video`, runs on the **LTX-2.5 22B distilled** transformer with the EditAnything v2 LoRA at **8 steps**; clips are fitted to 704x384, 73 frames at 24 fps (the first 3 s) and prompts are prefixed with `edit_anything: `. The released weights are two rank-64 **F32 LoRA** deltas — `predictor.safetensors` (0.81 GB, 384 A/B pairs plus a binary map head) and `executor.safetensors` (1.31 GB, 480 A/B pairs), both header-verified. The predictor runs unmerged and the executor merged by default, with the transformer in fp8 (~30 GB while editing; `bf16_weights=True` adds ~22 GB). The same repo also ships FLUX.2 Klein-9B and FLUX.1 Kontext image pipelines (not LTX). Code is Apache-2.0; the video weights are LTX-2.x derivatives and the LTX-2.5 base is gated.

**Downloads & Resources:**
- [Project page](https://chih-hao-lin.github.io/revelio-page) | [Code + ComfyUI nodes](https://github.com/chih-hao-lin/revelio) | [LTX video weights (HF)](https://huggingface.co/chih-hao-lin/revelio-ltx2-editanything) | [Demo space](https://huggingface.co/spaces/chih-hao-lin/revelio) | [ComfyUI video workflow](https://raw.githubusercontent.com/chih-hao-lin/revelio/main/workflows/revelio_video_edit.json)

<a id="models"></a>

## ▓ Models

LTX-2 models are available in various formats including full weights, transformers-only, and GGUF quantizations for efficient inference.

<a id="checkpoints"></a>

<a id="ckpt"></a>

### ▣ Checkpoints

* **[Lightricks/LTX-2](https://huggingface.co/Lightricks/LTX-2)** - Official repository.
* **[Lightricks/LTX-2.3](https://huggingface.co/Lightricks/LTX-2.3)** - Official repository (latest version).
* **[Drbaph](https://huggingface.co/drbaph/LTX-2.3-FP8)** - Quantization
* **[unsloth](https://huggingface.co/unsloth)** - Quantized dev / distilled DiTs (FP8, INT8, INT8-ConvRot) + GGUF quants

| Ver | Name | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | `dev` | ![bf16][badge-bf16] | 42.02 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-dev-transformer-bf16.safetensors) |
| **2.5** | `dev` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.50 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-dev-transformer-comfy-int8-convrot.safetensors) |
| **2.5** | `distilled` | ![bf16][badge-bf16] | 42.02 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-bf16.safetensors) |
| **2.5** | `distilled` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.50 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors) |
| **2.5** | `distilled` | ![nvfp4][badge-nvfp4] | 18.72 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-nvfp4.safetensors) |
| **2.5** | `pt` (pre-trained) | ![bf16][badge-bf16] | 46.2 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Pre-Trained/resolve/main/ltx-2.5-22b-pt-bf16.safetensors) |
| **2.5** | `distilled` | ![nvfp4][badge-nvfp4] | 22.1 GB | [![][gh-rockerBOO]](https://huggingface.co/rockerBOO/ltx-2.5-nvfp4-convrot/resolve/main/ltx-2.5-22b-distilled-transformer_nvfp4_convrot_int8.safetensors) |
| **2.5** | `dev` | ![w4a8_convrot](https://img.shields.io/badge/w4a8_ConvRot-17a2b8?style=flat-square) | 12.52 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/ltx-2.5-w4a8-convrot-int4-convrot-Winnougan-Blessing/resolve/main/diffusion_models/ltx-2.5-22b-dev-transformer-w4a8_convrot.safetensors) |
| **2.5** | `distilled` | ![w4a8_convrot](https://img.shields.io/badge/w4a8_ConvRot-17a2b8?style=flat-square) | 12.52 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/ltx-2.5-w4a8-convrot-int4-convrot-Winnougan-Blessing/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-w4a8_convrot.safetensors) |
| **2.5** | `distilled` | ![fp8][badge-fp8] | 21.03 GB | [![][gh-vonkaiser]](https://huggingface.co/vonkaiser/LTX-2.5-FP8-NVFP4/resolve/main/transformer/ltx-2.5-22b-distilled-fp8.safetensors) |
| **2.5** | `distilled` | ![nvfp4][badge-nvfp4] | 18.7 GB | [![][gh-BennyDaBall]](https://huggingface.co/BennyDaBall/LTX-2.5-22b-distilled-nvfp4-comfy/resolve/main/ltx-2.5-22b-distilled-transformer-nvfp4-comfy.safetensors) |
| **2.5** | `dev` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 15.4 GB | [![][gh-tsolful]](https://huggingface.co/tsolful/LTX_2.5_INT4_W4A8_ConvRot/resolve/main/ltx-2.5-22b-dev-transformer_W4A8_Mixed.safetensors) |
| **2.5** | `distilled` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 15.4 GB | [![][gh-tsolful]](https://huggingface.co/tsolful/LTX_2.5_INT4_W4A8_ConvRot/resolve/main/ltx-2.5-22b-distilled-transformer_W4A8_Mixed.safetensors) |
| **2.5** | `distilled` | ![fp8][badge-fp8] | 23.5 GB | [![][gh-guillaume127]](https://huggingface.co/guillaume127/LTX-2.5-FP8/resolve/main/ltx-2.5-22b-distilled-transformer-fp8_e4m3fn.safetensors) |
| **2.5** | `dev` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.64 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/diffusion_models/ltx-2.5-22b-dev-transformer-int8-convrot.safetensors) |
| **2.5** | `dev` | ![nvfp4][badge-nvfp4] | 13.57 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/diffusion_models/ltx-2.5-22b-dev-transformer-nvfp4.safetensors) |
| **2.5** | `distilled` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.64 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-int8-convrot.safetensors) |
| **2.5** | `distilled` | ![nvfp4][badge-nvfp4] | 13.57 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-nvfp4.safetensors) |
| **2.5** | `distilled` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 25.11 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.5-FP8/resolve/main/LTX-2.5-INT8-ConvRot.safetensors) |
| **2.5** | `distilled` | ![fp8][badge-fp8] | 19.06 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.5-FP8/resolve/main/LTX-2.5-FP8.safetensors) |
| **2.5** | `distilled` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 25.11 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.5-FP8/resolve/main/LTX-2.5-INT8.safetensors) |
| **2.5** | `distilled` | ![mixed-w6w4-svdq32][badge-w6w4svdq] | 14.73 GB | [![][gh-OrientLuna]](https://huggingface.co/OrientLuna/MiniMini-LTX2.5-22B/resolve/main/ltx-2.5-22b-distilled-mixed-w6w4-svdq32.safetensors) |
| | | | | |
| **2.3** | `dev` | ![bf16][badge-bf16] | 46.1 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-22b-dev.safetensors) |
| **2.3** | `dev` | ![fp8][badge-fp8] | 29.1 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3-fp8/resolve/main/ltx-2.3-22b-dev-fp8.safetensors) |
| **2.3** | `dev` | ![fp8][badge-fp8] | 29.9 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/LTX-2.3-FP8/resolve/main/ltx-2.3-22b-dev-fp8.safetensors) |
| **2.3** | `dev` | ![int8mixedrowwise][badge-int8mixedrowwise] | 29.2 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/LTX-2.3-Dev-Int8/resolve/main/ltx-2.3-22b-dev_int8mixed_rowwise.safetensors) |
| **2.3** | `dev` | ![nvfp4][badge-nvfp4] | 21.7 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3-nvfp4/resolve/main/ltx-2.3-22b-dev-nvfp4.safetensors) |
| **2.3** | `dev` | ![fp8][badge-fp8] | 29.1 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3-fp8/resolve/main/ltx-2.3-22b-dev-fp8.safetensors) |
| **2.3** | `distilled` | ![bf16][badge-bf16] | 46.1 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-22b-distilled.safetensors) |
| **2.3** | `distilled` | ![fp8][badge-fp8] | 29.5 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3-fp8/resolve/main/ltx-2.3-22b-distilled-fp8.safetensors) |
| **2.3** | `distilled` | ![fp8][badge-fp8] | 29.9 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/LTX-2.3-FP8/resolve/main/ltx-2.3-22b-distilled-fp8.safetensors) |
| **2.3** | `distilled` | ![int8tensormixed][badge-int8tensormixed] | 29.1 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/LTX-2.3-INT8/resolve/main/ltx-2.3-22b-distilled-int8tensormixed.safetensors) |
| **2.3** | `distilled` | ![nvfp4][badge-nvfp4] | 17.6 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/LTX-2.3-INT8/resolve/main/ltx-2.3-22b-distilled_transformer_only_NVFP4.safetensors) |
| **2.3** | `distilled` | ![mxfp8mixed][badge-mxfp8mixed] | 29.7 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/ltx-2.3-22b-distilled-mxfp8mixed.safetensors) |
| **2.3** | `distilled 1.1` | ![bf16][badge-bf16] | 46.1 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-22b-distilled-1.1.safetensors) |
| **2.3** | `distilled 1.1` | ![w4a8_convrot](https://img.shields.io/badge/w4a8_ConvRot-17a2b8?style=flat-square) | 16.65 GB | [![][gh-JoaoZaokk]](https://huggingface.co/JoaoZaokk/LTX-2.3-22B-distilled-1.1-W4A8-ConvRot/resolve/main/ltx-2.3-22b-distilled-1.1_w4a8.safetensors) |
| **2.3** | `distilled 1.1` | ![w4a4_convrot](https://img.shields.io/badge/w4a4_ConvRot-17a2b8?style=flat-square) | 15.37 GB | [![][gh-JoaoZaokk]](https://huggingface.co/JoaoZaokk/LTX-2.3-22B-distilled-1.1-W4A8-ConvRot/resolve/main/w4a4/ltx-2.3-22b-distilled-1.1_w4a4.safetensors) |
| **2.3** | `ltx23_srx fp8_e4m3 experimental` | ![fp8][badge-fp8] | 23.1 GB | [![][gh-SOLRICKS]](https://huggingface.co/SOLRICKS/ltx23_srx_fp8_e4m3_experimental/resolve/main/ltx23_srx_fp8_e4m3_experimental.safetensors) |
| **2.3** | `distilled` | ![fp8][badge-fp8] | 19.06 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.3-FP8/resolve/main/LTX-2.3-FP8.safetensors) |
| **2.3** | `distilled` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 19.32 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.3-FP8/resolve/main/LTX-2.3-INT8.safetensors) |
| | | | | |
| **2** | `ltx-2-19b dev` | ![bf16][badge-bf16] | 43.3 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-19b-dev.safetensors) |
| **2** | `ltx-2-19b dev` | ![fp8][badge-fp8] | 27.1 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-19b-dev-fp8.safetensors) |
| **2** | `ltx-2-19b dev` | ![fp4][badge-fp4] | 20 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-19b-dev-fp4.safetensors) |
| **2** | `ltx-2-19b distilled` | ![bf16][badge-bf16] | 43.3 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-19b-distilled.safetensors) |
| **2** | `ltx-2-19b distilled` | ![fp8][badge-fp8] | 27.1 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-19b-distilled-fp8.safetensors) |
| **2** | `ltx-2-19b distilled` | ![nvfp4][badge-nvfp4] | 20 GB | [![](https://img.shields.io/badge/szwagros-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/szwagros/ltx-2-dist-nvfp4/resolve/main/ltx-2-19b-distilled-nvfp4-fixed-calibrated.safetensors) |
| **2** | `ltx-2-19b dev` | ![fp8][badge-fp8] | 18.91 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-FP8/resolve/main/LTX-2-FP8.safetensors) |
| **2** | `ltx-2-19b dev` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 19.09 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-FP8/resolve/main/LTX-2-INT8.safetensors) |

◦ **unsloth quant rows** — pre-quantized DiTs built from the diffusers-format releases (torchao layout; loaded strictly by diffusers / Unsloth Studio — *not* ComfyUI single-file `diffusion_models/` weights). Each file is bit-identical to quantizing the dense bf16 weights on the fly, so it skips the dense load + quantize step. Repos: [LTX-2-FP8](https://huggingface.co/unsloth/LTX-2-FP8) (dev + pre-cast fp8 text encoder) · [LTX-2.3-FP8](https://huggingface.co/unsloth/LTX-2.3-FP8) (distilled + bf16 originals) · [LTX-2.5-FP8](https://huggingface.co/unsloth/LTX-2.5-FP8) (distilled; **INT8-ConvRot recommended**).

◦ **OrientLuna MiniMini-LTX2.5-22B (Mixed-W6W4 + SVDQuant r=32)** — LTX-2.5 22B distilled compressed to **14.73 GB** (`AVTransformer3DModel`, 48 blocks, `model_version 2.5.0`): **1,440 quantized layers** (`w6a8_int8` × 684 + `asym_w4a8_int8` × 756, group size 16, `convrot_groupsize` 256) with **336 rank-32 BF16 SVDQuant adapters** (`lora_A`/`lora_B`, α = 32) and 2,486 F32 scales. The `lora_A`/`lora_B` pairs are SVDQ correction factors inside the quantized weights, not a standalone LoRA. Requires the **OrbitX2V** runtime (`orbit-x2v >= 0.5.5` / [ComfyUI-OrbitX2V](https://github.com/OrientLuna/ComfyUI-OrbitX2V) `>= 0.5.5`) — stock ComfyUI `Load Diffusion Model` cannot load it. Verified on a 16 GB RTX 5060 Ti up to 1024p with the x2 spatial upscaler + tiled VAE decode; the repo also mirrors the official Gemma-4-12B INT8-ConvRot encoder (15.37 GB) and ships a [2-stage ComfyUI workflow](#wf-orientluna).

Quantized to fp8_e5m2 to support older Triton with older Pytorch on 30 series GPUs. For WangGP in Pinokio

| Ver | Name | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2** | `ltx-2-19b dev` | ![fp8_e5m2](https://img.shields.io/badge/fp8__e5m2-fe7d37?style=flat-square) | 27.1 GB | [![](https://img.shields.io/badge/progmars-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/progmars/ltx-2-19b-dev-fp8_e5m2) |


<p id="ckpt-image-ltx23" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ Image-only LTX-2.3 (text-to-image)

Image-only **LTX-2.3** checkpoints by [elismasilva](https://huggingface.co/elismasilva) — the 13B LTX-2.3 family pruned to the still-image generation path (video/audio weights removed), packaged as unified ComfyUI safetensors. Inherits the LTX Video 2 Open Source License.

| Ver | Name | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.3** | `image dev` | ![bf16][badge-bf16] | 33.61 GB | [![elismasilva][gh-elismasilva]](https://huggingface.co/elismasilva/ltx2.3-image-comfyui/resolve/main/ltx-2.3-13b-image-dev.safetensors) |
| **2.3** | `image distilled` | ![bf16][badge-bf16] | 33.61 GB | [![elismasilva][gh-elismasilva]](https://huggingface.co/elismasilva/ltx2.3-image-comfyui/resolve/main/ltx-2.3-13b-image-distilled.safetensors) |
| **2.3** | `image dev` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.81 GB | [![elismasilva][gh-elismasilva]](https://huggingface.co/elismasilva/ltx2.3-image-comfyui/resolve/main/ltx-2.3-13b-image-dev-convrot-int8.safetensors) |
| **2.3** | `image distilled` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.81 GB | [![elismasilva][gh-elismasilva]](https://huggingface.co/elismasilva/ltx2.3-image-comfyui/resolve/main/ltx-2.3-13b-image-distilled-convrot-int8.safetensors) |

<p id="ckpt-silveroxides" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ silveroxides Quantizations (mxfp8)
**Note:** The mxfp8mixed quantization requires a [custom fork](https://huggingface.co/silveroxides/LTX-2.3-Quants) of ComfyUI-Kitchen with mxfp8 support. Standard ComfyUI installations may not support this quantization format.

| Model | Quant | Size | Download |
| :--- | :--- | :---: | :--- |
| `ltx-2.3-22b-dev` | ![int8mixedtensorwise][badge-int8mixedtensorwise] | 29.2 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/ltx-2.3-22b-dev_int8mixedtensorwise.safetensors) |
| `ltx-2.3-22b-distilled` | ![int8tensormixed][badge-int8tensormixed] | 29.1 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/ltx-2.3-22b-distilled-int8tensormixed.safetensors) |
| `ltx-2.3-22b-distilled` | ![int8mixedtensorwise][badge-int8mixedtensorwise] | 29.2 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/ltx-2.3-22b-distilled-1.1_int8mixedtensorwise.safetensors) |
| `ltx-2.3-22b-distilled` | ![mxfp8mixed][badge-mxfp8mixed] | 29.7 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/ltx-2.3-22b-distilled-mxfp8mixed.safetensors) |


<p id="ckpt-distilled-lora" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ Distilled LoRA

| Ver | Rank | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | `450` | ![bf16][badge-bf16] | 8.90 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/loras/ltx-2.5-22b-distilled-lora-450-bf16.safetensors) |
| **2.5** | `450` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 5.06 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/loras/ltx-2.5-22b-distilled-lora-450-int8.safetensors) |
| **2.5** | `450` | ![nvfp4][badge-nvfp4] | 2.66 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/loras/ltx-2.5-22b-distilled-lora-450-nvfp4.safetensors) |
| **2.5** | `450` | ![bf16][badge-bf16] | 8.90 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/ltx-2.5-22b-distilled-lora-450-enhanced-n4w/resolve/main/ltx-2.5-22b-distilled-lora-450-rank_450_n4w.safetensors) |
| **2.5** | `384` | ![bf16][badge-bf16] | 7.61 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/ltx-2.5-22b-distilled-lora-450-enhanced-n4w/resolve/main/ltx-2.5-22b-distilled-lora-450-rank_384_n4w.safetensors) |
| **2.5** | `256` | ![bf16][badge-bf16] | 5.10 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/ltx-2.5-22b-distilled-lora-450-enhanced-n4w/resolve/main/ltx-2.5-22b-distilled-lora-450-rank_256_n4w.safetensors) |
| **2.5** | `256` | ![bf16][badge-bf16] | 5.10 GB | [![][gh-TheDivergentAI]](https://huggingface.co/TheDivergentAI/ltx25-distill-lora/resolve/main/ltx25_turbo_distill_8step_r256.safetensors) |
| **2.5** | `128` | ![bf16][badge-bf16] | 2.58 GB | [![][gh-TheDivergentAI]](https://huggingface.co/TheDivergentAI/ltx25-distill-lora/resolve/main/ltx25_turbo_distill_8step_r128.safetensors) |
| **2.5** | `64` | ![bf16][badge-bf16] | 1.32 GB | [![][gh-TheDivergentAI]](https://huggingface.co/TheDivergentAI/ltx25-distill-lora/resolve/main/ltx25_turbo_distill_8step_r64.safetensors) |
| **2.5** | `64` | ![bf16][badge-bf16] | 1.23 GB | [![diffusers keys][gh-lvladikov]](https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA/resolve/main/ltx25_stage1_distill_2step_rank_64_lora.safetensors) ┊ [![ComfyUI keys][gh-lvladikov]](https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA/resolve/main/ltx25_stage1_distill_2step_rank_64_lora_comfyui.safetensors) |
| **2.5** | `128` | ![bf16][badge-bf16] | 2.31 GB | [![][gh-pyros-vault]](https://huggingface.co/pyros-vault/ltx-2.5-distilled-lora-450-reduced/resolve/main/ltx-2.5-22b-distilled-lora-450-bf16_fro90_ceil128.safetensors) |
| **2.5** | `72` | ![bf16][badge-bf16] | 1.38 GB | [![][gh-pyros-vault]](https://huggingface.co/pyros-vault/ltx-2.5-distilled-lora-450-reduced/resolve/main/ltx-2.5-22b-distilled-lora-450-bf16_fro90_ceil72.safetensors) |
| **2.5** | `256` | ![bf16][badge-bf16] | 4.01 GB | [![][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/ltx-2.5-distilled-lora-450-reduced-ceil256/resolve/main/ltx-2.5-22b-distilled-lora-450-bf16_fro90_ceil256.safetensors) |
| **2.5** | `96` | ![bf16][badge-bf16] | 1.80 GB | [![][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/ltx-2.5-distilled-lora-450-reduced-ceil96/resolve/main/ltx-2.5-22b-distilled-lora-450-bf16_fro90_ceil96.safetensors) |
| **2.5** | `32` | ![bf16][badge-bf16] | 0.66 GB | [![][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/ltx-2.5-distilled-lora-450-reduced-ceil32/resolve/main/ltx-2.5-22b-distilled-lora-450-bf16_fro90_ceil32.safetensors) |
| | | | | |
| **2.3** | `384` | ![bf16][badge-bf16] | 7.61 GB | [![](https://img.shields.io/badge/Lightricks_v1-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-22b-distilled-lora-384.safetensors) ┊ [![](https://img.shields.io/badge/Lightricks_v1.1-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-22b-distilled-lora-384-1.1.safetensors) |
| **2.3** | `208` | ![bf16][badge-bf16] | 4.97 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/LTX-2.3-FP8/resolve/main/LoRA/ltx-2.3-22b-distilled-lora-resized_dynamic_rank_208_fro095_bf16.safetensors) |
| **2.3** | `159` | ![bf16][badge-bf16] | 3.83 GB | [![][gh-drbaph]](https://huggingface.co/drbaph/LTX-2.3-FP8/resolve/main/LoRA/ltx-2.3-22b-distilled-lora-resized_dynamic_rank_159_fro09_bf16.safetensors) |
| **2.3** | `111` | ![bf16][badge-bf16] | 2.74 GB | [![](https://img.shields.io/badge/Kijai_v1.1-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/loras/ltx-2.3-22b-distilled-1.1_lora-dynamic_fro09_avg_rank_111_bf16.safetensors) ┊ [![](https://img.shields.io/badge/Comfy--Org_v1.1-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Comfy-Org/ltx-2.3/resolve/main/split_files/loras/ltx_2.3_22b_distilled_1.1_lora_dynamic_fro09_avg_rank_111_bf16.safetensors) |
| **2.3** | `105` | ![bf16][badge-bf16] | 2.59 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/loras/ltx-2.3-22b-distilled-lora-dynamic_fro09_avg_rank_105_bf16.safetensors) |
| | | | | |
| **2** | `384` | ![bf16][badge-bf16] | 7.67 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-19b-distilled-lora-384.safetensors) |
| **2** | `242` | ![bf16][badge-bf16] | 4.88 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/loras/ltx-2-19b-distilled-lora-resized_dynamic_fro095_avg_rank_242_bf16.safetensors) |
| **2** | `175` | ![bf16][badge-bf16] | 3.58 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/loras/ltx-2-19b-distilled-lora_resized_dynamic_fro09_avg_rank_175_bf16.safetensors) |
| **2** | `175` | ![fp8][badge-fp8] | 1.79 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/loras/ltx-2-19b-distilled-lora_resized_dynamic_fro09_avg_rank_175_fp8.safetensors) |

◦ **Rank-reduced 2.5 builds** - the canonical source is the official `Lightricks/LTX-2.5/loras/ltx-2.5-22b-distilled-lora-450-bf16.safetensors` (8.90 GB, rank 450). The `ibyteohdear` **reduced** variants rerank that file with a factored SVD (`rerank_method: factored_svd`, source `lora_rank: 450`) and then cap the result at 32 / 96 / 256 - the `ceil` suffix is that ceiling and `fro90` the singular-value floor (same scheme as `pyros-vault`).

◦ **2-step stage-1 distill (lvladikov)** - a **rank-64 DMD2 step-distillation LoRA** for LTX-2.5 distilled, **not** a rank-reduced copy of the official rank-450 LoRA. Header-verified: 2,688 BF16 tensors = 1,344 `lora_A`/`lora_B` pairs, `rank: 64`, `alpha = rank`, `targets: video + audio + cross-modal`, `checkpoint: 12000`. It cuts **stage 1 from 8 steps to 2** (sigmas `1.0, 0.909375, 0.0`, Euler Ancestral, CFG 1, half size) for **T2V and I2V**, and must **not** be applied to the stage-2 refiner. The two files are the same LoRA in **diffusers** (`transformer.*`) and **ComfyUI** (`diffusion_model.*`) key layouts. Release candidate (training continues), trained at 576x320 / 320x576 for 5 s; the author's [four workflows](#wf-lvladikov) pair it with NVIDIA's one-step SoL-Refiner and PrunaAI's pruned VAE decoder.


<p id="ckpt-tenstrip-distilled-lora" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ TenStrip Distilled LoRA Experiments
Experimental distilled LoRAs optimized for finetunes and I2V workflows. These LoRAs avoid the issues of the massive rank 384 official LoRA which can be counterproductive with conditioned inputs and finetunes.

| Name | Rank | Mode | Size | Download |
|:---|:---:|:---|:---:|:---:|
| `distilled v1.1` | `32` | condsafe | 380 MB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments/resolve/main/ltx-2.3-22b-distilled-lora-1.1_fro90_ceil32_condsafe.safetensors) |
| `distilled v1.1` | `36` | — | 739 MB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments/resolve/main/ltx-2.3-22b-distilled-lora-1.1_fro90_ceil36.safetensors) |
| `distilled v1.1` | `52` | condsafe | 487 MB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments/resolve/main/ltx-2.3-22b-distilled-lora-1.1_fro90_ceil52_condsafe.safetensors) |
| `distilled v1.1` | `72` | condsafe | 662 MB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments/resolve/main/ltx-2.3-22b-distilled-lora-1.1_fro90_ceil72_condsafe.safetensors) |
| `distilled` | `72` | — | 1.4 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments/resolve/main/ltx-2.3-22b-distilled-lora-fro90_ceil72.safetensors) |
| `distilled v1.1` | `72` | energy | 1.72 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments/resolve/main/ltx-2.3-22b-distilled-lora-1.1_rank72_energy.safetensors) |
| `distilled v1.1` | `96` | energy | 2.28 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments/resolve/main/ltx-2.3-22b-distilled-lora-1.1_rank96_energy.safetensors) |

**Notes:**
- Lower rank LoRAs (72 and below) can be used at 1.0 strength safely for I2V first pass, with upscale pass at 0.4-0.5 strength
- `_ceil` suffix indicates the dynamic ceiling during reranking
- `_condsafe` suffix indicates cross-attention and other conditioning layers have been zeroed for better I2V compatibility
- The official rank 384 LoRA can actively dampen conditioning signals in I2V workflows; cond_safe versions work much better

[Download All LoRAs](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments)


<p id="ckpt-spatial-upscaler" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ Spatial Upscaler

Required for current two-stage pipeline implementations in this repository. Download to `COMFYUI_ROOT_FOLDER/models/latent_upscale_models` folder.

| Ver | Name | Size | Download |
| :--- | :--- | :--- | :--- |
| **2.5** | `spatial-upscaler x2 1.0` | 995.78 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) ┊ [![][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) |
| **2.3** | `spatial-upscaler x2 1.0` | 996 MB | [![][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/latent_upscale_models/ltx-2.3-spatial-upscaler-x2-1.0.safetensors) |
| **2.3** | `spatial-upscaler x2 1.1` | 996 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-spatial-upscaler-x2-1.1.safetensors) ┊ [![][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/latent_upscale_models/ltx-2.3-spatial-upscaler-x2-1.1.safetensors) |
| **2.3** | `spatial-upscaler x1.5 1.0` | 1.09 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-spatial-upscaler-x1.5-1.0.safetensors) |
| | | | |
| **2** | `spatial-upscaler x2 1.0` | 995.77 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-spatial-upscaler-x2-1.0.safetensors) |

⚠️ The official `ltx-2.3-spatial-upscaler-x2-1.0.safetensors` was **deleted upstream** from `Lightricks/LTX-2.3`; only the **ChrisColeTech** mirror still carries the 1.0 build. The upstream successor is **x2 1.1** (linked above) — the repo now ships `x1.5 1.0` and `x2 1.1` only.


<p id="ckpt-temporal-upscaler" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ Temporal Upscaler

Required for current two-stage pipeline implementations in this repository. Download to `COMFYUI_ROOT_FOLDER/models/latent_upscale_models` folder.

| Ver | Name | Size | Download |
| :--- | :--- | :--- | :--- |
| **2.5** | `temporal-upscaler x2 1.0` | 0.26 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/latent_upscale_models/ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors) ┊ [![][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/latent_upscale_models/ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors) |
| **2.3** | `temporal-upscaler x2 1.0` | 262 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-temporal-upscaler-x2-1.0.safetensors) |
| | | | |
| **2** | `temporal-upscaler x2 1.0` | 262 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2/resolve/main/ltx-2-temporal-upscaler-x2-1.0.safetensors) |

<p id="merges" align="center">══════════════════════════════════</p>

### ▣ Merges

Custom merged models combining multiple control signals or specialized configurations.

| Ver | Name | Description | Download |
| :--- | :--- | :--- | :--- |
| **2.3** | `ltx-2.3-22b-distilled-1.1-fused-union-control` | Merged model combining Canny, Depth, and Pose control signals for unified control | [![](https://img.shields.io/badge/linoyts-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/linoyts/ltx-2.3-22b-distilled-1.1-fused-union-control) |
| **2.5** | `Alpha-Gen VideoOnly48 NVFP4` | Official Alpha-Gen IC-LoRA **merged into the base weights** at strength 1.0, then structurally pruned to 48 blocks and quantized to NVFP4 with dynamic activation scales. Ships no LoRA — the matting behaviour is in the checkpoint. Ships a `provenance.json` with base/alpha SHA-256 and a full quality-vs-teacher report. | [![](https://img.shields.io/badge/mskim8584-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/mskim8584/LTX-2.5-Alpha-Gen-VideoOnly-NVFP4/resolve/main/ltx25-alpha-gen-videoonly48-merged-nvfp4-dynamic.safetensors) |

◦ **mskim8584 caveats — read `provenance.json` before trusting it.** The producer's own audit reports `"quality_accepted": false` and `"accepted": false`: whole-frame MAE 0.0059, PSNR 30.8 dB, SSIM 0.972, gradient MAE 0.0042, temporal flicker MAE 0.0034, temporal-boundary MAE 0.0416. `catastrophic_inversion_frame_count` is 0, so nothing blew up, but both the BF16 intermediate and the NVFP4 pass were explicitly marked as *not* accepted quality. The BF16 merge also required `cached_final_empty_prompt_required` conditioning and was fused on CPU. Treat as an experiment, not a drop-in replacement for the LoRA.

<p id="finetunes" align="center">══════════════════════════════════</p>

### ▣ Finetunes

Community finetuned models based on LTX-2.3 with specialized improvements and optimizations. Each finetune family may include a backbone checkpoint, low-VRAM component splits, GGUF quants, and merged or extracted LoRAs. Variant cell links go directly to the resolve/main safetensors/gguf file when a single canonical asset covers the row.

<a id="finetune-dasiwa"></a>

#### ❖ DaSiWa

High-performance LoRA-integrated checkpoint family based on LTX 2.3. Includes distilled (4-step) and non-distilled (20-30 step) variants. Recommended sampler: Euler + Simple/Normal/Linear_Quadratic.

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.3** | Distilled | `Treasurechest V1` | ![fp8][badge-fp8] | 21.02 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Distilled/FP8/v01/DasiwaLTX23Lightspeed_treasurechestV1.safetensors) |
| **2.3** | Distilled | `Solsticecoin V2` | ![fp8][badge-fp8] | 30.13 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Distilled/FP8/v03/DasiwaLTX23_solsticecoinV2-fp8.safetensors) |
| **2.3** | Distilled | `Dragonleap V4` | ![int4mixedtensorwise][badge-int4mixedtensorwise] | 18.38 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Distilled/DasiwaLTX23_dragonleapV4-INT4%20ConvRot.safetensors) |
| **2.3** | Distilled | `Dragonleap V4` | ![int8tensormixed][badge-int8tensormixed] | 27.64 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Distilled/DasiwaLTX23_dragonleapV4-INT8%20ConvRot.safetensors) |
| **2.3** | Non-Distilled | `GoldenLace V3` | ![fp8][badge-fp8] | 29.16 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/FP8/v03/DasiwaLTX23_goldenLaceV3-fp8.safetensors) |
| **2.3** | Non-Distilled | `GoldenLace V3` | ![nvfp4][badge-nvfp4] | 21.73 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/NVFP4/v03/DasiwaLTX23_goldenLaceV3-fp4.safetensors) |
| **2.3** | Non-Distilled GGUF | `GoldenLace V3` | ![Q2_K][badge-Q2_K] | 8.51 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/GGUF/v03/DasiwaLTX23_goldenLaceV3-Q2_K.gguf) |
| **2.3** | Non-Distilled GGUF | `GoldenLace V3` | ![Q3_K_M][badge-Q3_K_M] | 10.6 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/GGUF/v03/DasiwaLTX23_goldenLaceV3-Q3_K_M.gguf) |
| **2.3** | Non-Distilled GGUF | `GoldenLace V3` | ![Q4_K_M][badge-Q4_K_M] | 13.33 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/GGUF/v03/DasiwaLTX23_goldenLaceV3-Q4_K_M.gguf) |
| **2.3** | Non-Distilled GGUF | `GoldenLace V3` | ![Q5_K_M][badge-Q5_K_M] | 15.9 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/GGUF/v03/DasiwaLTX23_goldenLaceV3-Q5_K_M.gguf) |
| **2.3** | Non-Distilled GGUF | `GoldenLace V3` | ![Q6_K][badge-Q6_K] | 18.63 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/GGUF/v03/DasiwaLTX23_goldenLaceV3-Q6_K.gguf) |
| **2.3** | Non-Distilled GGUF | `GoldenLace V3` | ![Q8_0][badge-Q8_0] | 23.61 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Non-Distilled/GGUF/v03/DasiwaLTX23_goldenLaceV3-Q8_0.gguf) |

**DaSiWa extracted LoRA:**

| Build | Name | LoRA Rank | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| DMD v2 audio | `LTX2.3_DMD_v2_avgrank86_audio160_L80-D20` | 86 (audio 160) | 2.27 GB | [![DaSiWa][gh-DaSiWa]](https://huggingface.co/darksidewalker/DaSiWa-LTX2.3/resolve/main/Lora/LTX2.3_DMD_v2_avgrank86_audio160_L80-D20.safetensors) |

<p id="finetune-10eros" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ 10Eros

I2V-optimised merge using layer scaled merges at different steps. Not a straight weight merge — behaves much nicer than standard LoRA loading and respects prompts.

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.3** | Full | `10Eros v1` | ![bf16][badge-bf16] | 46.14 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1_bf16.safetensors) |
| **2.3** | Full | `10Eros v1` | ![fp8][badge-fp8] | 29.16 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1-fp8mixed_learned.safetensors) |
| **2.3** | transformer-only | `10Eros v1` | ![fp8][badge-fp8] | 29.56 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1_fp8_transformer.safetensors) |
| **2.3** | Full | `10Eros v1.2` | ![bf16][badge-bf16] | 46.14 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1.2_bf16.safetensors) |
| **2.3** | Full | `10Eros v1.2` | ![fp8][badge-fp8] | 34.33 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1.2_fp8mixed_learned.safetensors) |
| **2.3** | Full | `10Eros v1.3` | ![bf16][badge-bf16] | 46.14 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1.3_bf16.safetensors) |
| **2.3** | Full | `10Eros v1.3` | ![fp8][badge-fp8] | 29.16 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1.3_fp8mixed_learned.safetensors) |
| **2.3** | Full | `10Eros v1.4` | ![bf16][badge-bf16] | 46.14 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1.4_bf16.safetensors) |
| **2.3** | Full | `10Eros v1.4` | ![fp8][badge-fp8] | 29.16 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1.4_fp8mixed_learned.safetensors) |
| **2.3** | Full | `10Eros v1.4 DMD int8 ConvRot` | ![int8tensormixed][badge-int8tensormixed] | 29.16 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/INT8%20diffusion_models/10Eros_v1.4_DMD_int8_convrot.safetensors) |
| **2.3** | Full | `10Eros v1.5` | ![bf16][badge-bf16] | 46.14 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/10Eros_v1.5_bf16.safetensors) |
| **2.3** | Full | `10Eros v1.5 DMD int8` | ![int8tensormixed][badge-int8tensormixed] | 29.16 GB | [![CornLogic][gh-CornLogic]](https://huggingface.co/CornLogic/10EROS-INT8/resolve/main/10Eros_v1.5_DMD_INT8_checkpoint.safetensors) |
| **2.3** | transformer-only | `10Eros v1.5 DMD int8` | ![int8tensormixed][badge-int8tensormixed] | 25.03 GB | [![CornLogic][gh-CornLogic]](https://huggingface.co/CornLogic/10EROS-INT8/resolve/main/10Eros_v1.5_INT8_DMD_TFO.safetensors) |
| **2.3** | transformer-only | `10Eros v1.5 int8` | ![int8tensormixed][badge-int8tensormixed] | 25.03 GB | [![CornLogic][gh-CornLogic]](https://huggingface.co/CornLogic/10EROS-INT8/resolve/main/10Eros_v1.5_INT8_TFO.safetensors) |
| **2.3** | Full | `10Eros v1.5 fp8mixed (experimental, learned)` | ![fp8][badge-fp8] | 30.24 GB | [![LokkenJP][gh-LokkenJP]](https://huggingface.co/LokkenJP/10EROS_1.5_fp8_exp_learned/resolve/main/10Eros_v1.5_fp8mixed_experimental_learned.safetensors) |
| **2.3** | Full | `10Eros v1 INT8 ConvRot` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 23.51 GB | [![milo01][gh-milo01]](https://huggingface.co/milo01/LTX2.3-10Eros-INT8-ConvRot/resolve/main/10Eros_v1_bf16-int8.ConvRot.safetensors) |

◦ **The `10Eros Max` line is a different architecture — see [`❖ 10Eros Max (MiniMax-H3 grafts)`](#finetune-10eros-max-h3) below.** The gated `TenStrip/LTX2.3-10Eros_Version-Testing` repo despite its name holds **MiniMax-H3 (Hailuo 3)** grafts, **not** LTX-2.3 DiTs. Everything in the table above is a genuine LTX-2.3 `AVTransformer3DModel` checkpoint (`model.diffusion_model` + `vocoder` + `vae` + `audio_vae`, 23.07 B params).

◦ **`10Eros v1.5` companions** — the int8 and fp8mixed v1.5 builds live in third-party repos: [CornLogic/10EROS-INT8](https://huggingface.co/CornLogic/10EROS-INT8) (full int8 checkpoint + two transformer-only variants) and [LokkenJP/10EROS_1.5_fp8_exp_learned](https://huggingface.co/LokkenJP/10EROS_1.5_fp8_exp_learned) (fp8mixed, experimental, with a `.quantization.json` + `.sha256` sidecar).

◦ **`10Eros v1 INT8 ConvRot` mirror** — the original `bertbobson/LTX2.3-10Eros-INT8-ConvRot` repo is **no longer public** (the API returns `Invalid username or password` and it is absent from the author's model list). The row above points at the public [milo01/LTX2.3-10Eros-INT8-ConvRot](https://huggingface.co/milo01/LTX2.3-10Eros-INT8-ConvRot) mirror, which carries the identically-named file at the same byte size. Other public mirrors: [Winnougan/10Eros-INT8-Convrot](https://huggingface.co/Winnougan/10Eros-INT8-Convrot) (v1.2), [CornLogic/10EROS_1.4_Int8_ConvRot](https://huggingface.co/CornLogic/10EROS_1.4_Int8_ConvRot) and [chfm/10EROS_1.4_Int8_ConvRot](https://huggingface.co/chfm/10EROS_1.4_Int8_ConvRot) (v1.4, both).

◦ **10Eros GGUF** — vantagewithai low-VRAM quants

<details>
  <summary>vantagewithai/LTX2.3-10Eros-GGUF</summary>

[`vantagewithai/LTX2.3-10Eros-GGUF`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF) — v1

| Quant | Size | Download |
| :--- | :---: | :--- |
| ![Q3_K_M][badge-Q3_K_M] | 11.13 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q3_K_M.gguf) |
| ![Q3_K_S][badge-Q3_K_S] | 10.34 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q3_K_S.gguf) |
| ![Q4_0][badge-Q4_0] | 12.98 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q4_0.gguf) |
| ![Q4_1][badge-Q4_1] | 13.9 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q4_1.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 14.3 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 13.2 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q4_K_S.gguf) |
| ![Q5_0][badge-Q5_0] | 15.26 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q5_0.gguf) |
| ![Q5_1][badge-Q5_1] | 16.18 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q5_1.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 16.14 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 15.04 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q5_K_S.gguf) |
| ![Q6_K][badge-Q6_K] | 17.77 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q6_K.gguf) |
| ![Q8_0][badge-Q8_0] | 22.76 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-GGUF/resolve/main/10Eros_v1-Q8_0.gguf) |

</details>

<details>
  <summary>vantagewithai/LTX2.3-10Eros-1.2-GGUF</summary>

[`vantagewithai/LTX2.3-10Eros-1.2-GGUF`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF) — v1.2 — **Note:** files are named `10Eros_v1.210Eros_v1.2-…gguf` (upstream double-stamp glitch); we link verbatim.

| Quant | Size | Download |
| :--- | :---: | :--- |
| ![Q3_K_M][badge-Q3_K_M] | 11.13 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q3_K_M.gguf) |
| ![Q3_K_S][badge-Q3_K_S] | 10.34 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q3_K_S.gguf) |
| ![Q4_0][badge-Q4_0] | 12.98 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q4_0.gguf) |
| ![Q4_1][badge-Q4_1] | 13.9 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q4_1.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 14.3 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 13.2 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q4_K_S.gguf) |
| ![Q5_0][badge-Q5_0] | 15.26 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q5_0.gguf) |
| ![Q5_1][badge-Q5_1] | 16.18 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q5_1.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 16.14 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 15.04 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q5_K_S.gguf) |
| ![Q6_K][badge-Q6_K] | 17.77 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q6_K.gguf) |
| ![Q8_0][badge-Q8_0] | 22.76 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-GGUF/resolve/main/10Eros_v1.210Eros_v1.2-Q8_0.gguf) |

</details>

<details>
  <summary>vantagewithai/LTX2.3-10Eros-1.3-GGUF</summary>

[`vantagewithai/LTX2.3-10Eros-1.3-GGUF`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF) — v1.3

| Quant | Size | Download |
| :--- | :---: | :--- |
| ![Q3_K_M][badge-Q3_K_M] | 11.13 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q3_K_M.gguf) |
| ![Q3_K_S][badge-Q3_K_S] | 10.34 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q3_K_S.gguf) |
| ![Q4_0][badge-Q4_0] | 12.98 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q4_0.gguf) |
| ![Q4_1][badge-Q4_1] | 13.9 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q4_1.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 14.3 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 13.2 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q4_K_S.gguf) |
| ![Q5_0][badge-Q5_0] | 15.26 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q5_0.gguf) |
| ![Q5_1][badge-Q5_1] | 16.18 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q5_1.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 16.14 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 15.04 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q5_K_S.gguf) |
| ![Q6_K][badge-Q6_K] | 17.77 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q6_K.gguf) |
| ![Q8_0][badge-Q8_0] | 22.76 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-GGUF/resolve/main/10Eros_v1.3-Q8_0.gguf) |

</details>

<details>
  <summary>vantagewithai/LTX2.3-10Eros-1.4-GGUF</summary>

[`vantagewithai/LTX2.3-10Eros-1.4-GGUF`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF) — v1.4 (latest)

| Quant | Size | Download |
| :--- | :---: | :--- |
| ![Q3_K_M][badge-Q3_K_M] | 11.13 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q3_K_M.gguf) |
| ![Q3_K_S][badge-Q3_K_S] | 10.34 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q3_K_S.gguf) |
| ![Q4_0][badge-Q4_0] | 12.98 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q4_0.gguf) |
| ![Q4_1][badge-Q4_1] | 13.9 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q4_1.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 14.3 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 13.2 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q4_K_S.gguf) |
| ![Q5_0][badge-Q5_0] | 15.26 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q5_0.gguf) |
| ![Q5_1][badge-Q5_1] | 16.18 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q5_1.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 16.14 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 15.04 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q5_K_S.gguf) |
| ![Q6_K][badge-Q6_K] | 17.77 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q6_K.gguf) |
| ![Q8_0][badge-Q8_0] | 22.76 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-GGUF/resolve/main/10Eros_v1.4-Q8_0.gguf) |

</details>

<details>
  <summary>vantagewithai/LTX2.3-10Eros-1.5-GGUF</summary>

[`vantagewithai/LTX2.3-10Eros-1.5-GGUF`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF) — v1.5 (latest)

| Quant | Size | Download |
| :--- | :---: | :--- |
| ![Q3_K_M][badge-Q3_K_M] | 11.13 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q3_K_M.gguf) |
| ![Q3_K_S][badge-Q3_K_S] | 10.34 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q3_K_S.gguf) |
| ![Q4_0][badge-Q4_0] | 12.98 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q4_0.gguf) |
| ![Q4_1][badge-Q4_1] | 13.90 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q4_1.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 14.30 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 13.20 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q4_K_S.gguf) |
| ![Q5_0][badge-Q5_0] | 15.26 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q5_0.gguf) |
| ![Q5_1][badge-Q5_1] | 16.18 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q5_1.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 16.14 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 15.04 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q5_K_S.gguf) |
| ![Q6_K][badge-Q6_K] | 17.77 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q6_K.gguf) |
| ![Q8_0][badge-Q8_0] | 22.76 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.5-GGUF/resolve/main/10Eros_v1.5-Q8_0.gguf) |

</details>

◦ **10Eros Splits**
<details>
  <summary>per-version component split</summary>

[`vantagewithai/LTX2.3-10Eros-Split`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-Split) — v1
| Component | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Model | ![bf16][badge-bf16] | 42.01 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-Split/resolve/main/model/10Eros_v1_bf16_model.safetensors) |
| Model | ![fp8][badge-fp8] | 28.28 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-Split/resolve/main/model/10Eros_v1_fp8_model.safetensors) |
| VAE | — | 1.45 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-Split/resolve/main/vae/10Eros_v1_vae.safetensors) |
| Audio VAE | — | 364.86 MB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-Split/resolve/main/audio_vae/10Eros_v1_audio_vae.safetensors) |
| Text encoder | — | 2.31 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-Split/resolve/main/text_encoder/10Eros_v1_text_encoder.safetensors) |

[`vantagewithai/LTX2.3-10Eros-1.2-Split`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-Split) — v1.2
| Component | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Model | ![bf16][badge-bf16] | 42.01 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-Split/resolve/main/model/10Eros_v1.2_bf16_model.safetensors) |
| Model | ![fp8][badge-fp8] | 30.2 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-Split/resolve/main/model/10Eros_v1.2_fp8mixed_learned_model.safetensors) |
| VAE | — | 1.45 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-Split/resolve/main/vae/10Eros_v1.2_vae.safetensors) |
| Audio VAE | — | 364.86 MB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-Split/resolve/main/audio_vae/10Eros_v1.2_audio_vae.safetensors) |
| LoRA (bundled) | — | 662.07 MB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.2-Split/resolve/main/lora/ltx-2.3-22b-distilled-lora-1.1_fro90_ceil72_condsafe.safetensors) |

[`vantagewithai/LTX2.3-10Eros-1.3-Split`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-Split) — v1.3
| Component | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Model | ![bf16][badge-bf16] | 42.01 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-Split/resolve/main/model/10Eros_v1.3_bf16_model.safetensors) |
| Model | ![fp8][badge-fp8] | 25.03 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-Split/resolve/main/model/10Eros_v1.3_fp8mixed_learned_model.safetensors) |
| VAE | — | 1.45 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-Split/resolve/main/vae/10Eros_v1.3_vae.safetensors) |
| Audio VAE | — | 364.86 MB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-Split/resolve/main/audio_vae/10Eros_v1.3_audio_vae.safetensors) |
| Text encoder | — | 2.31 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.3-Split/resolve/main/text_encoder/10Eros_v1.3_text_encoder.safetensors) |

[`vantagewithai/LTX2.3-10Eros-1.4-Split`](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-Split) — v1.4 (latest)
| Component | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| Model | ![bf16][badge-bf16] | 42.01 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-Split/resolve/main/model/10Eros_v1.4_bf16_model.safetensors) |
| Model | ![fp8][badge-fp8] | 25.03 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-Split/resolve/main/model/10Eros_v1.4_fp8mixed_learned_model.safetensors) |
| VAE | — | 1.45 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-Split/resolve/main/vae/10Eros_v1.4_vae.safetensors) |
| Audio VAE | — | 364.86 MB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-Split/resolve/main/audio_vae/10Eros_v1.4_audio_vae.safetensors) |
| Text encoder | — | 2.31 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX2.3-10Eros-1.4-Split/resolve/main/text_encoder/10Eros_v1.4_text_encoder.safetensors) |


</details>

◦ **10Eros Splits** — AX1Y2JP transformer-only fork (alternative split for ComfyUI)

| Variant | Download |
| :--- | :--- |
| v1.4 transformer_only bf16 | [![AX1Y2JP][gh-AX1Y2JP]](https://huggingface.co/AX1Y2JP/LTX2.3-10Eros_split/resolve/main/diffusion_models/10Eros_v1.4_transformer_only_bf16.safetensors) |
| v1.4 transformer_only fp8mixed_learned | [![AX1Y2JP][gh-AX1Y2JP]](https://huggingface.co/AX1Y2JP/LTX2.3-10Eros_split/resolve/main/diffusion_models/10Eros_v1.4_transformer_only_fp8mixed_learned.safetensors) |
| v1.4 video VAE bf16 | [![AX1Y2JP][gh-AX1Y2JP]](https://huggingface.co/AX1Y2JP/LTX2.3-10Eros_split/resolve/main/vae/10Eros_v1.4_video_vae_bf16.safetensors) |

◦ **10Eros Extracted LoRA** — maximsobolev275 trained LoRAs

| Variant | Description | Download |
| :--- | :--- | :--- |
| rank-768 family (canonical, v1.4) | Author: maximsobolev275. Training LoRAs directly extracted from the 10Eros v1.4 merge (rank 768); lower-rank rerolls for v1.2 / v1.3 / v1.4 are also published in the same repo. | [LTX-10Eros-LoRA-r768](https://huggingface.co/maximsobolev275/LTX-10Eros-LoRA-r768) |

◦ **10Eros distilled-baked collection** — ibyteohdear

Massive 10Eros **distilled-baked** checkpoint collection by [ibyteohdear](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros) — 32 safetensors of full LTX distilled checkpoints with the 10Eros style baked in. The repo was **restructured on 2026-10-26** and **extended on 2026-11-12** with 12 more LTX-2.5 builds, so the catalogue below is rebuilt from the live tree: the earlier r64 / r128 / r768 / r768_0.85 builds and the bundled `JoyAI-Echo_r256` / reasoning I2V LoRAs are gone.

◦ **LTX-2.3** — `LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v{1,12,13,14,15}_r{256,512}` — **full checkpoints** (DiT + `vocoder` + video/audio `vae` + `text_embedding_projection`; 5,947 tensors, all BF16, `model_version 2.3.0`, config `AVTransformer3DModel`), baked from the **Sulphur-2** base with the 10Eros style merged in.

◦ **LTX-2.5** — `LTX2.5_DISTILLED_STYLE_10Eros_{1,12,13,14,15}[_SULPHUR]_r512_audio_r256_rest_0` — **transformer-only** (`model.diffusion_model.*`; 4,349 tensors, BF16 + 290 F32 scale-shift tables, `model_version 2.5.0`, `gemma_source_checkpoint: gemma4-12b-ltx-v1`). Two-pass bake over the **LTX-2.5 dev** base: **PASS 1** = 10Eros style LoRA (rank 512, α 512) at **0.85** on the style layers; **PASS 2** = a rank-256 LoRA on the **audio** branch only (0.85 audio / 0 elsewhere — hence `audio_r256_rest_0`). The `_SULPHUR` builds swap the PASS-2 LoRA for `Sulphur_r256`.

◦ **The 2026-11-12 additions** - the `audio_r512` files are the same two-pass bake with a **rank-512** PASS-2 audio LoRA instead of rank 256 (unchanged headers: 4,349 `model.diffusion_model.*` tensors, BF16 + 290 F32 scale-shift tables, `model_version 2.5.0`). The two `r256_echo_070` / `r256_echo_100` builds start from a **RIFT** base, not the plain dev transformer: `LTX-2.5 dev + 0.7 / 1.0 × (JoyAI-Echo − LTX-2.3-dev)` on 1,248 video attn/ff tensors, with the official rank-450 distilled LoRA baked in at 0.5 - recorded in the file headers as `rift_built_from` / `rift_baked_lora`. All 12 are transformer-only checkpoints, not LoRAs. The model card is largely a stale Sulphur-2 copy; these variants are documented only by their filenames and safetensors headers.

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v1 r256` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v1_r256.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v1 r512` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v1_r512.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v12 r256` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v12_r256.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v12 r512` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v12_r512.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v13 r256` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v13_r256.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v13 r512` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v13_r512.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v14 r256` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v14_r256.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v14 r512` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v14_r512.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v15 r256` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v15_r256.safetensors) |
| **2.3** | distilled-baked 10Eros + Sulphur style | `v15 r512` | ![bf16][badge-bf16] | 46.14 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.3_DISTILLED_BAKED_LTX_SULPHUR_STYLE_IS_10Eros_v15_r512.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v1 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_1_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v12 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_12_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v13 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_13_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v14 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_14_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v15 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_15_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v1 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_1_SULPHUR_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v12 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_12_SULPHUR_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v13 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_13_SULPHUR_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v14 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_14_SULPHUR_r512_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v15 r512 + audio r256` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_15_SULPHUR_r512_audio_r256_rest_0.safetensors) |
| | | | | | |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v1 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_1_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v12 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_12_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v13 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_13_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v14 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_14_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (dev 0.85) | `v15 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_15_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v1 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_1_SULPHUR_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v12 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_12_SULPHUR_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v13 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_13_SULPHUR_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v14 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_14_SULPHUR_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros + Sulphur style (dev 0.85) | `v15 r512 + audio r512` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_15_SULPHUR_r512_audio_r512_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (RIFT Echo base) | `v15 r256 + Echo 0.70` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_15_r256_echo_070_audio_r256_rest_0.safetensors) |
| **2.5** | distilled-baked 10Eros style (RIFT Echo base) | `v15 r256 + Echo 1.00` | ![bf16][badge-bf16] | 42.02 GB | [![ibyteohdear][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/Lightricks-LTX-2-DISTILLED-10-Eros/resolve/main/LTX2.5_DISTILLED_STYLE_10Eros_15_r256_echo_100_audio_r256_rest_0.safetensors) |

<p id="finetune-10eros-max-h3" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ 10Eros Max (MiniMax-H3 grafts)

⚠️ **This is a different architecture — these are *not* LTX-2.3 checkpoints.** `10Eros Max` is a **MiniMax-H3 (Hailuo 3)** model line. The weights are a 50-block H3 transformer (`token_refiner.blocks`, `final_layer.video_out` / `audio_out`, `video_patch_proj`, `audio_patch_proj`, `condition_proj`) with character **cross-model grafted into the attention layers** from **LTX-2.3, Wan 2.2 and Krea 2**. Verified by safetensors header and model card: `base_model: MiniMaxAI/MiniMax-H3`, `image_model: minimax_h3`, `converted_from: diffusers MiniMax-H3 transformer`. The pruned builds are **20.11 B** params; the unpruned `beta6_bf16` is **33.12 B** (535 tensors, all BF16) and carries a `bias` set that the stock H3 base does not.

◦ **Licence:** the standard **MiniMax-H3 community licence** applies. Because the release carries transferred character from LTX 2.3, Wan 2.2 and Krea 2, **those source licences apply too** to the portions of character that came from each.

◦ **Author's method** is documented in [`h3_graft_methodology.md`](https://huggingface.co/TenStrip/10Eros-Max/blob/main/h3_graft_methodology.md) — an unfuse→graft→refuse toolchain that maps donor attention heads and MLP inner dimensions onto H3's decomposition (Krea 2's 6144 hidden is truncated to H3's 5376; Wan 2.2's biases are discarded because H3 is bias-free).

◦ **Sampling:** `res_multistep` / `simple` at 6–8 steps gives the best motion; `LCM` / `simple` at 6–8 steps the best turbo audio; `er_sde` at 4–6 steps. **Avoid SLA sparsity — it destroys these weights.** "Turbo" builds bake the 4-step turbo delta in (saves ~4.2 GB of VRAM); a 4-step turbo LoRA can be stacked on a reference build to reach 4 steps. Per the author, **beta_3 and beta_4 are corrupted test versions** and **beta_5 is the first fully functional one**.

◦ **Do not confuse with the LTX-2.3 `10Eros` line** in the table above — those are true `AVTransformer3DModel` LTX-2.3 checkpoints.

**Public weights — [`TenStrip/10Eros-Max`](https://huggingface.co/TenStrip/10Eros-Max)** (17 checkpoints + 1 LoRA):

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **H3** | beta6 — 8-step TURBO, unpruned | `10Eros_Max_h3_8stepTURBO_beta6_bf16` | ![bf16][badge-bf16] | 66.25 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_8stepTURBO_beta6_bf16.safetensors) |
| **H3** | beta6 — 8-step TURBO, pruned | `10Eros_Max_h3_8stepTURBO_beta6_pruned` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_8stepTURBO_beta6_pruned.safetensors) |
| **H3** | beta6 — 8-step TURBO, pruned | `10Eros_Max_h3_8stepTURBO_beta6_int8` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 21.71 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_8stepTURBO_beta6_int8.safetensors) |
| **H3** | beta6 — VSA gates (unstable) | `10Eros_Max_FastH3_VSAgates_UNSTABLE_beta6-int8_HQ` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 26.75 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_FastH3_VSAgates_UNSTABLE_beta6-int8_HQ.safetensors) |
| **H3** | beta5 — TURBO hybrid | `10Eros_Max_h3_TURBO-hybrid_beta5` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta5.safetensors) |
| **H3** | beta5 — TURBO hybrid | `10Eros_Max_h3_TURBO-hybrid_beta5_int8` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta5_int8.safetensors) |
| **H3** | beta5 — TURBO hybrid, 14 GB opt | `10Eros_Max_h3_TURBO-hybrid_beta5_w4a8_14gb_optimized` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 14.00 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta5_w4a8_14gb_optimized.safetensors) |
| **H3** | beta5 — hybrid (non-turbo) | `10Eros_Max_h3_hybrid_beta5` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_hybrid_beta5.safetensors) |
| **H3** | beta5 — hybrid (non-turbo) | `10Eros_Max_h3_hybrid_beta5_int8` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_hybrid_beta5_int8.safetensors) |
| **H3** | beta5 — hybrid, 14 GB opt | `10Eros_Max_h3_hybrid_beta5_w4a8_14gb_optimized` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 14.00 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_hybrid_beta5_w4a8_14gb_optimized.safetensors) |
| **H3** | beta3 — TURBO hybrid (corrupted test) | `10Eros_Max_h3_TURBO-hybrid_beta3` | ![bf16][badge-bf16] | 40.23 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta3.safetensors) |
| **H3** | beta3 — TURBO hybrid (corrupted test) | `10Eros_Max_h3_TURBO-hybrid_beta3_int8_convrot` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 20.98 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta3_int8_convrot.safetensors) |
| **H3** | beta4 — TURBO hybrid (corrupted test) | `10Eros_Max_h3_TURBO-hybrid_beta4` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta4.safetensors) |
| **H3** | beta4 — TURBO hybrid (corrupted test) | `10Eros_Max_h3_TURBO-hybrid_beta4_int8_convrot` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta4_int8_convrot.safetensors) |
| **H3** | beta2 — ref2va, TURBO | `10Eros_Max_h3_TURBO_ref2va_beta2` | ![bf16][badge-bf16] | 40.23 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_TURBO_ref2va_beta2.safetensors) |
| **H3** | beta2 — ref2va, pruned | `10Eros_Max_h3_ref2va_beta2_pruned` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_ref2va_beta2_pruned.safetensors) |
| **H3** | beta2 — fl2va, pruned | `10Eros_Max_h3_fl2va_beta2_pruned` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/10Eros_Max_h3_fl2va_beta2_pruned.safetensors) |

<details>
  <summary>Gated beta7 set — <code>TenStrip/LTX2.3-10Eros_Version-Testing</code> (18 weights, 476.55 GB)</summary>

[`TenStrip/LTX2.3-10Eros_Version-Testing`](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing) is **gated `manual`** — request access, it is not instant auto-approve, and the model card itself is locked. The repo was **fully replaced on 2026-10-27**: every `beta6` file the README previously linked to is gone, and the tree now holds only `beta7` weights (plus a 626-byte README). File names and byte sizes below come from the public tree API; **precision labels are inferred from the file names** because a gated checkpoint's header cannot be fetched without approval.

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **H3** | beta7 test1 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test1` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test1.safetensors) |
| **H3** | beta7 test1 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test1-int8` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test1-int8.safetensors) |
| **H3** | beta7 test1 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test1-int8_HQ` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 24.63 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test1-int8_HQ.safetensors) |
| **H3** | beta7 test1 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test1-int8_learned` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test1-int8_learned.safetensors) |
| **H3** | beta7 test1 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test1-w4a8_conservative_cicalooo` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 19.08 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test1-w4a8_conservative_cicalooo.safetensors) |
| **H3** | beta7 test1 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test1_activation_learned_HQ` | ![fp8](https://img.shields.io/badge/fp8-17a2b8?style=flat-square) | 18.69 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test1_activation_learned_HQ.safetensors) |
| **H3** | beta7 test2 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test2` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test2.safetensors) |
| **H3** | beta7 test2 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test2-int8` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test2-int8.safetensors) |
| **H3** | beta7 test2 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test2-native_int8_HQ` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 22.89 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test2-native_int8_HQ.safetensors) |
| **H3** | beta7 test2 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test2_activation_learned_HQ` | ![fp8](https://img.shields.io/badge/fp8-17a2b8?style=flat-square) | 18.69 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test2_activation_learned_HQ.safetensors) |
| **H3** | beta7 test2 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test2_cicaloo_w4a8conservative_gptq_activated` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 19.08 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test2_cicaloo_w4a8conservative_gptq_activated.safetensors) |
| **H3** | beta7 test3 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test3` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test3.safetensors) |
| **H3** | beta7 test3 — 8-step TURBO | `10Eros_Max_h3_8stepTURBO_beta7_test3-native_int8_protected_edges_HQ` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 22.89 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_8stepTURBO_beta7_test3-native_int8_protected_edges_HQ.safetensors) |
| **H3** | beta7 test1 — raw (no turbo) | `10Eros_Max_h3_raw_beta7_test1` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_raw_beta7_test1.safetensors) |
| **H3** | beta7 test1 — raw (no turbo) | `10Eros_Max_h3_raw_beta7_test1-int8` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_raw_beta7_test1-int8.safetensors) |
| **H3** | beta7 test1 — raw (no turbo) | `10Eros_Max_h3_raw_beta7_test1-int8_HQ` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 24.63 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_raw_beta7_test1-int8_HQ.safetensors) |
| **H3** | beta7 test2 — raw (no turbo) | `10Eros_Max_h3_raw_beta7_test2` | ![bf16][badge-bf16] | 40.22 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_raw_beta7_test2.safetensors) |
| **H3** | beta7 test2 — raw (no turbo) | `10Eros_Max_h3_raw_beta7_test2-int8` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros_Version-Testing/resolve/main/10Eros_Max_h3_raw_beta7_test2-int8.safetensors) |

</details>

<details>
  <summary>int8 ConvRot mirrors — <code>cicalooo/10Eros-Max-h3-int8-convrot</code> + <code>CornLogic/10EROS-INT8</code></summary>

The int8 ConvRot H3 builds are mirrored publicly. `cicalooo`'s `_skip_edges` variants keep the **first and last blocks in BF16** (see the repo's `SKIP_EDGES.md`) — use them when ConvRot rotation hurts the edge blocks.

**[`cicalooo/10Eros-Max-h3-int8-convrot`](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot)** (8 files, 172.38 GB):

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **H3** | beta3 — TURBO hybrid | `10Eros_Max_h3_TURBO-hybrid_beta3_int8_convrot` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 20.97 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta3_int8_convrot.safetensors) |
| **H3** | beta3 — TURBO hybrid, skip edges | `10Eros_Max_h3_TURBO-hybrid_beta3_int8_convrot_skip_edges` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 22.51 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_TURBO-hybrid_beta3_int8_convrot_skip_edges.safetensors) |
| **H3** | beta2 — ref2va | `10Eros_Max_h3_TURBO_ref2va_beta2_int8_convrot` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 20.97 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_TURBO_ref2va_beta2_int8_convrot.safetensors) |
| **H3** | beta2 — ref2va, skip edges | `10Eros_Max_h3_TURBO_ref2va_beta2_int8_convrot_skip_edges` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 22.51 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_TURBO_ref2va_beta2_int8_convrot_skip_edges.safetensors) |
| **H3** | beta2 — fl2va, pruned | `10Eros_Max_h3_fl2va_beta2_pruned_int8_convrot` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 20.20 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_fl2va_beta2_pruned_int8_convrot.safetensors) |
| **H3** | beta2 — fl2va, pruned, skip edges | `10Eros_Max_h3_fl2va_beta2_pruned_int8_convrot_skip_edges` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.74 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_fl2va_beta2_pruned_int8_convrot_skip_edges.safetensors) |
| **H3** | beta2 — ref2va, pruned | `10Eros_Max_h3_ref2va_beta2_pruned_int8_convrot` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 20.97 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_ref2va_beta2_pruned_int8_convrot.safetensors) |
| **H3** | beta2 — ref2va, pruned, skip edges | `10Eros_Max_h3_ref2va_beta2_pruned_int8_convrot_skip_edges` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 22.51 GB | [![cicalooo][gh-cicalooo]](https://huggingface.co/cicalooo/10Eros-Max-h3-int8-convrot/resolve/main/10Eros_Max_h3_ref2va_beta2_pruned_int8_convrot_skip_edges.safetensors) |

**[`CornLogic/10EROS-INT8`](https://huggingface.co/CornLogic/10EROS-INT8)** — H3 int8 files only (the repo's LTX-2.3 v1.5 files are listed in the [`❖ 10Eros`](#finetune-10eros) table above):

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **H3** | beta1 — fl2va, pruned | `10Eros_Max_h3_fl2va_INT8_beta1_pruned` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![CornLogic][gh-CornLogic]](https://huggingface.co/CornLogic/10EROS-INT8/resolve/main/10Eros_Max_h3_fl2va_INT8_beta1_pruned.safetensors) |
| **H3** | test2 — fl2va, pruned | `10Eros_Max_h3_fl2va_INT8_test2_pruned` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![CornLogic][gh-CornLogic]](https://huggingface.co/CornLogic/10EROS-INT8/resolve/main/10Eros_Max_h3_fl2va_INT8_test2_pruned.safetensors) |
| **H3** | test4 — fl2va, pruned | `10Eros_Max_h3_fl2va_INT8_test4_pruned` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 20.97 GB | [![CornLogic][gh-CornLogic]](https://huggingface.co/CornLogic/10EROS-INT8/resolve/main/10Eros_Max_h3_fl2va_INT8_test4_pruned.safetensors) |

</details>

**H3 LoRAs** — these target the **MiniMax-H3** transformer, **not** an LTX DiT, so they will not load into any LTX checkpoint. They are listed here with the H3 line rather than in the LTX LoRA tables of block 60.

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| `Eros_beta6mix_Lora` | H3 | 387.63 MB | Rank-32 H3 PEFT LoRA for the 10Eros Max beta6 line — a `dare_ties` merge of 17 satellite LoRAs (ties density 0.3, sign consensus mass) | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/10Eros-Max/resolve/main/Loras/Eros_beta6mix_Lora.safetensors) |
| `H3_krea_style_test1_rank512` | H3 | 1.10 GB | Krea-2 style LoRA extracted from the Krea-2 branch of the author's attn-graft experiments (rank 512 captures ~52% of the SLERP orthogonal delta). **T2V only.** | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/Krea2-H3-Style-Lora/resolve/main/H3_krea_style_test1_rank512.safetensors) |
| `H3_krea_style_test1_rank128` | H3 | 275.27 MB | Same as above at rank 128 (~24% of the delta — small but visibly shifts visual style) | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/Krea2-H3-Style-Lora/resolve/main/H3_krea_style_test1_rank128.safetensors) |
| `H3_Anima_Tokenizer` | H3 | 763.37 MB | Anima-style LoRA grafted across the H3 **text-encoder** layers of token-refiner blocks 0–1, extracted at rank 2048. Strongly affects style in T2V and detail in I2V | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/Anima-H3-Booster-Lora/resolve/main/H3_Anima_Tokenizer.safetensors) |
| `Minimax-h3_Singularity_128spect-fro95_lora` | H3 | 1.28 GB | Extracted from the base hybrid pruned build with spectral dampening, against [WarmBloodAban/Minimax-h3_Singularity](https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity). **Use at 0.5 strength or lower** — higher strengths can drift | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/Minimax-h3_Singularity-Lora/resolve/main/Minimax-h3_Singularity_128spect-fro95_lora.safetensors) |
| `Minimax-h3_Singularity_64-fro95_lora` | H3 | 655.31 MB | Same as above at rank 64 | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/Minimax-h3_Singularity-Lora/resolve/main/Minimax-h3_Singularity_64-fro95_lora.safetensors) |
| `H3_Wan2.2_i2v_motion_rank1024_test1` | H3 | 1.38 GB | Wan-2.2 motion LoRA grafted onto the mid-to-late H3 blocks with peak mapping (rank 1024 captures ~69% of the residual delta). Shifts motion style towards Wan's repetitive motion | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/Wan2.2_H3_Motion_Lora/resolve/main/H3_Wan2.2_i2v_motion_rank1024_test1.safetensors) |
| `H3_Wan2.2_i2v_motion_rank512_test1` | H3 | 688.14 MB | Same as above at rank 512 (~41.6% of the residual delta) | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/Wan2.2_H3_Motion_Lora/resolve/main/H3_Wan2.2_i2v_motion_rank512_test1.safetensors) |
| `lightx2v_hybrid-4to8step-Turbo_r48` | H3 | 943.95 MB | H3 PEFT turbo LoRA turning 8-step sampling into 4-step (rank 48) | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/MinimaxH3-Turbo_Shenanigans/resolve/main/lightx2v_hybrid-4to8step-Turbo_r48.safetensors) |
| `lightx2v_hybrid-4to8step-full-fusion_Turbo_pruned` | H3 | 4.46 GB | Full-fusion H3 turbo build (777 tensors: 750 `diffusion_model.blocks` + 24 `token_refiner` + 3 `final_layer`) — loads standalone instead of as a LoRA | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/MinimaxH3-Turbo_Shenanigans/resolve/main/lightx2v_hybrid-4to8step-full-fusion_Turbo_pruned.safetensors) |

<p id="finetune-sulphur" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ Sulphur-2-base

Repo: [`SulphurAI/Sulphur-2-base`](https://huggingface.co/SulphurAI/Sulphur-2-base) — uncensored video generation model based on LTX 2.3 with built-in prompt enhancer. Merge base for 10Eros. T2V + I2V native.

◦ **Main video model**

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.3** | dev | ![bf16][badge-bf16] | 46.14 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/sulphur_dev_bf16.safetensors) |
| **2.3** | dev | ![fp8][badge-fp8] | 29.16 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/sulphur_dev_fp8mixed.safetensors) |
| **2.3** | distil | ![bf16][badge-bf16] | 46.14 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/sulphur_distil_bf16.safetensors) |
| **2.3** | distil | ![fp8][badge-fp8] | 29.16 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/Civitai/Sulphur-2-distilled-fp8/resolve/main/sulphur_distil_fp8mixed.safetensors) |
| **2.3** | distil | ![nvfp4][badge-nvfp4] | 19.51 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/coolthor/Sulphur-2-distilled-NVFP4/resolve/main/sulphur_distil_nvfp4.safetensors) |

◦ **vantagewithai component split** — [`vantagewithai/Sulphur-2-Base-Split`](https://huggingface.co/vantagewithai/Sulphur-2-Base-Split)

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| model (`sulphur_dev_bf16_model`) | ![bf16][badge-bf16] | 42.01 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/Sulphur-2-Base-Split/resolve/main/model/sulphur_dev_bf16_model.safetensors) |
| model (`sulphur_dev_model_fp8mixed`) | ![fp8][badge-fp8] | 25.03 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/Sulphur-2-Base-Split/resolve/main/model/sulphur_dev_model_fp8mixed.safetensors) |
| model (`sulphur_distil_bf16_model`) | ![bf16][badge-bf16] | 42.01 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/Sulphur-2-Base-Split/resolve/main/model/sulphur_distil_bf16_model.safetensors) |
| vae | — | 1.45 GB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/Sulphur-2-Base-Split/resolve/main/vae/sulphur_vae.safetensors) |
| audio_vae | — | 364.86 MB | [![vantagewithai][gh-vantagewithai]](https://huggingface.co/vantagewithai/Sulphur-2-Base-Split/resolve/main/audio_vae/sulphur_audio_vae.safetensors) |

<details>
  <summary>Abiray GGUF quants</summary>

◦ **Abiray GGUF quants** — [`Abiray/Sulphur-2-base-GGUF`](https://huggingface.co/Abiray/Sulphur-2-base-GGUF)

| Build | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| sulphur_dev | ![bf16][badge-bf16] | 42.03 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev_bf16.gguf) |
| sulphur_dev | ![Q3_K_M][badge-Q3_K_M] | 11.13 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q3_K_M.gguf) |
| sulphur_dev | ![Q3_K_S][badge-Q3_K_S] | 10.34 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q3_K_S.gguf) |
| sulphur_dev | ![Q4_0][badge-Q4_0] | 12.98 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q4_0.gguf) |
| sulphur_dev | ![Q4_K_M][badge-Q4_K_M] | 14.3 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q4_K_M.gguf) |
| sulphur_dev | ![Q4_K_S][badge-Q4_K_S] | 13.2 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q4_K_S.gguf) |
| sulphur_dev | ![Q5_0][badge-Q5_0] | 15.26 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q5_0.gguf) |
| sulphur_dev | ![Q5_K_M][badge-Q5_K_M] | 16.14 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q5_K_M.gguf) |
| sulphur_dev | ![Q5_K_S][badge-Q5_K_S] | 15.04 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q5_K_S.gguf) |
| sulphur_dev | ![Q6_K][badge-Q6_K] | 17.77 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q6_K.gguf) |
| sulphur_dev | ![Q8_0][badge-Q8_0] | 22.76 GB | [![Abiray][gh-Abiray]](https://huggingface.co/Abiray/Sulphur-2-base-GGUF/resolve/main/sulphur_dev-Q8_0.gguf) |


</details>

◦ **Sulphur LoRAs**

| Ver | Build | Size | Download |
| :--- | :--- | :---: | :---: |
| **2.3** | `sulphur_lora_rank_768` | 10.27 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/sulphur_lora_rank_768.safetensors) |
| **2.3** (experimental) | `sulphur_experimental_lora_v1` | 14.54 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/experimental/sulphur_experimental_lora_v1.safetensors) |

◦ **Prompt Enhancer**

| Variant | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| Censored | ![bf16][badge-bf16] | 921.71 MB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/prompt_enhancer/mmproj-BF16.gguf) ┆ [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/Text%20encoder%20-%20Mmproj-BF16.gguf) |
| Censored | ![Q8_0][badge-Q8_0] | 9.53 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/prompt_enhancer/sulphur_prompt_enhancer_model-q8_0.gguf) ┆ [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/Text%20encoder%20-%20Qwen3.5-sulphur_prompt_enhancer-Q8_0.gguf) |
| Uncensored | ![bf16][badge-bf16] | 921.7 MB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/prompt_enhancer_uncensored/mmproj-prompt_enhancer_uncensored.gguf) ┆ [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/Sulphur2promptenhancer_mmproj-prompt_enhancer_uncensored.gguf) |
| Uncensored | ![Q8_0][badge-Q8_0] | 9.79 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/prompt_enhancer_uncensored/prompt_enhancer_uncensored-q8_0.gguf) ┆ [![][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/Sulphur2promptenhancer_prompt_enhancer_uncensored-q8_0.gguf) |
| Uncensored (safetensors) | ![bf16][badge-bf16] | 19.31 GB | [![Sulphur][gh-SulphurAI]](https://huggingface.co/SulphurAI/Sulphur-2-base/resolve/main/prompt_enhancer_uncensored/model.safetensors.index.json) |

◦ The uncensored prompt enhancer also ships as a **4-shard safetensors** set (19.31 GB total) next to the Q8_0 GGUF — download `model.safetensors.index.json` and the four `model.safetensors-0000N-of-00004.safetensors` shards it names (the tokenizer / processor / chat-template JSONs sit alongside them). The four `EllaPriest45/LTX2.3_base` copies are **byte-identical re-packs** of the official files (matching byte counts), listed as second links above.

<p id="finetune-joyai-echo-surgical" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ JoyAI-Echo Surgical

Surgical finetune based on [jdopensource/JoyAI-Echo](https://huggingface.co/jdopensource/JoyAI-Echo) by joeygambino. Combined "echoVid + ltxAud" surgical variant — jointly fine-tuned for both video generation and audio on top of LTX-2.3. A LoRA extracted from JoyAI-Echo (TenStrip's `LTX2.3_JoyAI_Lora_Extracted`) is listed separately under `### ▣ Special`.

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.3** | unsplit (full DiT) | `echoVid-ltxAud surgical` | ![bf16][badge-bf16] | 46.14 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical/resolve/main/ltx23_echoVid-ltxAud_surgical_bf16.safetensors) |
| **2.3** | unsplit (full DiT) | `echoVid-ltxAud surgical` | ![fp8][badge-fp8] | 25.13 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical/resolve/main/ltx23_echoVid-ltxAud_surgical_fp8.safetensors) |
| **2.3** | unsplit (full DiT) | `echoVid-ltxAud surgical` | ![int8tensormixed][badge-int8tensormixed] | 29.16 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical-int8/resolve/main/ltx23_echoVid-ltxAud_surgical_int8_convrot.safetensors) |
| **2.3** | transformer-only | `echoVid-ltxAud surgical` | ![int8tensormixed][badge-int8tensormixed] | 27.34 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical-int8/resolve/main/ltx23_echoVid-ltxAud_surgical_int8_convrot_transformer_only.safetensors) |

◦ **JoyAI-Echo Surgical — GGUF (low-VRAM quants)**

<details>
  <summary>joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical-gguf</summary>

[`joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical-gguf`](https://huggingface.co/joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical-gguf) — Surgical DiT GGUF quants by joeygambino.

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.3** | GGUF | `echoVid-ltxAud surgical` | ![Q5_0][badge-Q5_0] | 16.69 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical-gguf/resolve/main/LTX23-echoVid-ltxAud-Surgical-DiT-Q5_0.gguf) |
| **2.3** | GGUF | `echoVid-ltxAud surgical` | ![Q8_0][badge-Q8_0] | 24.83 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx23-echoVid-ltxAud-surgical-gguf/resolve/main/LTX23-echoVid-ltxAud-Surgical-DiT-Q8_0.gguf) |

</details>

<p id="finetune-joyai-echo-ltx25" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ JoyAI-Echo (LTX-2.5)

Surgical merge of [jdopensource/JoyAI-Echo](https://huggingface.co/jdopensource/JoyAI-Echo) into the **LTX-2.5** `dev` transformer by joeygambino — JoyAI-Echo's video attention / feed-forward delta transplanted in, with nothing distilled baked on top. Three builds: `dev` (bring-your-own distill LoRA), `comfy-native` (few-step, distill baked at 0.5 — RTX 50), and GGUF (few-step — RTX 30/40). Two doses per build: `070T30` (0.7× delta / 0.3× modulation) and `100T50` (1.0× / 0.5×). Workflows: [ComfyUI-JoyLTX25](https://github.com/jlucasmcrell/ComfyUI-JoyLTX25).

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.5** | dev | `echoVid 070T30` | ![bf16][badge-bf16] | 42.02 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-dev/resolve/main/LTX25dev-echoVid-070T30-DiT-bf16.safetensors) |
| **2.5** | dev | `echoVid 070T30` | ![fp8][badge-fp8] | 21.48 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-dev/resolve/main/LTX25dev-echoVid-070T30-DiT-comfy-fp8.safetensors) |
| **2.5** | dev | `echoVid 070T30` | ![int8tensormixed][badge-int8tensormixed] | 21.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-dev/resolve/main/LTX25dev-echoVid-070T30-DiT-comfy-int8.safetensors) |
| **2.5** | dev | `echoVid 100T50` | ![bf16][badge-bf16] | 42.02 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-dev/resolve/main/LTX25dev-echoVid-100T50-DiT-bf16.safetensors) |
| **2.5** | dev | `echoVid 100T50` | ![fp8][badge-fp8] | 21.48 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-dev/resolve/main/LTX25dev-echoVid-100T50-DiT-comfy-fp8.safetensors) |
| **2.5** | dev | `echoVid 100T50` | ![int8tensormixed][badge-int8tensormixed] | 21.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-dev/resolve/main/LTX25dev-echoVid-100T50-DiT-comfy-int8.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30` | ![int8tensormixed][badge-int8tensormixed] | 21.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-comfy-int8.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30` | ![mix4x8](https://img.shields.io/badge/mix4x8-17a2b8?style=flat-square) | 17.01 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-comfy-mix4x8-17.0GB.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30` | ![nvfp4][badge-nvfp4] | 12.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-comfy-nvfp4.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30` | ![w4a4](https://img.shields.io/badge/w4a4-17a2b8?style=flat-square) | 11.24 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-comfy-w4a4.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 12.52 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-comfy-w4a8.safetensors) |
| **2.5** | comfy-native | `echoVid 100T50` | ![int8tensormixed][badge-int8tensormixed] | 21.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-comfy-int8.safetensors) |
| **2.5** | comfy-native | `echoVid 100T50` | ![mix4x8](https://img.shields.io/badge/mix4x8-17a2b8?style=flat-square) | 13.81 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-comfy-mix4x8-13.8GB.safetensors) |
| **2.5** | comfy-native | `echoVid 100T50` | ![mix4x8](https://img.shields.io/badge/mix4x8-17a2b8?style=flat-square) | 17.01 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-comfy-mix4x8-17.0GB.safetensors) |
| **2.5** | comfy-native | `echoVid 100T50` | ![nvfp4][badge-nvfp4] | 12.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-comfy-nvfp4.safetensors) |
| **2.5** | comfy-native | `echoVid 100T50` | ![w4a4](https://img.shields.io/badge/w4a4-17a2b8?style=flat-square) | 11.24 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-comfy-w4a4.safetensors) |
| **2.5** | comfy-native | `echoVid 100T50` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 12.52 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-comfy-native/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-comfy-w4a8.safetensors) |

**Z-Image surface-graft variant (`× Z-Image`)** — same `echoVid 070T30 v2` engine with [Z-Image](https://huggingface.co/Tongyi-MAI/Z-Image)'s spatial attention profile grafted in as per-block `q_norm` rescaling (dose 0.5, no retraining, no Z-Image weights at inference). Targets surface/texture rendering: fine detail on foliage, straw, gravel, fabric and skin. Drop-in replacement for any stock v2 workflow — same loaders, settings and seeds.

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![bf16][badge-bf16] | 42.02 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-bf16.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![fp8][badge-fp8] | 21.48 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-comfy-fp8.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![int8tensormixed][badge-int8tensormixed] | 21.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-comfy-int8.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![mix4x8](https://img.shields.io/badge/mix4x8-17a2b8?style=flat-square) | 13.81 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-comfy-mix4x8-13.8GB.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![mix4x8](https://img.shields.io/badge/mix4x8-17a2b8?style=flat-square) | 17.01 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-comfy-mix4x8-17.0GB.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![nvfp4][badge-nvfp4] | 12.50 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-comfy-nvfp4.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![w4a4](https://img.shields.io/badge/w4a4-17a2b8?style=flat-square) | 11.24 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-comfy-w4a4.safetensors) |
| **2.5** | comfy-native | `echoVid 070T30 × Z-Image zgraft05` | ![w4a8](https://img.shields.io/badge/w4a8-17a2b8?style=flat-square) | 12.52 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-native/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-comfy-w4a8.safetensors) |

◦ **JoyAI-Echo × Z-Image — GGUF (RTX 30/40; K-quants run 4–8× faster than emulated 4-bit there)**

<details>
  <summary>joeygambino/joyai-echo-ltx25-x-Z-Image-gguf</summary>

[`joeygambino/joyai-echo-ltx25-x-Z-Image-gguf`](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf) — Z-Image-grafted echoVid `070T30 v2` GGUF quants by joeygambino (Q4_K_M/Q4_K_S are the RTX 30/40 sweet spot).

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.5** | GGUF | `echoVid 070T30 × Z-Image zgraft05` | ![Q2_K][badge-Q2_K] | 7.91 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-Q2_K.gguf) |
| **2.5** | GGUF | `echoVid 070T30 × Z-Image zgraft05` | ![Q3_K_M][badge-Q3_K_M] | 10.60 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-Q3_K_M.gguf) |
| **2.5** | GGUF | `echoVid 070T30 × Z-Image zgraft05` | ![Q4_K_M][badge-Q4_K_M] | 14.17 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-Q4_K_M.gguf) |
| **2.5** | GGUF | `echoVid 070T30 × Z-Image zgraft05` | ![Q4_K_S][badge-Q4_K_S] | 12.93 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-Q4_K_S.gguf) |
| **2.5** | GGUF | `echoVid 070T30 × Z-Image zgraft05` | ![Q5_K_M][badge-Q5_K_M] | 15.90 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-Q5_K_M.gguf) |
| **2.5** | GGUF | `echoVid 070T30 × Z-Image zgraft05` | ![Q6_K][badge-Q6_K] | 17.75 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-Q6_K.gguf) |
| **2.5** | GGUF | `echoVid 070T30 × Z-Image zgraft05` | ![Q8_0][badge-Q8_0] | 22.73 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-x-Z-Image-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-zgraft05-DiT-Q8_0.gguf) |

</details>

◦ **JoyAI-Echo (LTX-2.5) — GGUF (low-VRAM quants)**

<details>
  <summary>joeygambino/joyai-echo-ltx25-echoVid-gguf</summary>

[`joeygambino/joyai-echo-ltx25-echoVid-gguf`](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf) — echoVid GGUF quants by joeygambino (few-step, distill baked at 0.5; RTX 30/40).

| Ver | Build | Name | Precision | Size | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **2.5** | GGUF | `echoVid 070T30` | ![Q2_K][badge-Q2_K] | 7.91 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-Q2_K.gguf) |
| **2.5** | GGUF | `echoVid 070T30` | ![Q3_K_M][badge-Q3_K_M] | 10.60 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-Q3_K_M.gguf) |
| **2.5** | GGUF | `echoVid 070T30` | ![Q4_K_M][badge-Q4_K_M] | 14.17 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-Q4_K_M.gguf) |
| **2.5** | GGUF | `echoVid 070T30` | ![Q4_K_S][badge-Q4_K_S] | 12.93 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-Q4_K_S.gguf) |
| **2.5** | GGUF | `echoVid 070T30` | ![Q5_K_M][badge-Q5_K_M] | 15.90 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-Q5_K_M.gguf) |
| **2.5** | GGUF | `echoVid 070T30` | ![Q6_K][badge-Q6_K] | 17.75 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-Q6_K.gguf) |
| **2.5** | GGUF | `echoVid 070T30` | ![Q8_0][badge-Q8_0] | 22.73 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-070T30-v2-DiT-Q8_0.gguf) |
| **2.5** | GGUF | `echoVid 100T50` | ![Q2_K][badge-Q2_K] | 7.91 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-Q2_K.gguf) |
| **2.5** | GGUF | `echoVid 100T50` | ![Q3_K_M][badge-Q3_K_M] | 10.60 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-Q3_K_M.gguf) |
| **2.5** | GGUF | `echoVid 100T50` | ![Q4_K_M][badge-Q4_K_M] | 14.17 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-Q4_K_M.gguf) |
| **2.5** | GGUF | `echoVid 100T50` | ![Q4_K_S][badge-Q4_K_S] | 12.93 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-Q4_K_S.gguf) |
| **2.5** | GGUF | `echoVid 100T50` | ![Q5_K_M][badge-Q5_K_M] | 15.90 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-Q5_K_M.gguf) |
| **2.5** | GGUF | `echoVid 100T50` | ![Q6_K][badge-Q6_K] | 17.75 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-Q6_K.gguf) |
| **2.5** | GGUF | `echoVid 100T50` | ![Q8_0][badge-Q8_0] | 22.73 GB | [![joeygambino][gh-joeygambino]](https://huggingface.co/joeygambino/joyai-echo-ltx25-echoVid-gguf/resolve/main/LTX25dist-echoVid-100T50-v2-DiT-Q8_0.gguf) |

</details>

<p id="finetune-pinkcherry" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ PinkCherry NSFW

Repo: [`SexGod1979/PinkCherry_NSFW_LTX23`](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23) — uncensored NSFW LTX-2.3 finetune family (NSFW content only — do not use for clean content). Pairs with the official LTX-2.3 distilled LoRA 384.

| Variant | Precision | Size | Download |
| :--- | :---: | :---: | :--- |
| v1.3 dev | ![bf16][badge-bf16] | 46.14 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.3/SexGod_PinkCherry_dev_bf16_LTX23_v1_3.safetensors) |
| v1.3 dev | ![fp8](https://img.shields.io/badge/fp8-17a2b8?style=flat-square) | 27.62 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.3/SexGod_PinkCherry_dev_fp8_plain_LTX23_v1_3.safetensors) |
| v1.5 dev | ![bf16][badge-bf16] | 46.14 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.5/SexGod_PinkCherry_dev_bf16_LTX23_v1_5.safetensors) |
| v1.5 dev | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 27.64 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.5/SexGod_PinkCherry_dev_int8_v1_5.safetensors) |
| v1.6 dev | ![bf16][badge-bf16] | 46.14 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.6/SexGod_PinkCherry_dev_bf16_LTX23_v16b.safetensors) |
| v1.6 dev | ![fp8](https://img.shields.io/badge/fp8-17a2b8?style=flat-square) | 27.62 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.6/SexGod_PinkCherry_dev_fp8scaled_LTX23_v16b.safetensors) |
| v1.6 dev | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 27.64 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.6/SexGod_PinkCherry_dev_int8_LTX23_v16b.safetensors) |
| v1.7-alpha dev | ![bf16][badge-bf16] | 46.14 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.7-alpha/PinkCherry_FineTune_bf16_v1_7-alpha.safetensors) |
| v1.7-alpha dev | ![fp8](https://img.shields.io/badge/fp8-17a2b8?style=flat-square) | 27.62 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.7-alpha/PinkCherry_FineTune_fp8scaled_v1_7-alpha.safetensors) |
| v1.7-alpha dev | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 27.64 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.7-alpha/PinkCherry_FineTune_int8_v1_7-alpha.safetensors) |
| v1.8 dev | ![bf16][badge-bf16] | 46.14 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.8/PinkCherry_FineTune_bf16_v1_8_LTX23.safetensors) |
| v1.8 dev | ![fp8](https://img.shields.io/badge/fp8-17a2b8?style=flat-square) | 27.62 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.8/PinkCherry_FineTune_fp8scaled_v1_8_LTX23.safetensors) |
| v1.8 dev | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 27.64 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.8/PinkCherry_FineTune_int8_v1_8_LTX23.safetensors) |

◦ **PinkCherry GGUF** — low-VRAM quants by SexGod1979

<details>
  <summary>v1.7-alpha / v1.8 GGUF</summary>

| Quant | Build | Size | Download |
| :--- | :---: | :---: | :--- |
| ![Q5_K_M][badge-Q5_K_M] | v1.7-alpha | 15.93 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.7-alpha/PinkCherry_FineTune_Q5_K_M_v1_7-alpha.gguf) |
| ![Q6_K][badge-Q6_K] | v1.7-alpha | 17.77 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.7-alpha/PinkCherry_FineTune_Q6_K_v1_7-alpha.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | v1.8 | 15.93 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.8/PinkCherry_FineTune_Q5_K_M_v18_LTX23.gguf) |
| ![Q8_0][badge-Q8_0] | v1.8 | 22.76 GB | [![PinkCherry][gh-SexGod1979]](https://huggingface.co/SexGod1979/PinkCherry_NSFW_LTX23/resolve/main/v1.8/PinkCherry_FineTune_Q8_0_v1_8_LTX23.gguf) |

</details>

#### ❖ Elastic

Elastic is a TensorRT-engine distribution of a LoRA-integrated distilled FP8 T2V variant of LTX-2.3, packaged by [TheStageAI](https://huggingface.co/TheStageAI/Elastic-LTX-2.3) as `.qlip` shard files for H100 GPUs.

| Build | Name | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| distil + LoRA T2V | `Elastic — H100` | fp8 | ~19 GB (49 `.qlip` shards) | [![TheStageAI][gh-TheStageAI]](https://huggingface.co/TheStageAI/Elastic-LTX-2.3/tree/main/models/H100/ltx-2.3-22b-distilled-fp8-t2v_lora) |

<p id="finetune-chriscoletech-23" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ ChrisColeTech Uncensored Turbo (LTX-2.3)

Pre-merged **LTX-2.3 Uncensored Turbo** DiT by [ChrisColeTech](https://huggingface.co/ChrisColeTech) with three fine-tunes baked into the weights: 10Eros NSFW LoRA (1.0), DMD distilled LoRA (1.0, 4-step capable — 8 steps recommended), and the official LTXV ICLoRA Detailer (0.6). Modes: T2AV / I2AV / V2V / A2V / REF2VA; example workflows bundled in the repo. **v1.4** is the build documented in the card; the repo tree has since gained a **v1.5 fp8_scaled** DiT (21.12 GB) that the card does not describe yet.

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.3** | v1.4 fp8mixed | ![fp8][badge-fp8] | 29.16 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/ltxv23_uncensored_v1.4_fp8mixed.safetensors) |
| **2.3** | v1.5 fp8_scaled | ![fp8][badge-fp8] | 21.12 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/v1.5/ltxv23_uncensored_v1.5-fp8_scaled.safetensors) |
| **2.3** | v1.4 GGUF | ![Q4_K_M][badge-Q4_K_M] | 14.18 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/ltxv23_uncensored_v1.4_Q4_K_M.gguf) |
| **2.3** | v1.4 GGUF | ![Q6_K][badge-Q6_K] | 17.76 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/ltxv23_uncensored_v1.4_Q6_K.gguf) |
| **2.3** | v1.4 GGUF | ![Q8_0][badge-Q8_0] | 22.74 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/ltxv23_uncensored_v1.4_Q8_0.gguf) |

◦ **Component splits** live in the same repo under `split/`: the uncensored **v1.4 projections** (`ltxv23_uncensored_v1.4_projections.safetensors`, 2.31 GB — required, goes in `text_encoders/`), an abliterated **Gemma-3-12b Q4_K_M** encoder with bi-projections (7.30 GB), the uncensored v1.4 audio / video VAEs, the older **v1.0** uncensored build, a stock **LTX-2.3 distilled fp8** under `v1.0/distilled_base/`, and LTX-2.3 spatial upscalers x2 1.0 / 1.1 — see the repo tree for the full list.

<details>
  <summary>v1.0 builds (older, also in this repo)</summary>

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.3** | v1.0 fp8 | ![fp8][badge-fp8] | 29.16 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/v1.0/ltx-2.3-22b-uncensored-fp8.safetensors) |
| **2.3** | v1.0 int8 | ![int8tensormixed][badge-int8tensormixed] | 29.16 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/v1.0/ltx-2.3-22b-uncensored-int8.safetensors) |
| **2.3** | v1.0 GGUF | ![Q4_K_M][badge-Q4_K_M] | 14.30 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/v1.0/ltx-2.3-22b-uncensored-Q4_K_M.gguf) |
| **2.3** | v1.0 GGUF | ![Q6_K][badge-Q6_K] | 17.77 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/v1.0/ltx-2.3-22b-uncensored-Q6_K.gguf) |
| **2.3** | v1.0 GGUF | ![Q8_0][badge-Q8_0] | 22.76 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/v1.0/ltx-2.3-22b-uncensored-Q8_0.gguf) |
| **2.3** | v1.0 distilled fp8 (stock base) | ![fp8][badge-fp8] | 29.53 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/split/diffusion_models/v1.0/distilled_base/ltx-2.3-22b-distilled-fp8.safetensors) |

</details>

<p id="finetune-chriscoletech-25" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ ChrisColeTech Uncensored Turbo v1.1 (LTX-2.5)

Pre-merged **LTX-2.5 Extreme Uncensored Turbo v1.1** DiT by [ChrisColeTech](https://huggingface.co/ChrisColeTech) — *"Eros10 NSFW & 4-step LoRA baked-in"*. **Five** fine-tunes are baked into the weights: the **10Eros NSFW** LoRA (0.7), the **DMD distilled** LoRA (1.0 — 4 steps work, 8 recommended), the official **LTXV IC-LoRA** (0.7), the **IC-LoRA Detailer** (0.45, for V2V control on top of T2V/I2V) and an **Img2Vid adapter** LoRA (0.45). Base is `Lightricks/LTX-2.5`; modes T2V / I2V / V2V / A2V / REF2VA.

Because the IC-LoRA is baked in, prompts can use the `[VISUAL]` / `[SPEECH]` / `[SOUNDS]` template blocks for precise control of picture, dialogue and ambience. Recommended settings: 1280×720, 124 frames @ 24 fps, **8 steps** (16 max), guidance 1.0.

> ⚠️ The repo was previously published as `ChrisColeTech/LTX-2.5-turbo-GGUF`; the old URL now redirects here. The **card's own component links are broken** — it names `ltx25_uncensored_v1.1_audio_vae` / `..._video_vae`, but the files on disk are `ltx25_uncensored_audio_vae` / `ltx25_uncensored_video_vae` (no `v1.1` infix).

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | v1.1 fp8 | ![fp8][badge-fp8] | 21.02 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/diffusion_models/ltx25_uncensored_v1.1-fp8.safetensors) |
| **2.5** | v1.1 fp8 (scaled) | ![fp8][badge-fp8] | 21.47 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/diffusion_models/ltx25_uncensored_v1.1-fp8_scaled.safetensors) |
| **2.5** | v1.1 int8 | ![int8tensormixed][badge-int8tensormixed] | 21.47 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/diffusion_models/ltx25_uncensored_v1.1-int8.safetensors) |
| **2.5** | v1.1 GGUF | ![Q4_K_M][badge-Q4_K_M] | 14.18 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/diffusion_models/ltx25_uncensored_v1.1-Q4_K_M.gguf) |
| **2.5** | v1.1 GGUF | ![Q6_K][badge-Q6_K] | 17.76 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/diffusion_models/ltx25_uncensored_v1.1-Q6_K.gguf) |
| **2.5** | v1.1 GGUF | ![Q8_0][badge-Q8_0] | 22.33 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/diffusion_models/ltx25_uncensored_v1.1-Q8_0.gguf) |

◦ **Precision, verified from the safetensors headers** — `fp8` = 4,349 tensors (BF16 × 2,577 + F8_E4M3 × 1,772, unscaled); `fp8_scaled` = 5,789 tensors (BF16 × 2,909 + F8_E4M3 × 1,440 + F32 × 1,440 scales); `int8` = 5,789 tensors (BF16 × 2,909 + **I8** × 1,440 + F32 × 1,440), metadata `quantization: int8_tensorwise` — the weights are stored as `float8_e4m3fn` with per-layer scales and full-precision matrix multiplies. All three are `AVTransformer3DModel`, `model_version 2.5.0`, `gemma4-12b-ltx-v1`.

◦ **Component splits** in the same repo under `split/`: the **uncensored Gemma-4-12b** text encoder with the LTX projections already baked in (`gemma4_12b_ltx25_uncensored-int8.safetensors`, 13.16 GB — see [Gemma-4-12b](#enc-gemma4)), its GGUF variants, the **uncensored video / audio VAEs** (byte-identical to the official `Lightricks/LTX-2.5` VAEs) and the LTX-2.5 spatial / temporal latent upscalers x2.

<p id="finetune-redgraft" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ REDGraft (NSFW)

Uncensored NSFW **LTX-2.5** checkpoint by [EllaPriest45](https://huggingface.co/EllaPriest45) ("REDGraft"), shipped as a single INT8 full checkpoint together with a bundled two-stage i2V workflow JSON (ManualSigmas ×2 + LoRA loader).

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | REDGraft NSFW (full ckpt) | ![int8tensormixed][badge-int8tensormixed] | 17.03 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.5_checkpoints/resolve/main/REDGraft%20%28NSFW%29%20INT8%20-%20LTX2.5.safetensors) |

◦ Bundled workflow: [`REDGraft (NSFW) INT8 - LTX2.5.json`](https://huggingface.co/EllaPriest45/LTX2.5_checkpoints/resolve/main/REDGraft%20%28NSFW%29%20INT8%20-%20LTX2.5.json).

<p id="finetune-colinb83-nsfw" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ colinb83 NSFW (LTX-2.5 full FT)

A **full bf16 fine-tune of the LTX-2.5 22B DiT** on a 54,702-clip NSFW corpus (1280×704, 10 s + 5 s clips) by [colinb83](https://huggingface.co/colinb83) — the final checkpoint of the completed 7,000-step run. All **48 transformer blocks** were trained (18.56B params, 4,032 tensors) with a streaming dense full fine-tune using stochastic-BF16 Adafactor; connectors and non-block tensors are the original base weights. Single RTX PRO 6000 Blackwell with ring offload (8 blocks swapped / 2-block double buffer), ~38 h total.

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | NSFW full FT (step 7000) | ![bf16][badge-bf16] | 42.01 GB | [![colinb83][gh-colinb83]](https://huggingface.co/colinb83/ltx-2.5-nsfw-step7000/resolve/main/ltx-2.5-nsfw-step7000.safetensors) |
| **2.5** | NSFW full FT (step 4500 test merge) | ![bf16][badge-bf16] | 42.01 GB | [![colinb83][gh-colinb83]](https://huggingface.co/colinb83/KimCherry4500test/resolve/main/KimCherry4500test.safetensors) |

◦ **Base / requirements:** LTX-2.5 22B dev (`AVTransformer3DModel`, `model_version: 2.5.0`). The card declares an **abliterated Gemma 4 12B text encoder (`gemma4-12b-ltx-v1`)** — use that encoder plus the standard LTX-2.5 video/audio VAEs. Load with **UNETLoader** as a standard LTX-2.5 checkpoint in any ComfyUI workflow.

◦ **Training recipe:** 2,000 steps @ 1e-5 then 5,000 steps @ 3e-6 (constant per phase), batch 1, gradient checkpointing on. Trained at 1280×704 × 97 frames (~10 s); captions are long-form, camera-first, present-tense descriptions.

◦ ⚠️ **Distill LoRAs do not transfer cleanly.** Distillation LoRAs made for the unmodified dev model (e.g. `ltx-2.5-22b-distilled-lora-450`) apply a weight delta ~**44%** the magnitude of this fine-tune and are calibrated against the original base — use them at reduced strength or retrain one against this checkpoint.

◦ **No model card in the repo itself** (the tree holds only the weights file + `.gitattributes`); the documentation above comes from the author's sibling repo [`colinb83/ltx-2.5-nsfw`](https://huggingface.co/colinb83/ltx-2.5-nsfw), which ships the same final checkpoint plus an earlier `dense_weights_step_00250.safetensors` (28.24 GB) snapshot.

◦ **Step-4500 test merge** — an intermediate snapshot of the same run, published as a separate **public** repo [`colinb83/KimCherry4500test`](https://huggingface.co/colinb83/KimCherry4500test) (commit title *“LTX-2.5 22B NSFW full fine-tune, step 4500 test merge”*). Its header matches the final checkpoint exactly — 4,349 tensors, the same `model.diffusion_model.*` key set over 48 blocks, `AVTransformer3DModel` — but keeps **146 F32 scale-shift tables** (`scale_shift_table`, `audio_scale_shift_table`, `audio_prompt_scale_shift_table`, `scale_shift_table_a2v_ca_audio`) where the step-7000 file has only 2, i.e. it is the pre-BF16-cast merge state of the same training run rather than a differently-trained model. The repo has no model card either — the single file is `KimCherry4500test.safetensors`.

◦ **License:** subject to the **LTX-2.x Community License Agreement** (full text embedded in the safetensors metadata); derivatives of LTX-2.x must be distributed under that agreement. Content is NSFW/adult — the repo carries the `not-for-all-audiences` tag.

<p id="finetune-spatialav2av" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ SpatialAV2AV (BingoG)

Publicly-released audio→audio-video training checkpoints from [BingoG/LTX-2-SpatialAV2AV-Checkpoints](https://huggingface.co/BingoG/LTX-2-SpatialAV2AV-Checkpoints) for spatial-audio conditioned video generation. Two curriculum layouts (`E4` Core Dual + Dynamic; `E6` reserved for Full) at 480p cap, 113 frames at 25 fps.

| Curriculum | Step | Size | Download |
| :--- | :---: | :---: | :---: |
| E4 Core (Dual + Dynamic) | 400  | 37.98 GB | [![BingoG][gh-BingoG]](https://huggingface.co/BingoG/LTX-2-SpatialAV2AV-Checkpoints/resolve/main/E4/step_00400/model_weights_step_00400.safetensors) |
| E4 Core (Dual + Dynamic) | 1000 | 37.98 GB | [![BingoG][gh-BingoG]](https://huggingface.co/BingoG/LTX-2-SpatialAV2AV-Checkpoints/resolve/main/E4/step_01000/model_weights_step_01000.safetensors) |
| E6 Full                  | 1000 | 37.98 GB | [![BingoG][gh-BingoG]](https://huggingface.co/BingoG/LTX-2-SpatialAV2AV-Checkpoints/resolve/main/E6/step_01000/model_weights_step_01000.safetensors) |

*Note: these are intermediate training checkpoints, not inference-ready models — useful for fine-tuning experiments and reproducibility only.*

<p id="finetune-onestep-refiner" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ One-Step Refiner (Owen777)

One-step **LTX-2.5** video refiner by [Owen777](https://huggingface.co/Owen777) — a DMD/GAN-style one-step refinement model (EMA step 835) that sharpens/refines generated video in a single pass. **Access is gated** — request access on the repo before downloading.

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | one-step refiner (EMA step 835) | ![bf16][badge-bf16] | 26.25 GB | [![Owen777][gh-Owen777]](https://huggingface.co/Owen777/LTX2.5-One-Step-Refiner-Step835/resolve/main/step_00000835_ema_bf16.safetensors) |

◦ Reinforcement-learning LoRA also in repo: [`rl_lora/step_000400.pt`](https://huggingface.co/Owen777/LTX2.5-One-Step-Refiner-Step835/resolve/main/rl_lora/step_000400.pt) (~0.81 GB).

#### ❖ SoL-Refiner — one-step 1080p/2K upscaler (szwagros, int8 ConvRot)

Generic one-step refiner from NVlabs' [SoL-Refiner](https://nvlabs.github.io/Sana/Sol-Refiner/) project (SANA / SANA-Video): a cheap low-res draft (SANA-Video, WAN, MiniMax-H3, …) is encoded, **2x latent-upscaled with AdaIN**, re-noised and denoised in a **single** transformer forward, turning the draft into 1080p/2K output. Repackaged by [szwagros](https://huggingface.co/szwagros) from the `Efficient-Large-Model` originals into the **image-server `ltx_core` layout** (`diffusion_models/` + `text_encoders/` + `vae/` + `latent_upscale_models/`) — the transformer and text encoder are int8 ConvRot and expect the `image_server_kernels.int8_linear` backend, so these are **not** drop-in ComfyUI checkpoints.

**LTX-2.3 One-Step** — [szwagros/SoL-Refiner-LTX-2.3-One-Step-int8-convrot](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.3-One-Step-int8-convrot) · **41.93 GB** total · re-noised to sigma 0.725

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `sol-refiner-ltx-2.3-one-step-transformer-comfy-int8-convrot` (DiT) | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 23.51 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.3-One-Step-int8-convrot/resolve/main/diffusion_models/sol-refiner-ltx-2.3-one-step-transformer-comfy-int8-convrot.safetensors) |
| `gemma3-12b-with-proj-…-comfy-int8-convrot` (text encoder) | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 15.97 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.3-One-Step-int8-convrot/resolve/main/text_encoders/gemma3-12b-with-proj-sol-refiner-ltx-2.3-one-step-comfy-int8-convrot.safetensors) |
| `ltx-2.3-22b_vae` (video VAE) | ![bf16][badge-bf16] | 1.45 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.3-One-Step-int8-convrot/resolve/main/vae/ltx-2.3-22b_vae.safetensors) |
| `ltx-2.3-spatial-upscaler-x2-1.1` (x2 latent upsampler) | ![bf16][badge-bf16] | 1.00 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.3-One-Step-int8-convrot/resolve/main/latent_upscale_models/ltx-2.3-spatial-upscaler-x2-1.1.safetensors) |

⚠️ Always condition with **`frame_rate=16`**, whatever the input fps (encode the output at the real fps) — the model was trained on 16 fps drafts and a 24 fps value mis-scales the temporal RoPE and ghosts moving objects. Uses the **v1.1** x2 upsampler, not v1.0.

**LTX-2.5 for MiniMax-H3** — [szwagros/SoL-Refiner-LTX-2.5-H3-int8-convrot](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.5-H3-int8-convrot) · **41.35 GB** total · re-noised to sigma 0.909375

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `sol-refiner-ltx-2.5-h3-transformer-comfy-int8-convrot` (DiT) | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 23.51 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.5-H3-int8-convrot/resolve/main/diffusion_models/sol-refiner-ltx-2.5-h3-transformer-comfy-int8-convrot.safetensors) |
| `gemma4-12b-with-proj-…-comfy-int8-convrot` (text encoder) | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 15.37 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.5-H3-int8-convrot/resolve/main/text_encoders/gemma4-12b-with-proj-sol-refiner-ltx-2.5-h3-comfy-int8-convrot.safetensors) |
| `sol-refiner-ltx-2.5-h3-video-vae-bf16` (VAE + diffusion decoder) | ![bf16][badge-bf16] | 1.47 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.5-H3-int8-convrot/resolve/main/vae/sol-refiner-ltx-2.5-h3-video-vae-bf16.safetensors) |
| `ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0` (x2 latent upsampler) | ![bf16][badge-bf16] | 1.00 GB | [![][gh-szwagros]](https://huggingface.co/szwagros/SoL-Refiner-LTX-2.5-H3-int8-convrot/resolve/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) |

◦ Conditioning `frame_rate` = the input fps (H3 drafts are 24 fps). One step, no CFG. **Video output only — no audio.** The text encoder is the refiner's shipped Gemma 4, i.e. the **pre-2026-08-17** Lightricks encoder rather than the current one.

◦ Both are finetunes of LTX-2.x, so the **LTX-2.x Community License** (Lightricks) applies — check it before commercial use. Source repos: [2.3 One-Step](https://huggingface.co/Efficient-Large-Model/SoL-Refiner-LTX-2.3-One-Step) · [2.5 for MiniMax-H3](https://huggingface.co/Efficient-Large-Model/SoL-Refiner-LTX-2.5-for-MiniMax-H3).

<p id="finetune-solarwm" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ SolarWM (World Model)

Research **LTX-2.5 world model** by [junchaoh-cs](https://huggingface.co/junchaoh-cs) (arXiv:[2609.02886](https://arxiv.org/abs/2609.02886)) — a long-horizon, camera-controllable video world model finetuned from LTX-2.5 22B. The repo re-ships the LTX-2.5 22B base (dev transformer + gemma4-12b text encoder + VAE) plus a finetuned stage, `SolarWM-ltx-22B-bid-stage0p5-153f` (EMA weights, `ema/model.safetensors`). **Access is gated** — request access before downloading; exact artifact formats are unconfirmed (gated).

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | SolarWM bid-stage0p5-153f (finetuned stage) | — | 3.93 GB | [![junchaoh-cs][gh-junchaoh-cs]](https://huggingface.co/junchaoh-cs/SolarWM-LTX-22B/resolve/main/SolarWM-ltx-22B-bid-stage0p5-153f/ema/model.safetensors) |

◦ Base LTX-2.5 22B (dev transformer + gemma4-12b encoder + VAE) also in repo. Paper: [arXiv:2609.02886](https://arxiv.org/abs/2609.02886).

<p id="finetune-stubelius" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ Stubelius Remix (Stuubs)

**LTX-2.5** merged finetune by [Stuubs](https://huggingface.co/Stuubs) (12 likes) — the **distilled LoRA baked in**, plus (from v1) **OmniNFT** RL-finetune merged at its trained strength. Mainly aimed at NSFW but works SFW (name clothing explicitly in SFW prompts or you may get unwanted nudity). Ships three v1 builds plus two beta builds; **use v1**.

| Ver | Build | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.5** | `v1` (recommended, ComfyUI int8) | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.50 GB | [![Stuubs][gh-Stuubs]](https://huggingface.co/Stuubs/Stubelius_Remix_Ltx2.5/resolve/main/ltx2.5-Stubelius_remix_v1_int8_convrot.safetensors) |
| **2.5** | `v1` (merging / own conversions) | ![bf16][badge-bf16] | 42.01 GB | [![Stuubs][gh-Stuubs]](https://huggingface.co/Stuubs/Stubelius_Remix_Ltx2.5/resolve/main/ltx2.5-Stubelius_remix_v1_bf16.safetensors) |
| **2.5** | `v1` NVFP4 (RTX 50-series only, **experimental**) | ![nvfp4][badge-nvfp4] | 14.40 GB | [![Stuubs][gh-Stuubs]](https://huggingface.co/Stuubs/Stubelius_Remix_Ltx2.5/resolve/main/ltx2.5-Stubelius_remix_v1_nvfp4.safetensors) |
| **2.5** | `beta2` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 21.50 GB | [![Stuubs][gh-Stuubs]](https://huggingface.co/Stuubs/Stubelius_Remix_Ltx2.5/resolve/main/ltx2.5-Stubelius_remix_beta2_int8_convrot.safetensors) |
| **2.5** | `beta2` | ![bf16][badge-bf16] | 42.01 GB | [![Stuubs][gh-Stuubs]](https://huggingface.co/Stuubs/Stubelius_Remix_Ltx2.5/resolve/main/ltx2.5-Stubelius_remix_beta2_bf16.safetensors) |
| **2.5** | `beta1` | ![bf16][badge-bf16] | 42.01 GB | [![Stuubs][gh-Stuubs]](https://huggingface.co/Stuubs/Stubelius_Remix_Ltx2.5/resolve/main/ltx2.5-Stubelius_remix_beta1.safetensors) |

◦ **Run it:** drop the int8 file in `ComfyUI/models/diffusion_models`, load with **Load Diffusion Model** (or pick it in the Models node of *Stubelius Ultimate LTX 2.5*). **CFG 1, 8 steps** (+3–4 if you run an upscale pass). Do **not** add a distilled LoRA or OmniNFT on top — both are already baked in. Needs `gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` (Lightricks re-uploaded it in mid-August — re-download if yours is older) plus `ltx-2.5-video-vae-bf16` and `ltx-2.5-audio-vae-bf16`.

◦ **v1 vs beta2, per the author:** +55% sharper fine detail (faces, hair, fabric, backgrounds), +15% more motion, same remix / prompt-following / loudness, dialogue still verbatim. Blind AI-judged A/B of full-res frames: OmniNFT at v1's strength won **29–9** with 10 ties. A few scenes come out less saturated on average. VBVR was tested and **rejected** — it cost motion without improving prompt following.

◦ **NVFP4 is experimental:** transformer blocks 0–41 in NVFP4, last 6 blocks + text connectors in int8 (Lightricks' own layer choice). Fast only on RTX 50-series (Blackwell) with ComfyUI ≥ 0.32 and PyTorch built for CUDA 13; older cards run it but slower than int8. Renders haven't been fully compared against int8 yet.

◦ The int8 build needs a recent enough ComfyUI to load Comfy-Org's int8 LTX-2.5 files. LTX-2.5 LoRAs load on it the same way as on stock LTX-2.5. Credits: Lightricks (LTX-2.5 + distilled LoRA), FusionCow / Sulp.

<p id="finetune-ellapriest45" align="center">· · · · · · · · · · · · · ·</p>

#### ❖ EllaPriest45 (model mirror)

> **Note:** the EllaPriest45 LTX collection is **split across sub-repos**, not one monorepo. Older revisions of this list linked a single `EllaPriest45/LTX2.5_checkpoints`; the same author also mirrors LTX weights under 14 sibling repos.

| Sub-repo | Contents | Size |
| :--- | :--- | ---: |
| [`LTX2.5_checkpoints`](https://huggingface.co/EllaPriest45/LTX2.5_checkpoints) | Full checkpoints — REDGraft NSFW int8, plus Joy-LTX / Q3_K_M GGUFs | 40.6 GB |
| [`LTX2.5_base`](https://huggingface.co/EllaPriest45/LTX2.5_base) | Base runtime — turbo distill LoRAs (r450/r256/r128), VAEs, upscalers, MSR LoRA, Q4_K_M + Gemma-4 Q5_K_M GGUFs, ComfyUI node zips | 45.7 GB |
| [`LTX2.5_actions`](https://huggingface.co/EllaPriest45/LTX2.5_actions) | Face-swap (BFS r128/r64), EditAnything v2.0, Alpha Gen, BTS Movie Set, NSFW action LoRAs + bundled workflow JSONs | 7.9 GB |
| [`LTX2.5_styles`](https://huggingface.co/EllaPriest45/LTX2.5_styles) | **3D Animation Style** (0.674 GB) — the only weight left in this sub-repo | 0.7 GB |
| [`LTX2.3_checkpoints`](https://huggingface.co/EllaPriest45/LTX2.3_checkpoints) | 10Eros v1.4 Bob int8-ConvRot, PinkCherry v1.8 Q5_KM, DaSiWa DragonLeap Q4_K_M, JoyAI-Echo surgical Q5, INT4-Quality dev, GGUF Companion, plus two `fro99-AVGRank104` averaged LoRA merges (listed below) | 122.3 GB |
| [`LTX2.3_base`](https://huggingface.co/EllaPriest45/LTX2.3_base) | LTX-2.3 dev int8-ConvRot, Sulphur dev fp8mixed, Gemma-3 encoder variants, connectors, VAEs, upscalers, ID/OmniNFT/distill LoRAs | 187.9 GB |
| [`LTX2.3_Actions`](https://huggingface.co/EllaPriest45/LTX2.3_Actions) | NSFW action / motion LoRAs, EditAnything v1.1, Best-FaceID, OmniCine | 154.9 GB |
| [`LTX2.3_Characters`](https://huggingface.co/EllaPriest45/LTX2.3_Characters) | Per-celebrity / per-character likeness LoRAs (394 files) | 139.3 GB |
| [`LTX2.3_Styles`](https://huggingface.co/EllaPriest45/LTX2.3_Styles) | Visual-style LoRAs — anime, claymation, cyberpunk, post-apocalyptic, Dispatch, GalaxyAce, furry | 25.7 GB |
| [`LTX2.3_Dramabox`](https://huggingface.co/EllaPriest45/LTX2.3_Dramabox) | DramaBox audio DiT + audio components (unsplit pair) | 8.5 GB |
| [`LTX2.3_workflows`](https://huggingface.co/EllaPriest45/LTX2.3_workflows) | 155 ComfyUI workflow JSONs | 0.7 GB |
| [`LTX2.3`](https://huggingface.co/EllaPriest45/LTX2.3) | LTX-2.3 LoRAs — lipdub IC-LoRA, NSFW Helper v2.0, NSFW Posing Nude, GalaxyAce, Crisp / Soft Enhance, VBVR video-reasoning, Boudoir, Camera Controls, Stylized PBR Animation, Mystic XXX, Amateur Hour r16, epic_cumshots + helper `.py` scripts and workflow JSONs | 12.0 GB |
| [`LTX2_oldstuff`](https://huggingface.co/EllaPriest45/LTX2_oldstuff) | Legacy **LTX-2 (v2.0)** LoRAs — 37 weights: NSFW action / pose (Tit-Daddy v2.0, Oral Suite, POV NSFW v3.0, Doggy Style, Sexy Move, Best Breasts v2.0, Pillow Humping, …), face swap (BFS v1 focus head), character (Aerith, Jessica Rabbit, Artemis, Gollum), styles (Dispatch v3, Manga, Anime Flat, GalaxyAce) and IC-LoRA Detailer (+ 3 PDF cards) | 29.9 GB |
| [`dramabox-dit-int8`](https://huggingface.co/EllaPriest45/dramabox-dit-int8) | DramaBox TTS 3.3B DiT — selective INT8 weight-only quant (562 layers) + `config.json` / loader scripts | 3.6 GB |

The `LTX2.5_styles` and `LTX2.5_actions` LoRAs are listed individually under [`▣ Styles`](#lora-styles) and [`▣ Special`](#lora-special); the GGUFs under [GGUF Quantized Models](#gguf); REDGraft under [`REDGraft (NSFW)`](#finetune-redgraft).

**Selected non-LoRA weights worth calling out** (all links verified; most are re-packs of models listed from their primary sources elsewhere on this page):

| Weights | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `LTX 2.3 dev INT8 ConvRot` (standalone, not in LTX-2.3/Comfy) | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 23.51 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/LTX%202.3%20dev%20INT8%20ConvRot%20-%20LTX2.3.safetensors) |
| `Diffusion Models - Sulphur_dev_model_fp8mixed` | ![fp8][badge-fp8] | 25.03 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/Diffusion%20Models%20-%20Sulphur_dev_model_fp8mixed.safetensors) |
| `LTX 2.3 INT8 Dev Transformer INT4 Quality` | ![int4][badge-int4] | 18.98 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_checkpoints/resolve/main/LTX%202.3%20INT8%20Dev%20Transformer%20INT4%20Quality%20-%20LTX2.3.safetensors) |
| `LTX-2.3 GGUF Companion` (transformer-only split for GGUF loading) | ![bf16][badge-bf16] | 9.02 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_checkpoints/resolve/main/LTX-2.3%20GGUF%20Companion%20-%20LTX2.3.safetensors) |
| `DramaBox audio DiT v1` | ![bf16][badge-bf16] | 6.58 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_Dramabox/resolve/main/models_dramabox-dit-v1.safetensors) |
| `DramaBox audio DiT v1 — INT8 selective` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 3.62 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/dramabox-dit-int8/resolve/main/dramabox-dit-int8-selective.safetensors) |
| `DramaBox audio components` (vocoder / Mel-band / TAE bundle) | ![bf16][badge-bf16] | 1.94 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.3_Dramabox/resolve/main/dramabox-audio-components.safetensors) |

◦ **Not all mirrors add anything.** The `10eros v1.4 Q6_K`, `DaSiWa DragonLeap v4.0 Q4KM`, `SexGod PinkCherry v1.8 Q5_KM` and `JoyAI-Echo × LTX-2.3 Surgical Merge Q5` GGUFs are re-packs of quants already listed from SexGod1979 / DaSiWa / joeygambino / vantagewithai — linked from those sections. `LTX2.3_base`'s `Sulphur_dev-Q3_K_M.gguf` and `LTX-2.3-22b-distilled-Q4_K_M.gguf` are likewise re-packs of quants already listed (Abiray / unsloth), so they are not duplicated here.

◦ **Re-verified 2026-10-13:** every sub-repo above has a **single commit** (all dated 2026-10-08) — the file counts and totals in this table are unchanged, so nothing new has landed since the audit. The `LTX2.5_actions` bullet under [`▣ Special`](#lora-special) names its LoRAs individually. **2026-10-27:** the three sub-repos added above (`LTX2.3`, `LTX2_oldstuff`, `dramabox-dit-int8`) were previously uncatalogued; their file counts and totals above come from the live tree API.

◦ `LTX2.5_base` also bundles the **ComfyUI node zips** it expects (`ComfyUI-JoyLTX25`, `ComfyUI-KJNodes`, `ComfyUI-LTX2.5-MSR`, `ComfyUI-Sage-EasyInstall`) — the repo is usable as a one-stop 2.5 drop folder.

◦ **Not LTX assets.** Three files inside `LTX2.3_base` are **not** LTX weights and therefore do not belong in the component tables: `Diffusion models - MelBandRoformer_fp32.safetensors` (0.91 GB, also present byte-for-byte as `LTX2.3 MelBandRoformer FP32 - LTX2.3.safetensors`) is a generic **Mel-band RoFormer audio separator** (684 tensors: `band_split` / `layers` / `mask_estimators`, all F32); `Model Upscaler nmkdSiaxCX_200k - LTX2.3.safetensors` (0.07 GB) is a generic **ESRGAN / RRDB pixel upscaler** (702 tensors, `model.0…8`, all F32); and `Text encoder - Qwen3.5-sulphur_prompt_enhancer-Q8_0.gguf` (9.53 GB) is the **Sulphur-2 prompt-enhancer LLM**, not an LTX text encoder — it is a re-pack of the official `prompt_enhancer/sulphur_prompt_enhancer_model-q8_0.gguf` (listed above).

◦ **The “Image Upscaler” is a LoRA.** `LTX Image Upscaler - LTX2.3 - 4psc4l1fy,…` (0.81 GB) is — despite the filename — an **LTX-2.3 LoRA**, not an upscaler model: the header holds 768 BF16 tensors, `diffusion_model.transformer_blocks.0…47` with `lora_A` / `lora_B` pairs, and the metadata reads `modelspec.architecture: LTX2/lora`, `ss_network_dim: 128`, `ss_network_alpha: 128`, `ss_ltx_version: 2.3`, base `ltx-2.3-22b-dev.safetensors`. It is listed under [LoRA → Special & Enhancers](#lora-special).

<p id="gguf" align="center">══════════════════════════════════</p>


### ▣ GGUF Quantized Models
These models are optimized for lower memory usage. Note that in ComfyUI, these are typically loaded as transformer-only models.

<details>
  <summary>QuantStack</summary>

  #### [QuantStack LTX-2.3](https://huggingface.co/QuantStack/LTX-2.3-GGUF)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| ltx-2.3-22b | ![Q2_K][badge-Q2_K] | 12.4 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q2_K.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q2_K.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q2_K.gguf) |
| ltx-2.3-22b | ![Q3_K_M][badge-Q3_K_M] | 14.7 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q3_K_M.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q3_K_M.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q3_K_M.gguf) |
| ltx-2.3-22b | ![Q3_K_S][badge-Q3_K_S] | 14 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q3_K_S.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q3_K_S.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q3_K_S.gguf) |
| ltx-2.3-22b | ![Q4_K_M][badge-Q4_K_M] | 17.8 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q4_K_M.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q4_K_M.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q4_K_M.gguf) |
| ltx-2.3-22b | ![Q4_K_S][badge-Q4_K_S] | 16.7 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q4_K_S.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q4_K_S.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q4_K_S.gguf) |
| ltx-2.3-22b | ![Q5_K_M][badge-Q5_K_M] | 19.4 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q5_K_M.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q5_K_M.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q5_K_M.gguf) |
| ltx-2.3-22b | ![Q5_K_S][badge-Q5_K_S] | 18.5 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q5_K_S.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q5_K_S.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q5_K_S.gguf) |
| ltx-2.3-22b | ![Q6_K][badge-Q6_K] | 21 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q6_K.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q6_K.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q6_K.gguf) |
| ltx-2.3-22b | ![Q8_0][badge-Q8_0] | 25.5 GB | [dev](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-dev/LTX-2.3-dev-Q8_0.gguf) ┊ [distilled](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled/LTX-2.3-distilled-Q8_0.gguf) ┊ [distilled-1.1](https://huggingface.co/QuantStack/LTX-2.3-GGUF/resolve/main/LTX-2.3-distilled-1.1/LTX-2.3-22B-distilled-1.1-Q8_0.gguf) |

#### [QuantStack LTX-2](https://huggingface.co/QuantStack/LTX-2-GGUF)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| LTX-2-dev | ![Q2_K][badge-Q2_K] | 8.03 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q2_K.gguf) |
| LTX-2-dev | ![Q3_K_M][badge-Q3_K_M] | 10.3 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q3_K_M.gguf) |
| LTX-2-dev | ![Q3_K_S][badge-Q3_K_S] | 9.57 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q3_K_S.gguf) |
| LTX-2-dev | ![Q4_K_M][badge-Q4_K_M] | 13.4 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q4_K_M.gguf) |
| LTX-2-dev | ![Q4_K_S][badge-Q4_K_S] | 12.3 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q4_K_S.gguf) |
| LTX-2-dev | ![Q5_K_M][badge-Q5_K_M] | 15 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q5_K_M.gguf) |
| LTX-2-dev | ![Q5_K_S][badge-Q5_K_S] | 14.2 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q5_K_S.gguf) |
| LTX-2-dev | ![Q6_K][badge-Q6_K] | 16.6 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q6_K.gguf) |
| LTX-2-dev | ![Q8_0][badge-Q8_0] | 21.1 GB | [![][gh-QuantStack]](https://huggingface.co/QuantStack/LTX-2-GGUF/resolve/main/LTX-2-dev/LTX-2-dev-Q8_0.gguf) |

</details>

<details>
  <summary>Unsloth LTX-2.5</summary>

#### [Unsloth LTX-2.5 GGUF](https://huggingface.co/unsloth/LTX-2.5-GGUF)

| Model | Quant | Size | Download |
| :--- | :--- | :--- | :--- |
| ltx-2.5-22b | ![BF16][badge-BF16] | 42.03 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-BF16.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-BF16.gguf) |
| ltx-2.5-22b | ![Q2_K][badge-Q2_K] | 8.46 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-Q2_K.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-Q2_K.gguf) |
| ltx-2.5-22b | ![Q3_K_M][badge-Q3_K_M] | 11.30 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-Q3_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-Q3_K_M.gguf) |
| ltx-2.5-22b | ![Q4_K_M][badge-Q4_K_M] | 13.58 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-Q4_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-Q4_K_M.gguf) |
| ltx-2.5-22b | ![Q5_K_M][badge-Q5_K_M] | 15.63 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-Q5_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-Q5_K_M.gguf) |
| ltx-2.5-22b | ![Q6_K][badge-Q6_K] | 17.81 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-Q6_K.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-Q6_K.gguf) |
| ltx-2.5-22b | ![Q8_0][badge-Q8_0] | 22.78 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-Q8_0.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-Q8_0.gguf) |
| ltx-2.5-22b | ![UD-Q2_K_XL][badge-UD-Q2_K_XL] | 9.5 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-UD-Q2_K_XL.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-UD-Q2_K_XL.gguf) |
| ltx-2.5-22b | ![UD-Q3_K_XL][badge-UD-Q3_K_XL] | 12 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-UD-Q3_K_XL.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-UD-Q3_K_XL.gguf) |
| ltx-2.5-22b | ![UD-Q4_K_XL][badge-UD-Q4_K_XL] | 14 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-UD-Q4_K_XL.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-UD-Q4_K_XL.gguf) |
| ltx-2.5-22b | ![UD-Q5_K_XL][badge-UD-Q5_K_XL] | 16 GB | [dev](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/ltx-2.5-22b-dev-UD-Q5_K_XL.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-UD-Q5_K_XL.gguf) |

◦ Unsloth **Dynamic 2.0** quants: the `UD-` files are mixed precision (per-layer type from a measured sensitivity scan) and beat the uniform files at the same size — recommended pick is **`UD-Q4_K_XL`** (14 GB, clearly better than `Q4_K_M`, on par with `Q5_K_M` at 1.6 GB less). `BF16` is a lossless repack (bit-identical to the bf16 safetensors through the GGUF path). Same layout as the LTX-2.3 repo: dev at the root, distilled in `distilled/`. The repo also hosts bf16 dev / distilled transformer safetensors (42.02 GB each) plus a Gemma4 12B text encoder, VAEs and the latent upscaler; text encoder, VAEs and upscaler come from [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5).

</details>

<details>
  <summary>Unsloth LTX-2.3</summary>

#### [Unsloth LTX-2.3 GGUF](https://huggingface.co/unsloth/LTX-2.3-GGUF)

| Model | Quant | Size | Download |
| :--- | :--- | :--- | :--- |
| ltx-2.3-22b | ![BF16][badge-BF16] | 42 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-BF16.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-BF16.gguf) |
| ltx-2.3-22b | ![F16][badge-F16] | 42 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-F16.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-F16.gguf) |
| ltx-2.3-22b | ![Q2_K][badge-Q2_K] | 8.28 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q2_K.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q2_K.gguf) |
| ltx-2.3-22b | ![Q3_K_M][badge-Q3_K_M] | 10.8 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q3_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q3_K_M.gguf) |
| ltx-2.3-22b | ![Q3_K_S][badge-Q3_K_S] | 9.95 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q3_K_S.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q3_K_S.gguf) |
| ltx-2.3-22b | ![Q4_0][badge-Q4_0] | 12.7 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q4_0.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q4_0.gguf) |
| ltx-2.3-22b | ![Q4_1][badge-Q4_1] | 13.8 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q4_1.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q4_1.gguf) |
| ltx-2.3-22b | ![Q4_K_M][badge-Q4_K_M] | 14.3 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q4_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q4_K_M.gguf) |
| ltx-2.3-22b | ![Q4_K_S][badge-Q4_K_S] | 13.1 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q4_K_S.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q4_K_S.gguf) |
| ltx-2.3-22b | ![Q5_0][badge-Q5_0] | 15.3 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q5_0.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q5_0.gguf) |
| ltx-2.3-22b | ![Q5_1][badge-Q5_1] | 16.3 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q5_1.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q5_1.gguf) |
| ltx-2.3-22b | ![Q5_K_M][badge-Q5_K_M] | 16.1 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q5_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q5_K_M.gguf) |
| ltx-2.3-22b | ![Q5_K_S][badge-Q5_K_S] | 15.2 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q5_K_S.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q5_K_S.gguf) |
| ltx-2.3-22b | ![Q6_K][badge-Q6_K] | 17.8 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q6_K.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q6_K.gguf) |
| ltx-2.3-22b | ![Q8_0][badge-Q8_0] | 22.8 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-Q8_0.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-Q8_0.gguf) |
| ltx-2.3-22b | ![UD-Q2_K][badge-UD-Q2_K] | 9.5 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-UD-Q2_K.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-UD-Q2_K.gguf) |
| ltx-2.3-22b | ![UD-Q3_K_M][badge-UD-Q3_K_M] | 13.5 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-UD-Q3_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-UD-Q3_K_M.gguf) |
| ltx-2.3-22b | ![UD-Q3_K_S](https://img.shields.io/badge/UD-Q3__K__S-fe7d37?style=flat-square) | 11.4 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-UD-Q3_K_S.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-UD-Q3_K_S.gguf) |
| ltx-2.3-22b | ![UD-Q4_K_M][badge-UD-Q4_K_M] | 16.5 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-UD-Q4_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-UD-Q4_K_M.gguf) |
| ltx-2.3-22b | ![UD-Q4_K_S][badge-UD-Q4_K_S] | 14.2 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-UD-Q4_K_S.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-UD-Q4_K_S.gguf) |
| ltx-2.3-22b | ![UD-Q5_K_M][badge-UD-Q5_K_M] | 18.3 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-UD-Q5_K_M.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-UD-Q5_K_M.gguf) |
| ltx-2.3-22b | ![UD-Q5_K_S](https://img.shields.io/badge/UD-Q5__K__S-97c00f?style=flat-square) | 16.3 GB | [dev](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/ltx-2.3-22b-dev-UD-Q5_K_S.gguf) ┊ [distilled](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled/ltx-2.3-22b-distilled-UD-Q5_K_S.gguf) |

#### [Unsloth LTX-2.3 GGUF - Distilled 1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/tree/main/distilled-1.1)

| Model | Quant | Size | Download |
| :--- | :--- | :--- | :--- |
| ltx-2.3-22b | ![BF16][badge-BF16] | 42 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-BF16.gguf) |
| ltx-2.3-22b | ![F16][badge-F16] | 42 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-F16.gguf) |
| ltx-2.3-22b | ![Q2_K][badge-Q2_K] | 7.94 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q2_K.gguf) |
| ltx-2.3-22b | ![Q3_K_M][badge-Q3_K_M] | 10.6 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q3_K_M.gguf) |
| ltx-2.3-22b | ![Q3_K_S][badge-Q3_K_S] | 9.74 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q3_K_S.gguf) |
| ltx-2.3-22b | ![Q4_K_M][badge-Q4_K_M] | 14.2 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q4_K_M.gguf) |
| ltx-2.3-22b | ![Q4_K_S][badge-Q4_K_S] | 13 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q4_K_S.gguf) |
| ltx-2.3-22b | ![Q5_K_M][badge-Q5_K_M] | 15.9 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q5_K_M.gguf) |
| ltx-2.3-22b | ![Q5_K_S][badge-Q5_K_S] | 15 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q5_K_S.gguf) |
| ltx-2.3-22b | ![Q6_K][badge-Q6_K] | 17.8 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q6_K.gguf) |
| ltx-2.3-22b | ![Q8_0][badge-Q8_0] | 22.8 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-Q8_0.gguf) |
| ltx-2.3-22b | ![UD-Q2_K][badge-UD-Q2_K] | 10.9 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-UD-Q2_K.gguf) |
| ltx-2.3-22b | ![UD-Q3_K_M][badge-UD-Q3_K_M] | 13.4 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-UD-Q3_K_M.gguf) |
| ltx-2.3-22b | ![UD-Q4_K_M][badge-UD-Q4_K_M] | 16.4 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-UD-Q4_K_M.gguf) |
| ltx-2.3-22b | ![UD-Q5_K_M][badge-UD-Q5_K_M] | 18.2 GB | [distilled-1.1](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/distilled-1.1/ltx-2.3-22b-distilled-1.1-UD-Q5_K_M.gguf) |

> ⚠️ The `distilled-1.1/` folder ships **only** `UD-Q2_K`, `UD-Q3_K_M`, `UD-Q4_K_M` and `UD-Q5_K_M`. The `UD-Q3_K_S`, `UD-Q4_K_S` and `UD-Q5_K_S` rungs exist only in the non-1.1 [`distilled/`](https://huggingface.co/unsloth/LTX-2.3-GGUF/tree/main/distilled) folder (listed in the table above).

</details>

<details>
  <summary>Unsloth LTX-2</summary>

#### [Unsloth LTX-2 GGUF](https://huggingface.co/unsloth/LTX-2-GGUF)

| Model | Quant | Size | Download |
| :--- | :--- | :--- | :--- |
| ltx-2-19b-dev | ![BF16][badge-BF16] | 37.8 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-BF16.gguf) |
| ltx-2-19b-dev | ![F16][badge-F16] | 37.8 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-F16.gguf) |
| ltx-2-19b-dev | ![UD-Q2_K_L](https://img.shields.io/badge/UD-Q2__K__L-e05d44?style=flat-square) | 10.1 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-UD-Q2_K_L.gguf) |
| ltx-2-19b-dev | ![UD-Q2_K_XL](https://img.shields.io/badge/UD-Q2__K__XL-e05d44?style=flat-square) | 11.6 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-UD-Q2_K_XL.gguf) |
| ltx-2-19b-dev | ![Q2_K][badge-Q2_K] | 8.1 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q2_K.gguf) |
| ltx-2-19b-dev | ![Q3_K_L](https://img.shields.io/badge/Q3__K__L-fe7d37?style=flat-square) | 10.7 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q3_K_L.gguf) |
| ltx-2-19b-dev | ![Q3_K_M][badge-Q3_K_M] | 10.1 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q3_K_M.gguf) |
| ltx-2-19b-dev | ![Q3_K_S][badge-Q3_K_S] | 9.47 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q3_K_S.gguf) |
| ltx-2-19b-dev | ![Q4_0][badge-Q4_0] | 11.3 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q4_0.gguf) |
| ltx-2-19b-dev | ![Q4_1][badge-Q4_1] | 12.3 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q4_1.gguf) |
| ltx-2-19b-dev | ![Q4_K_M][badge-Q4_K_M] | 12.8 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q4_K_M.gguf) |
| ltx-2-19b-dev | ![Q4_K_S][badge-Q4_K_S] | 11.9 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q4_K_S.gguf) |
| ltx-2-19b-dev | ![Q5_0][badge-Q5_0] | 13.7 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q5_0.gguf) |
| ltx-2-19b-dev | ![Q5_1][badge-Q5_1] | 14.6 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q5_1.gguf) |
| ltx-2-19b-dev | ![Q5_K_M][badge-Q5_K_M] | 14.3 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q5_K_M.gguf) |
| ltx-2-19b-dev | ![Q5_K_S][badge-Q5_K_S] | 13.6 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q5_K_S.gguf) |
| ltx-2-19b-dev | ![Q6_K][badge-Q6_K] | 16 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q6_K.gguf) |
| ltx-2-19b-dev | ![Q8_0][badge-Q8_0] | 20.4 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2-GGUF/resolve/main/ltx-2-19b-dev-Q8_0.gguf) |

</details>

<details>
  <summary>Vantage</summary>

#### [Vantage AI GGUFs](https://huggingface.co/vantagewithai/)

| Model | Quant | Size | Download |
| :--- | :--- | :--- | :--- |
| ltx-2-19b-dev | ![Q3_K_M][badge-Q3_K_M] | 9.96 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q3_K_M.gguf) |
| ltx-2-19b-dev | ![Q3_K_S][badge-Q3_K_S] | 9.28 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q3_K_S.gguf) |
| ltx-2-19b-dev | ![Q4_0][badge-Q4_0] | 11.6 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q4_0.gguf) |
| ltx-2-19b-dev | ![Q4_1][badge-Q4_1] | 12.4 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q4_1.gguf) |
| ltx-2-19b-dev | ![Q4_K_M][badge-Q4_K_M] | 12.8 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q4_K_M.gguf) |
| ltx-2-19b-dev | ![Q4_K_S][badge-Q4_K_S] | 11.8 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q4_K_S.gguf) |
| ltx-2-19b-dev | ![Q5_0][badge-Q5_0] | 13.6 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q5_0.gguf) |
| ltx-2-19b-dev | ![Q5_1][badge-Q5_1] | 14.5 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q5_1.gguf) |
| ltx-2-19b-dev | ![Q5_K_M][badge-Q5_K_M] | 14.4 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q5_K_M.gguf) |
| ltx-2-19b-dev | ![Q5_K_S][badge-Q5_K_S] | 13.5 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q5_K_S.gguf) |
| ltx-2-19b-dev | ![Q6_K][badge-Q6_K] | 15.9 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q6_K.gguf) |
| ltx-2-19b-dev | ![Q8_0][badge-Q8_0] | 20.4 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/dev/ltx-2-19b-dev-Q8_0.gguf) |
| ltx-2-19b-distilled | ![Q3_K_M][badge-Q3_K_M] | 9.96 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q3_K_M.gguf) |
| ltx-2-19b-distilled | ![Q3_K_S][badge-Q3_K_S] | 9.28 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q3_K_S.gguf) |
| ltx-2-19b-distilled | ![Q4_0][badge-Q4_0] | 11.6 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q4_0.gguf) |
| ltx-2-19b-distilled | ![Q4_1][badge-Q4_1] | 12.4 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q4_1.gguf) |
| ltx-2-19b-distilled | ![Q4_K_M][badge-Q4_K_M] | 12.8 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q4_K_M.gguf) |
| ltx-2-19b-distilled | ![Q4_K_S][badge-Q4_K_S] | 11.8 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q4_K_S.gguf) |
| ltx-2-19b-distilled | ![Q5_0][badge-Q5_0] | 13.6 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q5_0.gguf) |
| ltx-2-19b-distilled | ![Q5_1][badge-Q5_1] | 14.5 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q5_1.gguf) |
| ltx-2-19b-distilled | ![Q5_K_M][badge-Q5_K_M] | 14.4 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q5_K_M.gguf) |
| ltx-2-19b-distilled | ![Q5_K_S][badge-Q5_K_S] | 13.5 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q5_K_S.gguf) |
| ltx-2-19b-distilled | ![Q6_K][badge-Q6_K] | 15.9 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q6_K.gguf) |
| ltx-2-19b-distilled | ![Q8_0][badge-Q8_0] | 20.4 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2-GGUF/resolve/main/distilled/ltx-2-19b-distilled-Q8_0.gguf) |

</details>

<details>
  <summary>Abiray LTX-2.5 Distilled GGUF</summary>

#### [Abiray/LTX-2.5-Distilled-GGUF](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| ltx-2.5-22b-distilled | ![Q3_K_M][badge-Q3_K_M] | 12.92 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF/resolve/main/LTX-2.5-Distilled-Q3_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q3_K_S][badge-Q3_K_S] | 12.65 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF/resolve/main/LTX-2.5-Distilled-Q3_K_S.gguf) |
| ltx-2.5-22b-distilled | ![Q4_K_M][badge-Q4_K_M] | 15.69 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF/resolve/main/LTX-2.5-Distilled-Q4_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q4_K_S][badge-Q4_K_S] | 15.33 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF/resolve/main/LTX-2.5-Distilled-Q4_K_S.gguf) |
| ltx-2.5-22b-distilled | ![Q5_K_M][badge-Q5_K_M] | 18.12 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF/resolve/main/LTX-2.5-Distilled-Q5_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q6_K][badge-Q6_K] | 18.62 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF/resolve/main/LTX-2.5-Distilled-Q6_K.gguf) |
| ltx-2.5-22b-distilled | ![Q8_0][badge-Q8_0] | 23.60 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Distilled-GGUF/resolve/main/LTX-2.5-Distilled-Q8_0.gguf) |

</details>

<details>
  <summary>Abiray LTX-2.5 GGUF</summary>

#### [Abiray/LTX-2.5-GGUF](https://huggingface.co/Abiray/LTX-2.5-GGUF)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| ltx-2.5-22b | ![Q3_K_M][badge-Q3_K_M] | 9.89 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q3_K_M.gguf) |
| ltx-2.5-22b | ![Q3_K_S][badge-Q3_K_S] | 9.07 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q3_K_S.gguf) |
| ltx-2.5-22b | ![Q4_K_M][badge-Q4_K_M] | 13.21 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q4_K_M.gguf) |
| ltx-2.5-22b | ![Q4_K_S][badge-Q4_K_S] | 12.07 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q4_K_S.gguf) |
| ltx-2.5-22b | ![Q5_K_M][badge-Q5_K_M] | 14.83 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q5_K_M.gguf) |
| ltx-2.5-22b | ![Q5_K_S][badge-Q5_K_S] | 14.01 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q5_K_S.gguf) |
| ltx-2.5-22b | ![Q6_K][badge-Q6_K] | 16.55 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q6_K.gguf) |
| ltx-2.5-22b | ![Q8_0][badge-Q8_0] | 21.19 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-GGUF/resolve/main/ltx-2.5-Q8_0.gguf) |

</details>

<details>
  <summary>realrebelai LTX-2.5 GGUFs</summary>

#### [realrebelai/LTX-2.5_GGUFs](https://huggingface.co/realrebelai/LTX-2.5_GGUFs)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| ltx-2.5-22b-distilled | ![Q2_K][badge-Q2_K] | 8.83 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/LTX-2.5_GGUFs/resolve/main/LTX-2.5-Distilled-Q2_K.gguf) |
| ltx-2.5-22b-distilled | ![Q3_K_M][badge-Q3_K_M] | 11.53 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/LTX-2.5_GGUFs/resolve/main/LTX-2.5-Distilled-Q3_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q4_K_M][badge-Q4_K_M] | 15.09 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/LTX-2.5_GGUFs/resolve/main/LTX-2.5-Distilled-Q4_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q4_K_S][badge-Q4_K_S] | 13.85 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/LTX-2.5_GGUFs/resolve/main/LTX-2.5-Distilled-Q4_K_S.gguf) |
| ltx-2.5-22b-distilled | ![Q5_K_M][badge-Q5_K_M] | 16.82 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/LTX-2.5_GGUFs/resolve/main/LTX-2.5-Distilled-Q5_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q6_K][badge-Q6_K] | 18.66 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/LTX-2.5_GGUFs/resolve/main/LTX-2.5-Distilled-Q6_K.gguf) |
| ltx-2.5-22b-distilled | ![Q8_0][badge-Q8_0] | 23.63 GB | [![][gh-realrebelai]](https://huggingface.co/realrebelai/LTX-2.5_GGUFs/resolve/main/LTX-2.5-Distilled-Q8_0.gguf) |

</details>

<details>
  <summary>vantagewithai LTX-2.5 GGUF</summary>

#### [vantagewithai/LTX-2.5-GGUF](https://huggingface.co/vantagewithai/LTX-2.5-GGUF)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| ltx-2.5-22b-dev | ![Q2_K][badge-Q2_K] | 12.13 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q2_K.gguf) |
| ltx-2.5-22b-dev | ![Q3_K_M][badge-Q3_K_M] | 12.92 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q3_K_M.gguf) |
| ltx-2.5-22b-dev | ![Q3_K_S][badge-Q3_K_S] | 12.65 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q3_K_S.gguf) |
| ltx-2.5-22b-dev | ![Q4_0][badge-Q4_0] | 15.24 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q4_0.gguf) |
| ltx-2.5-22b-dev | ![Q4_1][badge-Q4_1] | 15.53 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q4_1.gguf) |
| ltx-2.5-22b-dev | ![Q4_K_M][badge-Q4_K_M] | 15.69 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q4_K_M.gguf) |
| ltx-2.5-22b-dev | ![Q4_K_S][badge-Q4_K_S] | 15.33 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q4_K_S.gguf) |
| ltx-2.5-22b-dev | ![Q5_0][badge-Q5_0] | 15.98 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q5_0.gguf) |
| ltx-2.5-22b-dev | ![Q5_1][badge-Q5_1] | 16.26 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q5_1.gguf) |
| ltx-2.5-22b-dev | ![Q5_K_M][badge-Q5_K_M] | 18.12 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q5_K_M.gguf) |
| ltx-2.5-22b-dev | ![Q5_K_S][badge-Q5_K_S] | 15.89 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q5_K_S.gguf) |
| ltx-2.5-22b-dev | ![Q6_K][badge-Q6_K] | 18.62 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q6_K.gguf) |
| ltx-2.5-22b-dev | ![Q8_0][badge-Q8_0] | 23.60 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/dev/ltx-2.5-22b-dev-transformer-Q8_0.gguf) |
| ltx-2.5-22b-distilled | ![Q2_K][badge-Q2_K] | 12.13 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q2_K.gguf) |
| ltx-2.5-22b-distilled | ![Q3_K_M][badge-Q3_K_M] | 12.92 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q3_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q3_K_S][badge-Q3_K_S] | 12.65 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q3_K_S.gguf) |
| ltx-2.5-22b-distilled | ![Q4_0][badge-Q4_0] | 15.24 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q4_0.gguf) |
| ltx-2.5-22b-distilled | ![Q4_1][badge-Q4_1] | 15.53 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q4_1.gguf) |
| ltx-2.5-22b-distilled | ![Q4_K_M][badge-Q4_K_M] | 15.69 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q4_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q4_K_S][badge-Q4_K_S] | 15.33 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q4_K_S.gguf) |
| ltx-2.5-22b-distilled | ![Q5_0][badge-Q5_0] | 15.98 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q5_0.gguf) |
| ltx-2.5-22b-distilled | ![Q5_1][badge-Q5_1] | 16.26 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q5_1.gguf) |
| ltx-2.5-22b-distilled | ![Q5_K_M][badge-Q5_K_M] | 18.12 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q5_K_M.gguf) |
| ltx-2.5-22b-distilled | ![Q5_K_S][badge-Q5_K_S] | 15.89 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q5_K_S.gguf) |
| ltx-2.5-22b-distilled | ![Q6_K][badge-Q6_K] | 18.62 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q6_K.gguf) |
| ltx-2.5-22b-distilled | ![Q8_0][badge-Q8_0] | 23.60 GB | [![][gh-vantagewithai]](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/resolve/main/distilled/ltx-2.5-22b-distilled-transformer-Q8_0.gguf) |

</details>

<details>
  <summary>Other single-file GGUFs (ApolloRaines, EllaPriest45)</summary>

Single-quant GGUFs that don't fit the multi-quant sets above: a merged fine-tune, a paired text encoder, and community re-pack mirrors of quants already listed in [Checkpoints](#ckpt).

#### [ApolloRaines/LTX-2.5-22b-OmniGen-v12](https://huggingface.co/ApolloRaines/LTX-2.5-22b-OmniGen-v12)

Gated `auto` merge of **OmniGen v12** on LTX-2.5 (7 likes, t2v pipeline tag, `base_model: Lightricks/LTX-2.5` + `quantized`). Ships one quant only.

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| ltx-2.5-22b-omnigen-v12 | ![Q6_K][badge-Q6_K] | 18.62 GB | [![][gh-ApolloRaines]](https://huggingface.co/ApolloRaines/LTX-2.5-22b-OmniGen-v12/resolve/main/ltx-2.5-22b-omnigen-v12-Q6_K.gguf) |

◦ **Gated `auto`** — sign in to download; the file tree above is public, the weights are not. Use the tree API (`/api/models/ApolloRaines/LTX-2.5-22b-OmniGen-v12/tree/main`) to verify filenames on gated repos — a `401` from a resolve link proves nothing about the path (HF checks auth before the filename).

#### EllaPriest45 single-quant mirrors

Re-pack mirrors of quants that are already listed from their primary sources, plus one paired text encoder and one Joy-LTX derivative.

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| `LTX-2.5-Distilled` | ![Q4_K_M][badge-Q4_K_M] | 15.09 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.5_base/resolve/main/diffusionmodels_LTX-2.5-Distilled-Q4_K_M.gguf) |
| `Gemma-4-12b-with-proj-ltx-2.5` (text encoder) | ![Q5_K_M][badge-Q5_K_M] | 9.51 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.5_base/resolve/main/textencoder_gemma4-12b-with-proj-ltx-2.5-Q5_K_M.gguf) |
| `LTX 2.5` (Joy-LTX Distilled derivative) | ![Q4_KS][badge-Q4_KS] | 12.93 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.5_checkpoints/resolve/main/Joy-LTX%202.5%20Distilled%20Q4KS%20-%20LTX%202.5.gguf) |
| `LTX2.5` | ![Q3_K_M][badge-Q3_K_M] | 10.6 GB | [![EllaPriest45][gh-EllaPriest45]](https://huggingface.co/EllaPriest45/LTX2.5_checkpoints/resolve/main/LTX2.5%20Q3KM%20-%20LTX%202.5.gguf) |

◦ **EllaPriest45's LTX repos are split into sub-repos**, not one monorepo — see the [EllaPriest45 (model mirror)](#finetune-ellapriest45) subsection in Finetunes for the full map.

</details>

#### Special Quantization: PolarQuant Q5

**LTX-2.3 (22B) — PolarQuant Q5** is a bit-packed quantization method using Hadamard-Rotated Lloyd-Max Quantization. It achieves optimal Gaussian weight quantization via Hadamard rotation, delivering near-lossless quality with significant size reduction.

<details>
  <summary>Specification</summary>

  <img  alt="image" src="https://github.com/user-attachments/assets/2f7e3300-aadf-447e-acd8-695fb1110a77" />

| Specification | Value |
|--------------|-------|
| Parameters | 22B |
| Transformer Blocks | 48 |
| Hidden Dimension | 4096 |
| Layers Quantized | 1,347 (of 5,947 total tensors) |

**Compression Statistics:**

| Component | Original Size | PQ5 Packed | Reduction |
|-----------|--------------|------------|----------|
| Transformer (1,347 layers) | 37 GB | 4.6 GB | **-88%** |
| VAE + Skip (4,600 layers) | 9.1 GB | 9.1 GB | BF16 kept |
| Upscalers | 1.3 GB | 1.3 GB | BF16 kept |
| **Total** | **46.2 GB** | **15 GB** | **-68%** |

<img alt="image" src="https://github.com/user-attachments/assets/5f833dc6-91b5-4aae-b33e-59e498fa5aa3" />


**Quality Metrics:**
- Cosine Similarity: **0.9986** (near-lossless)
- Download Size: **15 GB**
- Beats torchao INT4 on perplexity (PPL)

**Hardware Requirements:**

| GPU | VRAM | Status |
|-----|------|--------|
| A100 (80 GB) | 80 GB | Full speed |
| A100 (40 GB) | 40 GB | Recommended |
| RTX 4090 (24 GB) | 24 GB | With offloading |

**Key Features:**
- Mixed precision approach: transformer heavily quantized (-88%) while VAE remains BF16
- 5-bit bit-packed representation (Q5)
- 50-65% smaller than original with zero quality loss
- One-command setup with easy generation wrapper
</details>

| Model | Size | Download |
| :--- | :---: | :--- |
| `LTX-2.3-22B-PolarQuant-Q5` | 15 GB | [![](https://img.shields.io/badge/caiovicentino1-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/caiovicentino1/LTX-2.3-22B-PolarQuant-Q5) |

*Installation:* `pip install safetensors huggingface_hub scipy`
*ArXiv Reference:* [2603.29078](https://arxiv.org/abs/2603.29078)

#### Harsha001 ROCm FP4 (AMD)

**ROCm-FPX / ROCm-FP4** is an AMD-specific bit-packed FP4 format for [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp); the repo carries the `sdcpp-rocmfpx.patch` that teaches it the format. Both files are built from the **uncensored** LTX-2.5 dev stack (`base_model: Lightricks/LTX-2.5`) and the repo is **gated** - sign in to Hugging Face to download, and verify the paths against the tree API, not a range GET.

| File | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `LTX-2.5-22B-dev-Q4_0_ROCMFP4.gguf` | ![rocmfp4][badge-rocmfp4] | 14.74 GB | [![][gh-Harsha001]](https://huggingface.co/Harsha001/LTX-2.5-22B-dev-uncensored-ROCmFPX/resolve/main/LTX-2.5-22B-dev-Q4_0_ROCMFP4.gguf) |
| `gemma4-12b-heretic-with-proj-ltx-2.5-Q8_0_ROCMFPX.gguf` | ![rocmfpx][badge-rocmfpx] | 14.67 GB | [![][gh-Harsha001]](https://huggingface.co/Harsha001/LTX-2.5-22B-dev-uncensored-ROCmFPX/resolve/main/gemma4-12b-heretic-with-proj-ltx-2.5-Q8_0_ROCMFPX.gguf) |

◦ The transformer is `Q4_0` in **ROCm-FP4**; the text encoder is `Q8_0` in **ROCm-FPX**, the higher-precision sibling format (the encoder copy is listed in block 40). The repo also keeps the `build/` scripts that produced both files and `te_delta_stats.json`, the encoder-delta report.

#### RhoCassiopeiae — SoL-Refiner LTX-2.3 One-Step GGUF

Community GGUF quants of NVIDIA's [SoL-Refiner LTX-2.3 One-Step](https://huggingface.co/Efficient-Large-Model/SoL-Refiner-LTX-2.3-One-Step) — the one-step 2x latent-upscaling refiner already described under [models](#models) - by **RhoCassiopeiae**, packaged for the [Chromastering](https://www.chromastering.app) video app. The canonical repo id is `SoL-Refiner-LTX-2.3-OneStep-Chromastering`; the older `SoL-Refiner-LTX-2.3-GGUF` links in the card redirect here. Two families: **full** (original audio-video tensor structure) and **video-only** (audio and cross-modal tensors removed — requires an inference engine that does not expect them). Sizes from the live tree, decimal GB.

| File | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| `ltx23_sol_q4_K.gguf` (full) | ![Q4_K][badge-Q4_K] | 12.76 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_q4_K.gguf) |
| `ltx23_sol_q6_k.gguf` (full) | ![Q6_K][badge-Q6_K] | 17.55 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_q6_k.gguf) |
| `ltx23_sol_q8_0.gguf` (full) | ![Q8_0][badge-Q8_0] | 22.04 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_q8_0.gguf) |
| `ltx23_sol_video_q4_k.gguf` (video only) | ![Q4_K][badge-Q4_K] | 9.16 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_video_q4_k.gguf) |
| `ltx23_sol_video_q6_k.gguf` (video only) | ![Q6_K][badge-Q6_K] | 12.49 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_video_q6_k.gguf) |
| `ltx23_sol_video_q8_0.gguf` (video only) | ![Q8_0][badge-Q8_0] | 15.61 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_video_q8_0.gguf) |
| `ltx23_sol_context.f32` (shared context) | — | 25.17 MB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_context.f32) |
| `ltx23_sol_upsampler.safetensors` (shared x2 upsampler) | ![bf16][badge-bf16] | 1.00 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_upsampler.safetensors) |
| `ltx23_sol_vae.safetensors` (shared video VAE) | ![bf16][badge-bf16] | 1.45 GB | [![][gh-RhoCassiopeiae]](https://huggingface.co/RhoCassiopeiae/SoL-Refiner-LTX-2.3-OneStep-Chromastering/resolve/main/ltx23_sol_vae.safetensors) |

◦ The whole repo is **92.08 GB**; the shared context / upsampler / VAE are not alternative quants. Community modifications under the LTX-2 Community License, not NVIDIA or Lightricks releases; the repo ships licenses and `NOTICE.md` but no quantization implementation or workflow.

<p id="mlx" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇</p>

## ▓ MLX (Apple Silicon)

MLX conversions are **safetensors for Apple Silicon (Metal)** - a different runtime family from the CUDA builds above, not a GGUF variant. They load natively through `mlx-lm`, the `ltx-2-mlx` Python runtime, `ltx-2-mlx-swift` and **[mlx-serve](https://mlxserve.com)**. Every pack is **split per component** (`transformer-*`, `connector`, `vae_*`, `vocoder`, `audio_vae`, `spatial_upscaler_*`, `temporal_upscaler_*`, `gemma4-12b-ltx-v1/`), so you only download what your pipeline actually needs.

Quantized packs keep the **non-quantized layers in BF16**: the 4-bit / 8-bit payload is stored as packed `U32` tensors next to BF16 tensors and F32 scales, so the on-disk size stays well above a pure 4-bit / 8-bit model. The bit width and group size are recorded in each repo's `quantize_config.json` (`bits`, `group_size`, `only_transformer_blocks`).

<details>
  <summary><b>mlx-community</b> - LTX-2.5 (bf16)</summary>

**[`mlx-community/ltx-2.5-mlx`](https://huggingface.co/mlx-community/ltx-2.5-mlx)** - The reference MLX conversion of `Lightricks/LTX-2.5` - full bf16, no quantization. Ships **both** the `dev` and the `distilled` transformer plus the Gemma-4-12b text encoder, the connector, the whole VAE family and both upscalers.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-dev.safetensors` | ![bf16][badge-bf16] | 37.99 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/transformer-dev.safetensors) |
| `transformer-distilled.safetensors` | ![bf16][badge-bf16] | 37.99 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/connector.safetensors) |
| `gemma4-12b-ltx-v1/model.safetensors` | ![bf16][badge-bf16] | 23.81 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/gemma4-12b-ltx-v1/model.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/vae_decoder.safetensors) |
| `vae_decoder_pruna.safetensors` | ![bf16][badge-bf16] | 690.03 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/vae_decoder_pruna.safetensors) |
| `vae_diffusion_decoder.safetensors` | ![bf16][badge-bf16] | 834.32 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/vae_diffusion_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/audio_vae.safetensors) |
| `duration_head.safetensors` | ![bf16][badge-bf16] | 3.81 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/duration_head.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>mlx-community</b> - LTX-2.5 (q8)</summary>

**[`mlx-community/ltx-2.5-mlx-q8`](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8)** - The **q8 text-encoder half** of the pack above - it deliberately ships **no transformer**: pair it with the bf16 `transformer-dev` / `transformer-distilled` from `mlx-community/ltx-2.5-mlx`. The Gemma-4-12b encoder is stored as packed `U32` at 8-bit.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/connector.safetensors) |
| `gemma4-12b-ltx-v1/model-00001-of-00003.safetensors` | ![q8][badge-mlxq8] | 5.32 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/gemma4-12b-ltx-v1/model-00001-of-00003.safetensors) |
| `gemma4-12b-ltx-v1/model-00002-of-00003.safetensors` | ![q8][badge-mlxq8] | 5.32 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/gemma4-12b-ltx-v1/model-00002-of-00003.safetensors) |
| `gemma4-12b-ltx-v1/model-00003-of-00003.safetensors` | ![q8][badge-mlxq8] | 2.96 GB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/gemma4-12b-ltx-v1/model-00003-of-00003.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/vae_decoder.safetensors) |
| `vae_decoder_pruna.safetensors` | ![bf16][badge-bf16] | 690.03 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/vae_decoder_pruna.safetensors) |
| `vae_diffusion_decoder.safetensors` | ![bf16][badge-bf16] | 834.32 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/vae_diffusion_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/audio_vae.safetensors) |
| `duration_head.safetensors` | ![bf16][badge-bf16] | 3.81 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/duration_head.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-mlx-community]](https://huggingface.co/mlx-community/ltx-2.5-mlx-q8/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>dgrauet</b> - LTX-2.3 (bf16)</summary>

**[`dgrauet/ltx-2.3-mlx`](https://huggingface.co/dgrauet/ltx-2.3-mlx)** - Reference bf16 MLX conversion of LTX-2.3. Carries the `dev`, `distilled` and `distilled-1.1` transformers plus both rank-384 distilled LoRAs (`384` and `384-1.1`).

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-dev.safetensors` | ![bf16][badge-bf16] | 37.99 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/transformer-dev.safetensors) |
| `transformer-distilled-1.1.safetensors` | ![bf16][badge-bf16] | 37.99 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/transformer-distilled-1.1.safetensors) |
| `transformer-distilled.safetensors` | ![bf16][badge-bf16] | 37.99 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/connector.safetensors) |
| `ltx-2.3-22b-distilled-lora-384-1.1.safetensors` | ![bf16][badge-bf16] | 7.61 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/ltx-2.3-22b-distilled-lora-384-1.1.safetensors) |
| `ltx-2.3-22b-distilled-lora-384.safetensors` | ![bf16][badge-bf16] | 7.61 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/ltx-2.3-22b-distilled-lora-384.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/vae_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x1_5_v1_0.safetensors` | ![bf16][badge-bf16] | 1.09 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/spatial_upscaler_x1_5_v1_0.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>dgrauet</b> - LTX-2.3 (q4)</summary>

**[`dgrauet/ltx-2.3-mlx-q4`](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4)** - 4-bit MLX pack (`bits: 4`, `group_size: 64`, transformer blocks only) - the most downloaded MLX conversion of LTX-2.3. Still carries the bf16 rank-384 distilled LoRAs.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-dev.safetensors` | ![q4][badge-mlxq4] | 11.32 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/transformer-dev.safetensors) |
| `transformer-distilled-1.1.safetensors` | ![q4][badge-mlxq4] | 11.32 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/transformer-distilled-1.1.safetensors) |
| `transformer-distilled.safetensors` | ![q4][badge-mlxq4] | 11.32 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/connector.safetensors) |
| `ltx-2.3-22b-distilled-lora-384-1.1.safetensors` | ![bf16][badge-bf16] | 7.61 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/ltx-2.3-22b-distilled-lora-384-1.1.safetensors) |
| `ltx-2.3-22b-distilled-lora-384.safetensors` | ![bf16][badge-bf16] | 7.61 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/ltx-2.3-22b-distilled-lora-384.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/vae_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x1_5_v1_0.safetensors` | ![bf16][badge-bf16] | 1.09 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/spatial_upscaler_x1_5_v1_0.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q4/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>dgrauet</b> - LTX-2.3 (q8)</summary>

**[`dgrauet/ltx-2.3-mlx-q8`](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8)** - 8-bit MLX pack (`bits: 8`, `group_size: 64`, transformer blocks only) - the middle ground between the bf16 and 4-bit packs.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-dev.safetensors` | ![q8][badge-mlxq8] | 20.60 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/transformer-dev.safetensors) |
| `transformer-distilled-1.1.safetensors` | ![q8][badge-mlxq8] | 20.60 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/transformer-distilled-1.1.safetensors) |
| `transformer-distilled.safetensors` | ![q8][badge-mlxq8] | 20.60 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/connector.safetensors) |
| `ltx-2.3-22b-distilled-lora-384-1.1.safetensors` | ![bf16][badge-bf16] | 7.61 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/ltx-2.3-22b-distilled-lora-384-1.1.safetensors) |
| `ltx-2.3-22b-distilled-lora-384.safetensors` | ![bf16][badge-bf16] | 7.61 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/ltx-2.3-22b-distilled-lora-384.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/vae_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x1_5_v1_0.safetensors` | ![bf16][badge-bf16] | 1.09 GB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/spatial_upscaler_x1_5_v1_0.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-dgrauet]](https://huggingface.co/dgrauet/ltx-2.3-mlx-q8/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>ddalcu</b> - LTX-2.5 (q4)</summary>

**[`ddalcu/LTX-2.5-MLX-Serve-4bit`](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit)** - Self-contained 4-bit pack for **[mlx-serve](https://mlxserve.com)**, the native Zig MLX server for Apple Silicon. The text encoder is inside the pack, so nothing else downloads. Ships a `split_model.json` manifest.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-dev.safetensors` | ![q4][badge-mlxq4] | 11.32 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/transformer-dev.safetensors) |
| `transformer-distilled.safetensors` | ![q4][badge-mlxq4] | 11.32 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/connector.safetensors) |
| `gemma4-12b-ltx-v1/model.safetensors` | ![q4][badge-mlxq4] | 6.70 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/gemma4-12b-ltx-v1/model.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/vae_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>ddalcu</b> - LTX-2.5 (q8)</summary>

**[`ddalcu/LTX-2.5-MLX-Serve-8bit`](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit)** - The 8-bit sibling of the mlx-serve pack - same layout, wider payload, plus the `vae_diffusion_decoder`.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-dev.safetensors` | ![q8][badge-mlxq8] | 20.60 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/transformer-dev.safetensors) |
| `transformer-distilled.safetensors` | ![q8][badge-mlxq8] | 20.60 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/connector.safetensors) |
| `gemma4-12b-ltx-v1/model.safetensors` | ![q8][badge-mlxq8] | 12.65 GB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/gemma4-12b-ltx-v1/model.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/vae_decoder.safetensors) |
| `vae_diffusion_decoder.safetensors` | ![bf16][badge-bf16] | 834.32 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/vae_diffusion_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-ddalcu]](https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-8bit/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>MrMofer</b> - LTX-2.5 (q8)</summary>

**[`MrMofer/ltx-2.5-mlx-q8`](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8)** - 8-bit MLX conversion of LTX-2.5 with the rank-450 distilled LoRA included. The text encoder lives in a `text_encoder/` folder rather than `gemma4-12b-ltx-v1/`.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-dev.safetensors` | ![q8][badge-mlxq8] | 20.60 GB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/transformer-dev.safetensors) |
| `transformer-distilled.safetensors` | ![q8][badge-mlxq8] | 20.60 GB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/connector.safetensors) |
| `text_encoder/model.safetensors` | ![q4][badge-mlxq4] | 8.15 GB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/text_encoder/model.safetensors) |
| `ltx-2.5-22b-distilled-lora-450.safetensors` | ![bf16][badge-bf16] | 8.90 GB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/ltx-2.5-22b-distilled-lora-450.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/vae_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/audio_vae.safetensors) |
| `duration_head.safetensors` | ![bf16][badge-bf16] | 3.81 MB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/duration_head.safetensors) |
| `spatial_upscaler_x2.safetensors` | ![bf16][badge-bf16] | 995.74 MB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/spatial_upscaler_x2.safetensors) |
| `temporal_upscaler_x2.safetensors` | ![bf16][badge-bf16] | 261.94 MB | [![][gh-MrMofer]](https://huggingface.co/MrMofer/ltx-2.5-mlx-q8/resolve/main/temporal_upscaler_x2.safetensors) |

</details>

<details>
  <summary><b>notapalindrome</b> - LTX-2.3 (q4)</summary>

**[`notapalindrome/ltx23-mlx-av-q4`](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4)** - 4-bit MLX conversion of LTX-2.3 with joint **audio + video** (`mlx-av`). Quantizes the whole model, not just the transformer blocks.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer.safetensors` | ![q4][badge-mlxq4] | 11.35 GB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/transformer.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/connector.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/vae_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.88 MB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.30 MB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 63.84 MB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x1_5_v1_0.safetensors` | ![bf16][badge-bf16] | 1.09 GB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/spatial_upscaler_x1_5_v1_0.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.74 MB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `upsampler.safetensors` | ![bf16][badge-bf16] | 995.74 MB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/upsampler.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.94 MB | [![][gh-notapalindrome]](https://huggingface.co/notapalindrome/ltx23-mlx-av-q4/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>xocialize</b> - LTX-2.3 (bf16)</summary>

**[`xocialize/ltx-2.3-mlx`](https://huggingface.co/xocialize/ltx-2.3-mlx)** - bf16 MLX conversion of LTX-2.3 carrying the `distilled` transformer only - the compact option for the `ltx-2-mlx` Python runtime.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-distilled.safetensors` | ![bf16][badge-bf16] | 37.99 GB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/connector.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/vae_decoder.safetensors) |
| `vae_decoder_pruna.safetensors` | ![bf16][badge-bf16] | 690.03 MB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/vae_decoder_pruna.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x1_5_v1_0.safetensors` | ![bf16][badge-bf16] | 1.09 GB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/spatial_upscaler_x1_5_v1_0.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-xocialize]](https://huggingface.co/xocialize/ltx-2.3-mlx/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>

<details>
  <summary><b>MLXBits</b> - LTX-2.3 (q4)</summary>

**[`MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4`](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4)** - 4-bit MLX conversion of the **10Eros v1.3 DMD** distilled LTX-2.3 merge (`bits: 4`, `group_size: 32`).

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer-distilled.safetensors` | ![q4][badge-mlxq4] | 12.47 GB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/transformer-distilled.safetensors) |
| `connector.safetensors` | ![bf16][badge-bf16] | 6.34 GB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/connector.safetensors) |
| `vae_decoder.safetensors` | ![bf16][badge-bf16] | 814.35 MB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/vae_decoder.safetensors) |
| `vae_encoder.safetensors` | ![bf16][badge-bf16] | 637.89 MB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/vae_encoder.safetensors) |
| `vocoder.safetensors` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/vocoder.safetensors) |
| `audio_vae.safetensors` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/audio_vae.safetensors) |
| `spatial_upscaler_x1_5_v1_0.safetensors` | ![bf16][badge-bf16] | 1.09 GB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/spatial_upscaler_x1_5_v1_0.safetensors) |
| `spatial_upscaler_x2_v1_1.safetensors` | ![bf16][badge-bf16] | 995.75 MB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/spatial_upscaler_x2_v1_1.safetensors) |
| `temporal_upscaler_x2_v1_0.safetensors` | ![bf16][badge-bf16] | 261.95 MB | [![][gh-MLXBits]](https://huggingface.co/MLXBits/ltx-2.3-10eros-v1.3-dmd-mlx-q4/resolve/main/temporal_upscaler_x2_v1_0.safetensors) |

</details>
<p id="text-encoder" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ Text Encoders

LTX-2/2.3 require Gemma-3-12b variants with text projection layers. **LTX-2.5 ships with a Gemma-4-12B** text encoder — see the ▣ Gemma-4-12b section below.

### ▣ Comfy-Org Optimized Encoders

Official and optimized versions for ComfyUI.

| Model Name | Size | Download |
| :--- | :--- | :---: |
| `gemma_3_12B_it` | 24.4 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/ltx-2/resolve/main/split_files/text_encoders/gemma_3_12B_it.safetensors?download=true) |
| `gemma_3_12B_it_fpmixed` | 13.7 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/ltx-2/resolve/main/split_files/text_encoders/gemma_3_12B_it_fpmixed.safetensors?download=true) |
| `gemma_3_12B_it_fp8_scaled` | 13.2 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/ltx-2/resolve/main/split_files/text_encoders/gemma_3_12B_it_fp8_scaled.safetensors?download=true) |
| `gemma_3_12B_it_fp4_mixed` |  9.5 GB | [![][gh-Comfy--Org]](https://huggingface.co/Comfy-Org/ltx-2/resolve/main/split_files/text_encoders/gemma_3_12B_it_fp4_mixed.safetensors?download=true) |
| `gemma_3_12B_it-int8tensormixed` | 13.2 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/gemma_3_12B_it-int8tensormixed.safetensors) |
| `gemma_3_12B_it-int8mixedblockwise` | 13.6 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/gemma_3_12B_it_int8mixedblockwise.safetensors) |
| `gemma_3_12B_it-int8mixedtensorwise` | 14.1 GB | [![][gh-silveroxides]](https://huggingface.co/silveroxides/LTX-2.3-Quants/resolve/main/gemma_3_12B_it_int8mixedtensorwise.safetensors) |
| `gemma_3_12B_it-int8tensormixed` | 13.2 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/LTX-2.3-INT8/resolve/main/gemma_3_12B_it-int8tensormixed.safetensors) |
| `text_projection_fp8` | 1.16 GB | [![][gh-Winnougan]](https://huggingface.co/Winnougan/LTX-2.3-INT8/resolve/main/ltx-2.3_text_projection_fp8.safetensors) |

* `gemma_3_12B_it_fpmixed`: Experimental quant. Should be better than the fp8 scaled
* `gemma_3_12B_it_fp4_mixed`: 90% fp4 layers
**Note:** mxfp8mixed quantization requires a custom fork of ComfyUI-Kitchen with mxfp8 support. Standard ComfyUI setups don't.

<p id="enc-gemma3-gguf" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Gemma-3-12b-it GGUF (stock encoder)

GGUF conversion of the **stock** `google/gemma-3-12b-it` — the same weights Comfy-Org ships as `gemma_3_12B_it.safetensors` — from [unsloth/gemma-3-12b-it-GGUF](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF), for **ComfyUI-GGUF** low-VRAM setups. The **text projection** stays a separate file: pair any of these with `text_projection_fp8` (or `ltx-2.3_text_projection_bf16`) from the table above. The `mmproj-BF16/F16/F32.gguf` files in the same repo are the Gemma-3 *vision* projector and are **not** needed for LTX.

| Quant | Size | Download |
| :---: | :---: | :---: |
| ![BF16][badge-BF16] | 23.54 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-BF16.gguf) |
| ![IQ4_NL][badge-IQ4_NL] | 6.89 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-IQ4_NL.gguf) |
| ![IQ4_XS][badge-IQ4_XS] | 6.55 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-IQ4_XS.gguf) |
| ![Q2_K][badge-Q2_K] | 4.77 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q2_K.gguf) |
| ![Q3_K_M][badge-Q3_K_M] | 6.01 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q3_K_M.gguf) |
| ![Q3_K_S][badge-Q3_K_S] | 5.46 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q3_K_S.gguf) |
| ![Q4_0][badge-Q4_0] | 6.91 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q4_0.gguf) |
| ![Q4_1][badge-Q4_1] | 7.56 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q4_1.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 7.3 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 6.94 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q4_K_S.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 8.45 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 8.23 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q5_K_S.gguf) |
| ![Q6_K][badge-Q6_K] | 9.66 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q6_K.gguf) |
| ![Q8_0][badge-Q8_0] | 12.51 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-Q8_0.gguf) |
| ![UD-IQ1_M][badge-UD-IQ1_M] | 3.25 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-IQ1_M.gguf) |
| ![UD-IQ1_S][badge-UD-IQ1_S] | 3.06 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-IQ1_S.gguf) |
| ![UD-IQ2_M][badge-UD-IQ2_M] | 4.37 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-IQ2_M.gguf) |
| ![UD-IQ2_XXS][badge-UD-IQ2_XXS] | 3.6 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-IQ2_XXS.gguf) |
| ![UD-IQ3_XXS][badge-UD-IQ3_XXS] | 4.83 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-IQ3_XXS.gguf) |
| ![UD-Q2_K_XL][badge-UD-Q2_K_XL] | 4.86 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-Q2_K_XL.gguf) |
| ![UD-Q3_K_XL][badge-UD-Q3_K_XL] | 6.14 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-Q3_K_XL.gguf) |
| ![UD-Q4_K_XL][badge-UD-Q4_K_XL] | 7.43 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-Q4_K_XL.gguf) |
| ![UD-Q5_K_XL][badge-UD-Q5_K_XL] | 8.46 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-Q5_K_XL.gguf) |
| ![UD-Q6_K_XL][badge-UD-Q6_K_XL] | 10.56 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-Q6_K_XL.gguf) |
| ![UD-Q8_K_XL][badge-UD-Q8_K_XL] | 14.39 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/resolve/main/gemma-3-12b-it-UD-Q8_K_XL.gguf) |

◦ **EllaPriest45 mirror** — the same Q4_K_M file is re-packed byte-for-byte (7,300,778,336 B) as [`Text Encoder - Gemma-3-12b-it-Q4_K_M.gguf`](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/Text%20Encoder%20-%20Gemma-3-12b-it-Q4_K_M.gguf) inside the `EllaPriest45/LTX2.3_base` drop folder — no separate download needed.

<a id="enc-gemma3-qat"></a>

### ▣ Gemma-3-12b-it QAT (Lightricks)

The **official** Gemma-3-12B-it encoder for LTX-2 / LTX-2.3 is the Google **quantization-aware-trained** release `gemma-3-12b-it-qat-q4_0`. Lightricks publishes it here as the **unquantized** checkpoint, so the `Q4_0` quantization is applied locally. LTX-2.5 replaced this encoder with **Gemma-4-12b** (see above).

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `gemma-3-12b-it-qat-q4_0-unquantized` | ![bf16][badge-bf16] | 24.37 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/gemma-3-12b-it-qat-q4_0-unquantized) |

◦ **Unquantized on purpose** - the model card states the checkpoint is *unquantized* and must be quantized to `Q4_0` with your own tool before use. The 5 shards total **24374793024 B** (24.37 GB); `model.safetensors.index.json` maps the parameter names across them. QAT lets the quantized build keep bfloat16-grade quality at a fraction of the memory.

◦ The [WanGP LTX-2 Model Pack](#apps) ships the already-quantized variant (`gemma-3-12b-it-qat-q4_0`, 24.4 GB) plus a quanto build (13.2 GB).

<p id="enc-abliterated" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Gemma-3-12b Abliterated

#### Why Choose Abliterated Encoders?

Standard Gemma models often incorporate safety alignment that "sanitizes" or weakens specific concepts within prompt embeddings. Even when the model doesn't explicitly refuse a request, this internal filtering can dilute creative intent. For LTX-2 video generation, using a standard encoder often results in:

* **Reduced Prompt Adherence:** Key stylistic or descriptive terms may be ignored or weakened.
* **Visual Softening:** Visual intensity and fine details are often "muted" to fit generic safety profiles.
* **Concept Dilution:** Complex or niche creative requests are subtly altered, leading to less faithful representations of your vision.

**Abliteration** bypasses these restrictive alignment layers, allowing the encoder to translate your prompts into embeddings with maximum fidelity. This ensures LTX-2 receives the most accurate and un-filtered instructions possible.

<details>
  <summary>Gemma-3-12b-Abliterated (FusionCow)</summary>

Fixed versions of the abliterated Gemma-3-12b-it model by [FusionCow](https://huggingface.co/FusionCow/Gemma-3-12b-Abliterated-LTX2), modified specifically for compatibility with LTX-2. The [original model](https://huggingface.co/mlabonne/gemma-3-12b-it-abliterated-v2)

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `Gemma ablit fixed` | ![bf16][badge-bf16] | 23.5 GB | [![][gh-FusionCow]](https://huggingface.co/FusionCow/Gemma-3-12b-Abliterated-LTX2/resolve/main/gemma_ablit_fixed_bf16.safetensors?download=true) |
| `Gemma ablit fixed` | ![fp8][badge-fp8] | 13.8 GB | [![][gh-FusionCow]](https://huggingface.co/FusionCow/Gemma-3-12b-Abliterated-LTX2/resolve/main/gemma_ablit_fixed_fp8.safetensors?download=true) |

</details>

<details>
  <summary>Sikaworld1990 Gemma-3-12b Abliterated</summary>

NVFP4 quantization variants by [Sikaworld1990](https://huggingface.co/Sikaworld1990) optimized for Blackwell GPUs.

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `Gemma-3-12b QAT Abliterated FP4` | ![NVFP4-HF](https://img.shields.io/badge/NVFP4--HF-6f42c1?style=flat-square) | 12.1 GB | [![][gh-Sikaworld1990]](https://huggingface.co/Sikaworld1990/gemma-3-12b-qat-abliterated-sikaworld-fp4-ltx2/resolve/main/Gemma3-12B-NVFP4-Sikaworld-HF.safetensors) |
| `Gemma-3-12b QAT Abliterated FP4` | ![NVFP4-Pure](https://img.shields.io/badge/NVFP4--Pure-6f42c1?style=flat-square) | 8.91 GB | [![][gh-Sikaworld1990]](https://huggingface.co/Sikaworld1990/gemma-3-12b-qat-abliterated-sikaworld-fp4-ltx2/resolve/main/Gemma3-12B-NVFP4-Sikaworld-Pure.safetensors) |
| `Gemma-3-12b HereticX Abliterated` | ![bf16][badge-bf16] | 15 GB | [![][gh-Sikaworld1990]](https://huggingface.co/Sikaworld1990/gemma3-12B-hereticx-sikaworld-ltx-2/resolve/main/gemma3-12B-hereticx-sikaworld.safetensors) |
| `Gemma-3-12b High-Fidelity Abliterated` | ![bf16][badge-bf16] | 14.1 GB | [![][gh-Sikaworld1990]](https://huggingface.co/Sikaworld1990/gemma-3-12b-it-abliterated-sikaworld-high-fidelity-edition-Ltx-2/resolve/main/gemma-3-12b-it-abliterated-sikaworld-high-fidelity-edition.safetensors) |

* FP4-HF: High-fidelity mixed precision calibration
* FP4-Pure: Pure FP4 quantization for maximum compression
* HereticX: Uncensored variant with maximum prompt fidelity
* High-Fidelity: Optimized for quality with better detail preservation

</details>

<details>
  <summary>TenStrip — abliterated Gemma-3-12b with bi-projections</summary>

The encoder shipped inside [`TenStrip/LTX2.3-10Eros`](https://huggingface.co/TenStrip/LTX2.3-10Eros) — a single fp8mixed file that lives under `text_encoders/` in the checkpoint repo itself, so it is versioned with the 10Eros merge rather than released separately.

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `gemma-3-12b-it-ablit-norms-biproj-fp8mixed` | ![fp8][badge-fp8] | 12.78 GB | [![TenStrip][gh-TenStrip]](https://huggingface.co/TenStrip/LTX2.3-10Eros/resolve/main/text_encoders/gemma-3-12b-it-ablit-norms-biproj-fp8mixed.safetensors) |

* **ablit** — abliterated (alignment layers removed) · **norms** — RMS-norm handling adjusted · **biproj** — carries the text **bi-projection** layers that LTX-2/2.3 need, so it is a drop-in replacement for the stock Gemma-3-12b encoder.
* Verified by header: 1,299 tensors (`model.layers` × 1296 + `model.embed_tokens` + `model.norm` + `spiece_model`), dtypes F32 × 336, BF16 × 290, F8_E4M3 × 336, U8 × 337 → fp8mixed.

</details>

<p id="enc-heretic" align="center">· · · · · · · · · · · · · ·</p>

### ▣ Gemma-3-12b IT Heretic

Models by [DreamFast](https://huggingface.co/DreamFast). "Heretic" lineage bypasses alignment/restriction layers in the text encoder so LTX-2/2.3 receives the most faithful prompt embeddings. Two upstream versions (v1, v2) plus an AX1Y2JP ultra-uncensored fork and a 3rd-party mradermacher imatrix GGUF re-quant set.

<details>
  <summary>Heretic v1 — DreamFast (bf16 + fp8 + 8 GGUFs)</summary>

#### Safetensors

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `Gemma_3_12B_it Heretic` | ![bf16][badge-bf16] | 23.5 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/comfyui/gemma_3_12B_it_heretic.safetensors) |
| `Gemma_3_12B_it Heretic` | ![fp8][badge-fp8] | 12.8 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/comfyui/gemma_3_12B_it_heretic_fp8_e4m3fn.safetensors) |

#### GGUF

| Quant | Size | Download |
| :---: | :---: | :---: |
| ![F16][badge-F16] | 23.54 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-f16.gguf) |
| ![Q8_0][badge-Q8_0] | 12.51 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-Q8_0.gguf) |
| ![Q6_K][badge-Q6_K] | 9.7 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-Q6_K.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 8.4 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 8.2 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-Q5_K_S.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 7.3 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 6.9 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-Q4_K_S.gguf) |
| ![Q3_K_M][badge-Q3_K_M] | 6.01 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic/resolve/main/gguf/gemma-3-12b-it-heretic-Q3_K_M.gguf) |

</details>

<details>
  <summary>Heretic v2 — DreamFast (5 safetensors + 8 GGUFs)</summary>

#### Safetensors

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `gemma-3-12b-it-heretic-v2` | ![bf16][badge-bf16] | 24.38 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/comfyui/gemma-3-12b-it-heretic-v2.safetensors) |
| `gemma-3-12b-it-heretic-v2` | ![fp8][badge-fp8] | 13.21 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/comfyui/gemma-3-12b-it-heretic-v2_fp8_e4m3fn.safetensors) |
| `gemma-3-12b-it-heretic-v2` | ![int8tensormixed][badge-int8tensormixed] | 13.22 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/comfyui/gemma-3-12b-it-heretic-v2_int8.safetensors) |
| `gemma-3-12b-it-heretic-v2` | ![mxfp8mixed][badge-mxfp8mixed] | 13.56 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/comfyui/gemma-3-12b-it-heretic-v2_mxfp8.safetensors) |
| `gemma-3-12b-it-heretic-v2` | ![nvfp4][badge-nvfp4] | 8.32 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/comfyui/gemma-3-12b-it-heretic-v2_nvfp4.safetensors) |

#### GGUF

| Quant | Size | Download |
| :---: | :---: | :---: |
| ![F16][badge-F16] | 23.54 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-f16.gguf) |
| ![Q8_0][badge-Q8_0] | 12.51 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-Q8_0.gguf) |
| ![Q6_K][badge-Q6_K] | 9.66 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-Q6_K.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 8.45 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 8.23 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-Q5_K_S.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 7.3 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 6.94 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-Q4_K_S.gguf) |
| ![Q3_K_M][badge-Q3_K_M] | 6.01 GB | [![][gh-DreamFast]](https://huggingface.co/DreamFast/gemma-3-12b-it-heretic-v2/resolve/main/gguf/gemma-3-12b-it-heretic-v2-Q3_K_M.gguf) |

</details>

<details>
  <summary>AX1Y2JP Ultra-Uncensored Heretic ComfyUI fp8_scaled</summary>

Ultra-uncensored fork of the Heretic encoder, fp8-scaled and ComfyUI-ready. Single safetensors by [AX1Y2JP](https://huggingface.co/AX1Y2JP).

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `gemma-3-12b-it-heretic` (ultra-uncensored) | ![fp8][badge-fp8] | 13.62 GB | [![][gh-AX1Y2JP]](https://huggingface.co/AX1Y2JP/Gemma-3-12B-IT-Ultra-Uncensored-Heretic-ComfyUI-fp8/resolve/main/gemma-3-12b-it-heretic-fp8_scaled.safetensors) |

</details>

<details>
  <summary>mradermacher imatrix GGUF re-quant of Heretic v2 (24 quants)</summary>

Third-party imatrix (importance-matrix) re-quantization of DreamFast's Heretic v2 by [mradermacher](https://huggingface.co/mradermacher). Covers the full i1-IQ* and i1-Q*_K* family for low-VRAM use. Sizes verified from the repo file list.

| Quant | Size | Download |
| :---: | :---: | :---: |
| ![IQ1_M][badge-IQ1_M] | 3.16 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ1_M.gguf) |
| ![IQ1_S][badge-IQ1_S] | 2.95 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ1_S.gguf) |
| ![IQ2_M][badge-IQ2_M] | 4.31 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ2_M.gguf) |
| ![IQ2_S][badge-IQ2_S] | 4.02 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ2_S.gguf) |
| ![IQ2_XS][badge-IQ2_XS] | 3.84 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ2_XS.gguf) |
| ![IQ2_XXS][badge-IQ2_XXS] | 3.53 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ2_XXS.gguf) |
| ![IQ3_M][badge-IQ3_M] | 5.66 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ3_M.gguf) |
| ![IQ3_S][badge-IQ3_S] | 5.46 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ3_S.gguf) |
| ![IQ3_XS][badge-IQ3_XS] | 5.21 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ3_XS.gguf) |
| ![IQ3_XXS][badge-IQ3_XXS] | 4.78 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ3_XXS.gguf) |
| ![IQ4_NL][badge-IQ4_NL] | 6.89 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ4_NL.gguf) |
| ![IQ4_XS][badge-IQ4_XS] | 6.55 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-IQ4_XS.gguf) |
| ![Q2_K][badge-Q2_K] | 4.77 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q2_K.gguf) |
| ![Q2_K_S][badge-Q2_K_S] | 4.45 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q2_K_S.gguf) |
| ![Q3_K_L][badge-Q3_K_L] | 6.48 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q3_K_L.gguf) |
| ![Q3_K_M][badge-Q3_K_M] | 6.01 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q3_K_M.gguf) |
| ![Q3_K_S][badge-Q3_K_S] | 5.46 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q3_K_S.gguf) |
| ![Q4_0][badge-Q4_0] | 6.91 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q4_0.gguf) |
| ![Q4_1][badge-Q4_1] | 7.56 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q4_1.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 7.3 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q4_K_M.gguf) |
| ![Q4_K_S][badge-Q4_K_S] | 6.94 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q4_K_S.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 8.45 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q5_K_M.gguf) |
| ![Q5_K_S][badge-Q5_K_S] | 8.23 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q5_K_S.gguf) |
| ![Q6_K][badge-Q6_K] | 9.66 GB | [![][gh-mradermacher]](https://huggingface.co/mradermacher/DreamFast-gemma-3-12b-it-heretic-v2-i1-GGUF/resolve/main/DreamFast-gemma-3-12b-it-heretic-v2.i1-Q6_K.gguf) |

</details>

<a id="enc-gemma4"></a>

### ▣ Gemma-4-12b (LTX-2.5 Text Encoders)

LTX-2.5 replaces the Gemma-3-12B text encoder with a **Gemma-4-12B** encoder. Community "heretic" / uncensored forks bypass alignment layers for maximum prompt fidelity in downstream video generation.

| Model | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `gemma4-12b-with-proj-ltx-2.5` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 15.37 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors) |
| `gemma4-12b-heretic-ltx-2.5` | ![bf16][badge-bf16] | 26.26 GB | [![][gh-ibyteohdear]](https://huggingface.co/ibyteohdear/gemma4-12b-heretic-ltx-2.5-bf16/resolve/main/gemma4-12b-heretic-ltx-2.5-bf16.safetensors) |
| `Gemma-4-12B-it-uncensored-heretic` | ![bf16][badge-bf16] | 26.26 GB | [![][gh-DeepNeuralNerd]](https://huggingface.co/DeepNeuralNerd/Gemma-4-12B-it-uncensored-heretic-DeepNeuralNerd-LTX_2.5_ComfyUI/resolve/main/Gemma-4-12B-it-uncensored-heretic%20-%20DeepNeuralNerd%20-LTX%202.5-ComfyUI-bf16.safetensors) |
| `Gemma-4-12B-it-uncensored-heretic` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 13.17 GB | [![][gh-DeepNeuralNerd]](https://huggingface.co/DeepNeuralNerd/Gemma-4-12B-it-uncensored-heretic-DeepNeuralNerd-LTX_2.5_ComfyUI/resolve/main/Gemma-4-12B-it-uncensored-heretic%20-%20DeepNeuralNerd%20-LTX%202.5-ComfyUI-int8convrot.safetensors) |
| `gemma4-12b-ltx-2.5-heretic` | ![int8convrot](https://img.shields.io/badge/int8_ConvRot-17a2b8?style=flat-square) | 15.37 GB | [![][gh-diverofdark]](https://huggingface.co/diverofdark/LTX-2.5-Gemma4-12B-heretic-int8-convrot/resolve/main/gemma4-12b-ltx-2.5-heretic-int8-convrot.safetensors) |
| `gemma4-12b-ltx2.5-int4int8-mix` | ![int4int8mix](https://img.shields.io/badge/int4_int8_mix-17a2b8?style=flat-square) | 7.52 GB | [![][gh-Abiray]](https://huggingface.co/Abiray/LTX-2.5-Gemma4-12B-int4-int8mix-TextEncoder/resolve/main/gemma4-12b-ltx2.5-int4int8-mix.safetensors) |
| `gemma4-12b-with-proj-ltx-2.5` | ![int8](https://img.shields.io/badge/int8-17a2b8?style=flat-square) | 15.50 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-int8.safetensors) |
| `gemma4-12b-with-proj-ltx-2.5` | ![int8_lean_convrot](https://img.shields.io/badge/int8_ConvRot_lean-17a2b8?style=flat-square) | 15.37 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-int8_lean_convrot.safetensors) |
| `gemma4-12b-with-proj-ltx-2.5` | ![nvfp4][badge-nvfp4] | 11.20 GB | [![][gh-DmitryDB]](https://huggingface.co/DmitryDB/LTX-2.5-ComfyUI-Quants/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-nvfp4.safetensors) |
| `gemma4_12b_ltx25_uncensored` | ![int8tensormixed][badge-int8tensormixed] | 13.16 GB | [![][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/text_encoders/gemma4_12b_ltx25_uncensored-int8.safetensors) |

◦ **Official Gemma-4-12B encoder** — `gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` from Lightricks (int8 ConvRot with the LTX-2.5 projection baked in); also mirrored byte-identically in [OrientLuna/MiniMini-LTX2.5-22B](https://huggingface.co/OrientLuna/MiniMini-LTX2.5-22B) for one-stop download.

◦ **Gemma-4-12b GGUF** — elix3r low-VRAM quants

<details>
  <summary>ChrisColeTech/gemma4_12b_ltx25_uncensored (GGUF)</summary>

[`ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8`](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8) — GGUF quants of the **uncensored** Gemma-4-12b encoder that ships with the [ChrisColeTech Uncensored Turbo v1.1 (LTX-2.5)](#finetune-chriscoletech-25) merge. The LTX text projection is already baked into the weights (the safetensors header carries `text_embedding_projection`, `audio_projector` and `multi_modal_projector` tensors), so **no separate projection file is needed** for this encoder.

| Quant | Size | Download |
| :---: | :---: | :---: |
| ![Q4_K_M][badge-Q4_K_M] | 7.51 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/text_encoders/gguf/gemma4_12b_ltx25_uncensored-Q4_K_M.gguf) |
| ![Q6_K][badge-Q6_K] | 10.81 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/text_encoders/gguf/gemma4_12b_ltx25_uncensored-Q6_K.gguf) |
| ![Q8_0][badge-Q8_0] | 13.97 GB | [![ChrisColeTech][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/text_encoders/gguf/gemma4_12b_ltx25_uncensored-Q8_0.gguf) |

◦ The matching `mmproj-gemma4_12b_ltx25_uncensored-f16.gguf` (0.12 GB) is the Gemma-4 **vision** projector and is **not** required for LTX video generation.

</details>

<details>
  <summary>elix3r/gemma4-12b-with-proj-ltx-2.5-GGUF</summary>

[`elix3r/gemma4-12b-with-proj-ltx-2.5-GGUF`](https://huggingface.co/elix3r/gemma4-12b-with-proj-ltx-2.5-GGUF) — GGUF quants of the LTX-2.5 gemma4-12b text encoder (Q2_K / Q4_K_M / Q5_K_M) for ComfyUI-GGUF loading.

| Quant | Size | Download |
| :---: | :---: | :---: |
| ![Q2_K][badge-Q2_K] | 5.96 GB | [![elix3r][gh-elix3r]](https://huggingface.co/elix3r/gemma4-12b-with-proj-ltx-2.5-GGUF/resolve/main/gemma4-12b-with-proj-ltx-2.5-Q2_K.gguf) |
| ![Q4_K_M][badge-Q4_K_M] | 8.41 GB | [![elix3r][gh-elix3r]](https://huggingface.co/elix3r/gemma4-12b-with-proj-ltx-2.5-GGUF/resolve/main/gemma4-12b-with-proj-ltx-2.5-Q4_K_M.gguf) |
| ![Q5_K_M][badge-Q5_K_M] | 9.51 GB | [![elix3r][gh-elix3r]](https://huggingface.co/elix3r/gemma4-12b-with-proj-ltx-2.5-GGUF/resolve/main/gemma4-12b-with-proj-ltx-2.5-Q5_K_M.gguf) |

</details>

<details>
  <summary>Harsha001/gemma4-12b-heretic-with-proj-ltx-2.5 (ROCm-FPX GGUF)</summary>

[**Harsha001/LTX-2.5-22B-dev-uncensored-ROCmFPX**](https://huggingface.co/Harsha001/LTX-2.5-22B-dev-uncensored-ROCmFPX) - the **uncensored** (heretic / abliterated) Gemma-4-12b encoder with the LTX-2.5 projection baked in, re-quantized to `Q8_0` in **ROCm-FPX** for AMD GPUs. Gated repo (sign in to Hugging Face to download).

| Quant | Size | Download |
| :---: | :---: | :---: |
| ![rocmfpx][badge-rocmfpx] | 14.67 GB | [![][gh-Harsha001]](https://huggingface.co/Harsha001/LTX-2.5-22B-dev-uncensored-ROCmFPX/resolve/main/gemma4-12b-heretic-with-proj-ltx-2.5-Q8_0_ROCMFPX.gguf) |

◦ **GPU-only** - the ROCm-FPX format targets **AMD** devices (and stable-diffusion.cpp); it will not load on the usual CUDA path. The transformer itself is the separate `LTX-2.5-22B-dev-Q4_0_ROCMFP4.gguf` (14.74 GB), catalogued in block 30.
</details>


<p id="split" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ Separated Components

Separated LTX2 checkpoint by [Kijai](https://huggingface.co/Kijai/LTXV2_comfy) and [Kijai](https://huggingface.co/Kijai/LTX2.3_comfy) for LTX-2.3. For alternative way to load the models in Comfy.

### ▣ Diffusion Models (Transformer Only)

| Ver | Name | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| **2.3** | `ltx-2.3-22b dev` | ![bf16][badge-bf16] | 42 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-dev_transformer_only_bf16.safetensors) |
| **2.3** | `ltx-2.3-22b dev`  | ![fp8][badge-fp8] | 23.5 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-dev_transformer_only_fp8_scaled.safetensors) |
| **2.3** | `ltx-2.3-22b dev`  | ![mxfp8_block32][badge-mxfp8_block32] | 24.1 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-dev_transformer_only_mxfp8_block32.safetensors) |
| **2.3** | `ltx-2.3-22b dev`  | ![fp8_input_scaled][badge-fp8_input_scaled] | 25 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2-3-22b-dev_transformer_only_fp8_input_scaled.safetensors) |
| **2.3** | `ltx-2.3-22b distilled` | ![bf16][badge-bf16] | 42 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled_transformer_only_bf16.safetensors) |
| **2.3** | `ltx-2.3-22b distilled` | ![fp8_input_scaled][badge-fp8_input_scaled] | 23.5 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled_transformer_only_fp8_input_scaled.safetensors) |
| **2.3** | `ltx-2.3-22b distilled v2` | ![fp8_input_scaled v2][badge-fp8_input_scaled]| 23.2 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled_transformer_only_fp8_input_scaled_v2.safetensors) |
| **2.3** | `ltx-2.3-22b distilled` | ![fp8][badge-fp8] | 23.5 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled_transformer_only_fp8_scaled.safetensors) |
| **2.3** | `ltx-2.3-22b distilled` (experimental) | ![mxfp8][badge-mxfp8_block32] | 24.1 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/experimental/ltx-2.3-22b-distilled_transformer_only_mxfp8_block32.safetensors) |
| **2.3** | `ltx-2.3-22b distilled 1.1` | ![bf16][badge-bf16] | 42 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled-1.1_transformer_only_bf16.safetensors) |
| **2.3** | `ltx-2.3-22b distilled 1.1` | ![fp8][badge-fp8] | 25.2 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled-1.1_transformer_only_fp8_scaled.safetensors) |
| **2.3** | `ltx-2.3-22b distilled 1.1` (experimental) | ![mxfp8][badge-mxfp8_block32] | 24.1 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled-1.1_transformer_only_mxfp8_block32.safetensors) |
| **2.3** | `ltx-2.3-22b dev` | ![int8tensormixed][badge-int8tensormixed] | 21.51 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-dev_transformer_only_int8_convrot.safetensors) |
| **2.3** | `ltx-2.3-22b distilled 1.1` | ![int8tensormixed][badge-int8tensormixed] | 21.51 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled-1.1_transformer_only_int8_convrot.safetensors) |
| **2.3** | `ltx-2.3-22b distilled v3` | ![fp8_input_scaled][badge-fp8_input_scaled] | 25.02 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/diffusion_models/ltx-2.3-22b-distilled_transformer_only_fp8_input_scaled_v3.safetensors) |
| | | | | |
| **2** | `ltx-2-19b dev` | ![bf16][badge-bf16] | 37.8 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/diffusion_models/ltx-2-19b-dev_transformer_only_bf16.safetensors) |
| **2** | `ltx-2-19b dev` | ![fp8][badge-fp8] | 21.6 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/diffusion_models/ltx-2-19b-dev-fp8_transformer_only.safetensors) |
| **2** | `ltx-2-19b dev` | ![fp4][badge-fp4] | 14.5 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/diffusion_models/ltx-2-19b-dev_fp4_transformer_only.safetensors) |
| **2** | `ltx-2-19b distilled` | ![bf16][badge-bf16] | 37.8 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/diffusion_models/ltx-2-19b-distilled_transformer_only_bf16.safetensors?download=true) |
| **2** | `ltx-2-19b distilled` | ![fp8][badge-fp8] | 21.6 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/diffusion_models/ltx-2-19b-distilled-fp8_transformer_only.safetensors) |

> [!NOTE]  
> input_scaled additionally have activation scaling, and are set to run with fp8 matmuls on supported hardware (roughly 40xx and later Nvidia GPUs).

<a id="components-vae"></a>

### ▣ VAE (Video & Audio)

| Ver | Component | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :--- |
| **2.5** | `Video VAE` | ![BF16][badge-bf16] | 1.47 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-video-vae-bf16.safetensors) ┊ [![][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/vae/ltx25_uncensored_video_vae.safetensors) |
| **2.5** | `Video VAE (conv)` | ![BF16][badge-bf16] | 1.45 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-video-vae-conv-bf16.safetensors) |
| **2.5** | `Audio VAE` | ![BF16][badge-bf16] | 0.36 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-audio-vae-bf16.safetensors) ┊ [![][gh-ChrisColeTech]](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/split/vae/ltx25_uncensored_audio_vae.safetensors) |

> ⚠️ The LTX-2.5 VAEs used to be mirrored only under `ChrisColeTech/LTX-2.5-turbo-GGUF`; that repo was renamed to `LTX-2.5-uncensored-v1.1-FP8` and the old `ltx-2.5-*-vae-bf16.safetensors` filenames no longer exist there. The rows above now point at the **official `Lightricks/LTX-2.5`** copies, with the ChrisColeTech files kept as byte-identical mirrors (video VAE 1,472,223,346 B, audio VAE 364,866,540 B). The conv video VAE has **no** ChrisColeTech mirror.
| | | | | |
| **2.3** | `Video VAE` | ![BF16][badge-bf16] | 1.45 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/vae/LTX23_video_vae_bf16.safetensors) ┊ [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/vae/ltx-2.3-22b-dev_video_vae.safetensors)|
| **2.3** | `Cinematic Video VAE` | ![BF16][badge-bf16] | 1.45 GB | [![][gh-rzgar]](https://huggingface.co/rzgar/LTX-2.3-Cinematic-VAE/resolve/main/LTX23_video_vae_bf16_cinematic.safetensors) |
| **2.3** | `Pruna Video VAE` | ![BF16][badge-bf16] | 1.33 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/vae/pruna_ltx2.3_vae_comfy_bf16.safetensors) |
| **2.3** | `TAE (tiny autoencoder)` | ![BF16][badge-bf16] | 23.53 MB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/vae/taeltx2_3.safetensors) |
| **2.3** | `Audio VAE` | ![BF16][badge-bf16] | 365 MB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/vae/LTX23_audio_vae_bf16.safetensors) ┊ [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/vae/ltx-2.3-22b-dev_audio_vae.safetensors)|
| | | | | |
| **2** | `Video VAE` | ![BF16][badge-bf16] | 2.45 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/VAE/LTX2_video_vae_bf16.safetensors) |
| **2** | `Audio VAE` | ![BF16][badge-bf16] | 218 MB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/VAE/LTX2_audio_vae_bf16.safetensors?download=true) |


<a id="components-embed"></a>

### ▣ Embedding Connectors & Text Projection

| Ver | Name | Precision | Size | Download |
| :--- | :--- | :---: | :---: | :--- |
| **2.3** | `Embeddings Connectors dev` | ![bf16][badge-bf16] | 2.31 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/text_encoders/ltx-2.3_text_projection_bf16.safetensors) ┊ [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/text_encoders/ltx-2.3-22b-dev_embeddings_connectors.safetensors) |
| **2.3** | `Embeddings Connectors distilled` | ![bf16][badge-bf16] | 2.31 GB | [![][gh-Unsloth]](https://huggingface.co/unsloth/LTX-2.3-GGUF/resolve/main/text_encoders/ltx-2.3-22b-distilled_embeddings_connectors.safetensors) |
| | | | | |
| **2** | `Connector dev` | ![bf16][badge-bf16] | 2.86 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/text_encoders/ltx-2-19b-embeddings_connector_dev_bf16.safetensors) |
| **2** | `Connector distilled` | ![bf16][badge-bf16] | 2.86 GB | [![][gh-Kijai]](https://huggingface.co/Kijai/LTXV2_comfy/resolve/main/text_encoders/ltx-2-19b-embeddings_connector_distill_bf16.safetensors) |

<a id="components-diffusers"></a>

### ▣ LTX-2.5 Diffusers Layout (Lightricks)

The official [`Lightricks/LTX-2.5-Diffusers`](https://huggingface.co/Lightricks/LTX-2.5-Diffusers) repo re-serializes the whole LTX-2.5 stack in **Diffusers** folder layout (`<component>/diffusion_pytorch_model*.safetensors`), so it loads with `from_pretrained()` instead of the manual single-file layout used above. Every component is its own folder - download only what the pipeline needs.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer/` (4-shard dev) | ![bf16][badge-bf16] | 37.98 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/tree/main/transformer) |
| `transformer/` (8-shard dev) | ![bf16][badge-bf16] | 37.99 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/tree/main/transformer) |
| `transformer_full/` (4-shard dev) | ![bf16][badge-bf16] | 37.98 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/tree/main/transformer_full) |
| `text_encoder/` (5 shards) | ![bf16][badge-bf16] | 23.92 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/tree/main/text_encoder) |
| `connectors/` | ![bf16][badge-bf16] | 12.69 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/tree/main/connectors) |
| `prompt_enhancer/` (3 shards) | ![bf16][badge-bf16] | 10.21 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/tree/main/prompt_enhancer) |
| `vae/` | ![bf16][badge-bf16] | 1.45 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/vae/diffusion_pytorch_model.safetensors) |
| `audio_vae/` | ![bf16][badge-bf16] | 106.51 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/audio_vae/diffusion_pytorch_model.safetensors) |
| `vocoder/` | ![bf16][badge-bf16] | 258.31 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/vocoder/diffusion_pytorch_model.safetensors) |
| `diffusion_decoder/` | ![bf16][badge-bf16] | 834.31 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/diffusion_decoder/diffusion_pytorch_model.safetensors) |
| `latent_upsampler/` | ![bf16][badge-bf16] | 995.74 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/latent_upsampler/diffusion_pytorch_model.safetensors) |
| `temporal_latent_upsampler/` | ![bf16][badge-bf16] | 261.94 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/temporal_latent_upsampler/diffusion_pytorch_model.safetensors) |
| `duration_head/` | ![bf16][badge-bf16] | 3.81 MB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/duration_head/diffusion_pytorch_model.safetensors) |
| `ltx-2.5-22b-distilled-lora-450-bf16.safetensors` | ![bf16][badge-bf16] | 9.70 GB | [![][gh-Lightricks]](https://huggingface.co/Lightricks/LTX-2.5-Diffusers/resolve/main/ltx-2.5-22b-distilled-lora-450-bf16.safetensors) |

◦ The `transformer/` folder ships **both** shard layouts (4-shard and 8-shard) of the same weights - pick one. `transformer_full/` is the *full* variant. `connectors/` likewise ships a single file and a 2-shard split of the same weights. Everything here is **bf16**, no quantization in this repo.

◦ The root `ltx-2.5-22b-distilled-lora-450-bf16.safetensors` (9.70 GB) is the **Diffusers-layout** copy of the rank-450 distilled LoRA. It is a different byte layout from the single-file release in `Lightricks/LTX-2.5` (8.90 GB) - the two are **not** byte-identical - so pick the one your loader expects. See [Distilled LoRA](#ckpt-distilled-lora).

◦ Budget for ~174.43 GB to mirror the whole repo, or a little over 38 GB for a single transformer.

<a id="components-diffusers-quants"></a>

### ▣ LTX-2.5 Diffusers Layout (Rin247 MECHA Forge quants)

Community quantizations of the Diffusers-layout LTX-2.5 stack by **Rin247**, forged with **MECHA Forge** (Model Engineering & Contextual Hearth Assembly). Four weight-only precisions - `FP8` / `INT8` / `FP4` / `INT4` - across the denoiser, the text encoder and every supporting component.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer/` | ![fp4][badge-fp4] | 11.33 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer/ltx_2.5_diffusers_fp4.safetensors) |
| `transformer/` | ![fp8][badge-fp8] | 19.46 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer/ltx_2.5_diffusers_fp8.safetensors) |
| `transformer/` | ![int4][badge-int4] | 12.49 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer/ltx_2.5_diffusers_int4.safetensors) |
| `transformer/` | ![int8][badge-int8] | 19.46 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer/ltx_2.5_diffusers_int8.safetensors) |
| `transformer_full/` | ![fp4][badge-fp4] | 11.32 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer_full/ltx_2.5_transformer_full_fp4.safetensors) |
| `transformer_full/` | ![fp8][badge-fp8] | 19.43 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer_full/ltx_2.5_transformer_full_fp8.safetensors) |
| `transformer_full/` | ![int4][badge-int4] | 12.48 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer_full/ltx_2.5_transformer_full_int4.safetensors) |
| `transformer_full/` | ![int8][badge-int8] | 19.43 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/transformer_full/ltx_2.5_transformer_full_int8.safetensors) |
| `text_encoder/` | ![fp4][badge-fp4] | 6.74 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/text_encoder/gemma4unified_12b_fp4.safetensors) |
| `text_encoder/` | ![fp8][badge-fp8] | 11.98 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/text_encoder/gemma4unified_12b_fp8.safetensors) |
| `text_encoder/` | ![int4][badge-int4] | 7.49 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/text_encoder/gemma4unified_12b_int4.safetensors) |
| `text_encoder/` | ![int8][badge-int8] | 11.98 GB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/text_encoder/gemma4unified_12b_int8.safetensors) |
| `vae/` | ![fp8][badge-fp8] | 726.18 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/vae/ltx_2.5_diffusers_vae_fp8.safetensors) |
| `vae/` | ![int8][badge-int8] | 726.18 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/vae/ltx_2.5_diffusers_vae_int8.safetensors) |
| `latent_upsampler/` | ![fp4][badge-fp4] | 995.74 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/latent_upsampler/ltx_2.5_diffusers_fp4.safetensors) |
| `latent_upsampler/` | ![fp8][badge-fp8] | 724.43 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/latent_upsampler/ltx_2.5_diffusers_fp8.safetensors) |
| `latent_upsampler/` | ![int4][badge-int4] | 995.74 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/latent_upsampler/ltx_2.5_diffusers_int4.safetensors) |
| `latent_upsampler/` | ![int8][badge-int8] | 724.43 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/latent_upsampler/ltx_2.5_diffusers_int8.safetensors) |
| `temporal_latent_upsampler/` | ![fp4][badge-fp4] | 261.94 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/temporal_latent_upsampler/ltx_2.5_diffusers_fp4.safetensors) |
| `temporal_latent_upsampler/` | ![fp8][badge-fp8] | 187.63 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/temporal_latent_upsampler/ltx_2.5_diffusers_fp8.safetensors) |
| `temporal_latent_upsampler/` | ![int4][badge-int4] | 261.94 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/temporal_latent_upsampler/ltx_2.5_diffusers_int4.safetensors) |
| `temporal_latent_upsampler/` | ![int8][badge-int8] | 187.63 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/temporal_latent_upsampler/ltx_2.5_diffusers_int8.safetensors) |
| `diffusion_decoder/` | ![fp4][badge-fp4] | 236.32 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/diffusion_decoder/ltx_2.5_diffusers_fp4.safetensors) |
| `diffusion_decoder/` | ![fp8][badge-fp8] | 419.38 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/diffusion_decoder/ltx_2.5_diffusers_fp8.safetensors) |
| `diffusion_decoder/` | ![int4][badge-int4] | 262.32 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/diffusion_decoder/ltx_2.5_diffusers_int4.safetensors) |
| `diffusion_decoder/` | ![int8][badge-int8] | 419.38 MB | [![][gh-Rin247]](https://huggingface.co/Rin247/LTX-2.5-Diffusers/resolve/main/diffusion_decoder/ltx_2.5_diffusers_int8.safetensors) |

◦ **The VAE is shared between formats**: `FP4` reuses the `FP8` VAE file and `INT4` reuses the `INT8` one, so only two VAE files exist for the four precisions. The card also lists `connectors/`, `audio_vae/`, `duration_head/`, `prompt_enhancer/` and `vocoder/` as part of the package - those components are absent from the repo tree.

◦ `ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0.safetensors` (327.32 MB) is the unquantized bf16 Pixel-Spatial-Upscaler IC-LoRA, byte-identical to the file already listed under [Enhance / Upscale](#lora-special) - no need to download it twice.

◦ Recommended settings from the source card: **30 steps**, **CFG 3.0**, resolutions under 720x1280 and up to 257 frames, with elaborate English prompts.

<a id="components-diffusers-videogym"></a>

### ▣ LTX-2.3 Diffusers Layout (VideoGym SFT)

[`OpenMOSS-Team/VideoGym-LTX-2.3`](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3) is the official **Epoch 10** checkpoint of *Can Video Generation Models Really Learn to Reason?* — a **full-parameter** SFT of all 48 joint audio-video DiT blocks of LTX-2.3 (bf16, ~38 GB) on 245,884 procedural visual-reasoning videos, with Gemma 3, connectors, VAEs and vocoder frozen. Shipped as a complete Diffusers `LTX2Pipeline` tree; the transformer is the only changed component, so you can download just `transformer/` and pair it with `diffusers/LTX-2.3-Diffusers` if you already have the frozen stack.

| Component | Precision | Size | Download |
| :--- | :---: | :---: | :---: |
| `transformer/` (8 shards, Epoch 10 full DiT) | ![bf16][badge-bf16] | 37.98 GB | [![][gh-OpenMOSS-Team]](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3/tree/main/transformer) |
| `text_encoder/` (11 shards, frozen Gemma 3) | ![bf16][badge-bf16] | 48.75 GB | [![][gh-OpenMOSS-Team]](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3/tree/main/text_encoder) |
| `connectors/` (single file or 2 shards — same weights) | ![bf16][badge-bf16] | 6.34 GB | [![][gh-OpenMOSS-Team]](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3/tree/main/connectors) |
| `vae/` (frozen video VAE) | ![bf16][badge-bf16] | 1.45 GB | [![][gh-OpenMOSS-Team]](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3/resolve/main/vae/diffusion_pytorch_model.safetensors) |
| `audio_vae/` (frozen) | ![bf16][badge-bf16] | 106.51 MB | [![][gh-OpenMOSS-Team]](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3/resolve/main/audio_vae/diffusion_pytorch_model.safetensors) |
| `vocoder/` (frozen) | ![bf16][badge-bf16] | 258.31 MB | [![][gh-OpenMOSS-Team]](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3/resolve/main/vocoder/diffusion_pytorch_model.safetensors) |

◦ The full tree is **101.31 GB**, the transformer-only download ~38 GB. Research artifact: the authors report 56.34% in-domain pass@1 but near-zero composition / cross-task transfer — a visual renderer, not a visual reasoner. Inference: 768x512 canvas, 8n+1 frames at 24 fps, 30 Euler steps, CFG 3.0, STG 1.0 at block 28, guidance rescale 0.7, prompt enhancement off. Code: [VideoGym GitHub](https://github.com/VideoGym/VideoGym).

<p id="lora" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ LoRA

<a id="lora-styles"></a>

### ▣ Styles

Look-and-feel LoRAs — style, medium, period and concept adapters that give the model a distinctive aesthetic. (`Ver` = target LTX version: 2 / 2.3 / 2.5.)

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| 3D Animation Style (EllaPriest45) | 2.5 | 0.67 GB | 3D-rendered animation look (t2v 0.8 str / i2v 0.4 str per filename) — now the only weight in `LTX2.5_styles` | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.5_styles/resolve/main/3D%20Animation%20Style%20-%20LTX2.5%20-%203dsrx%2Ctxttovideo%200.8str%2Cimagetovideo%200.4str.safetensors) |
| 90s Animation Style | 2.3 | 0.35 GB | 90s Saturday-morning cartoon look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_90s_Animation_Style_LoRa) |
| Abercrom-ME IC-LoRA | 2.3 | 0.40 GB | Vintage A&F Quarterly americana style transfer — monochrome / sun-drenched beach / locker-room makeover (image-conditioned, 2000 steps; bundled workflow) | [![CoachBate](https://img.shields.io/badge/CoachBate-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/CoachBate/ltx-2.3-22b-ic-lora-abercrom-me) |
| Animatediff V1 | 2 | 0.86 GB | AnimateDiff-style motion (step 2000) | [![Nebsh](https://img.shields.io/badge/Nebsh-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nebsh/LTX2_Animatediff_style) |
| Anime2Half-Real | 2.3 | 0.65 GB | Anime → half-realistic conversion (rank 64, 4500 steps) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/LTX-LoRAs/resolve/main/ltx23_anime2real_rank64_v1_4500.safetensors) |
| Arnold Style | 2.3 | 2.70 GB | Schwarzenegger action-hero look — "Get to the choppa!" | [![bionicman69](https://img.shields.io/badge/bionicman69-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/bionicman69/Arnold_LTX23) |
| Atomic Explosion | 2 | 0.43 GB | Nuclear-blast VFX (step 2000) | [![Nebsh](https://img.shields.io/badge/Nebsh-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nebsh/LTX2_AtomicExplosion) |
| Big Anime Breasts | 2 | 1.11 GB | Anime anatomy exaggeration | [![kabachuha](https://img.shields.io/badge/kabachuha-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/kabachuha/ltx2-big-anime-breasts) |
| Black Venom | 2 | 0.65 GB | Dark comic-book antihero look | [![siraxe](https://img.shields.io/badge/siraxe-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/siraxe/black_venom_ltx2) |
| Body Positivity | 2.3 | 0.33 GB | Body-inclusive realism (rank 32, step 2750) | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/ltx-2.3-bodypositivity-lora) |
| BTS Movie Set | 2.5 | 0.34 GB | Behind-the-scenes movie-set atmosphere — rigs, cranes, crews, green screens (T2V + I2V) | [![SOLRICKS](https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SOLRICKS/LTX-2.5-BTS-Movie-Set) |
| Cakeify | 2 | 0.83 GB | Turns subjects into cake (v2) | [![kabachuha](https://img.shields.io/badge/kabachuha-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/kabachuha/ltx2-cakeify) |
| Clay Mation Style | 2.3 | 0.35 GB | Clay-animation look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Clay_Mation_Style_LoRa) |
| Clay Stop Motion | 2 | 3.42 GB | Clay stop-motion look (trigger `NGTVSPC`, step 7500) | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/clay-stop-motion-lora-ngtvspc) |
| ClayMationStyle | 2.3 | — | Clay animation style (gated repo) | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX2.3_ClayMationStyle) |
| Cozy Felt Style | 2.3 | 0.35 GB | Cozy felt-puppet look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX2.3_Cozy_Felt_Style_LoRa) |
| CRT Animation Terminal | 2.3 | 0.43 GB | CRT-monitor look — scanlines, phosphor glow, chromatic aberration, dithering (trigger `crtanim,`; 4000 / 10000-step checkpoints) | [![lovis93](https://img.shields.io/badge/lovis93-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/lovis93/crt-animation-terminal-ltx-2.3-lora) |
| Crisp Enhance Style | 2.3 | 0.71 GB | Crisp detail-enhance look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Crisp_Enhance_Style_LoRa) |
| Eat | 2 | 1.11 GB | Eating animation (v2) | [![kabachuha](https://img.shields.io/badge/kabachuha-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/kabachuha/ltx2-eat) |
| Fable 5 — Vintage Style | 2.3 | 0.43 GB | Vintage minimal-illustration / stop-motion / typography (Fable 5 intro; 12 fp8 + comfy checkpoints, 5.14 GB total) | [![a3xrfgb](https://img.shields.io/badge/a3xrfgb-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/a3xrfgb/Fable5_Ltx2.3_vintage_style) |
| Fantasy Anime Style | 2.3 | 0.35 GB | Fantasy anime look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Fantasy_Anime_Style_LoRa) |
| Fantasy Painterly Style | 2.3 | 0.35 GB | Fantasy painterly look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Fantasy_Painterly_Style_LoRa) |
| Fantasy Puppet Style | 2.3 | 0.35 GB | Fantasy puppet look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Fantasy_Puppet_Style_LoRa) |
| Fantasy Realism Style | 2.3 | 0.35 GB | Fantasy realism look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Fantasy_Realism_Style_LoRa) |
| Foot Model | 2.3 | 0.20 GB | Foot / lower-limb detail | [![nnndite](https://img.shields.io/badge/nnndite-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/nnndite/ltx2.3foot) |
| Gantz O | 2 | 0.65 GB | Movie-style look (10 000 steps) | [![lopho](https://img.shields.io/badge/lopho-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/lopho/ltx2-movie-loras) |
| Googly Eyes | 2.3 | 0.33 GB | Cartoon googly-eyes look (rank 32, step 3000) | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/ltx-2.3-googlyeyes-lora) |
| Hydraulic press | 2 | 0.64 GB | Crushes objects flat (step 864) | [![kabachuha](https://img.shields.io/badge/kabachuha-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/kabachuha/ltx2-hydraulic-press) |
| Kawajiri Retro Anime | 2 | 0.31 GB | Yoshiaki Kawajiri retro-anime style | [![tarn59](https://img.shields.io/badge/tarn59-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/tarn59/Yoshiaki_Kawajiri_Retro_Anime_LTX2) |
| Latin Dance | 2.3 | 0.21 GB | Latin-dance motion / style (rank ~128) | [![elismasilva](https://img.shields.io/badge/elismasilva-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/elismasilva/LTX-2.3-LoRa-Latin-Dance/resolve/main/LTX-2.3-Latin%20dance.safetensors) |
| Levmar lora | 2.3 | 0.43 GB | I2V realism fine-tuned from `ltx-2.3-22b-dev` with the LTX LoRA Trainer (6000 steps, LR 1e-4; 2000 / 6000-step checkpoints; license: other) | [![Levmar](https://img.shields.io/badge/Levmar-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Levmar/ltx2-lora) |
| LTX-2.3 Styles (EllaPriest45 collection) | 2.3 | 25 GB | Style collection — anime, claymation, cyberpunk, post-apocalyptic, Dispatch, GalaxyAce, furry (42 weights) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_Styles) |
| LTXreal | 2.3 | 0.33 GB | Realism stylization (trigger `realism`) | [![eraRelentless](https://img.shields.io/badge/eraRelentless-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/eraRelentless/ltx23REALISM) |
| Luxe Sensual Style | 2.3 | 0.35 GB | Luxe sensual look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Luxe_Sensual_Style_LoRa) |
| Marbling / Ebru | 2.3 | 0.34 GB | Ink-flow marbling / ebru fluid art (trigger `srx_ebrumotion`, 0.85 str) | [![SOLRICKS](https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SOLRICKS/ltx-2.3-the-art-of-marbling) |
| MtF Transformation | 2.3 | 1.35 GB | Male-to-female transformation style (v2.1) | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/Commission_LTX-2.3-MtF_Transformation_v2.1) |
| Outfit Switch | 2 | 0.43 GB | Outfit change (V2, step 2000) | [![Nebsh](https://img.shields.io/badge/Nebsh-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nebsh/LTX2_Outfitswitch) |
| Paper Cut Out Style | 2.3 | 0.35 GB | Paper cut-out look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Paper_Cut_Out_Style_LoRa) |
| Pixar Toon Style (Scrappy-Doo) | 2.3 | 0.35 GB | Pixar-style CGI toon look (trigger `P1x4r`; repo renamed from Andro0s) | [![Scrappy-Doo](https://img.shields.io/badge/Scrappy--Doo-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Scrappy-Doo/LTX_2.3_Pixar_Toon_Style_LoRa) |
| Pixar Toon Style (vrgamedevgirl84) | 2.3 | 0.35 GB | Pixar-style CGI toon look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Pixar_Toon_Style_LoRa) |
| PixelArt UME | 2 | — | Pixel-art style (gated repo) | [![OmerHagawa](https://img.shields.io/badge/OmerHagawa-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/OmerHagawa/ltx2-ume-pixelart-lora) |
| POP! Inflatable Animation | 2.3 | 0.65 GB | Comical inflate-and-pop into confetti and fabric scraps (I2V focused) | [![kabachuha](https://img.shields.io/badge/kabachuha-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/kabachuha/ltx23-pop) |
| Post Apocalyptic Style | 2.3 | 0.35 GB | Post-apocalyptic look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Post_Apocalyptic_Style_LoRa) |
| Product Ad Style | 2.3 | 0.34 GB | Cinematic product-commercial look — luxury / cosmetics / tech / fashion ads (trigger `srx_commercial`, 0.85 str) | [![SOLRICKS](https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SOLRICKS/ltx-2.3-product-ad-style) |
| PUSH TO GLASS | 2 | 0.86 GB | Push-through-glass transition VFX (steps 1500 / 2000) | [![Nebsh](https://img.shields.io/badge/Nebsh-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nebsh/LTX2_Pushtoglass) |
| Real2Anime | 2.3 | 0.65 GB | Real → anime conversion (rank 64, 5000 steps) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/LTX-LoRAs/resolve/main/ltx23_real2anime_rank64_v1_5000.safetensors) |
| ReStyle IC-LoRA | 2.3 | 0.81 GB | Image-guided style transfer — re-renders video in a target style while preserving content and motion (step 8000) | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_ReStyle_IC-LoRA) |
| Sci-Fi Cinema | 2.3 | 0.34 GB | Cinematic science-fiction look (trigger `srx_scifilm`) | [![SOLRICKS](https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SOLRICKS/ltx-2.3-sci-fi-cinema) |
| Soft Enhance Style | 2.3 | 0.35 GB | Soft detail-enhance look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Soft_Enhance_Style_LoRa) |
| SPROUT | 2 | 3.42 GB | Plants / foliage growing from objects (trigger `SPROUT`, step 2000) | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2-19b-LoRA-SPROUT) |
| Star Trek TNG Style | 2.3 | 2.70 GB | Star Trek: The Next Generation look | [![bionicman69](https://img.shields.io/badge/bionicman69-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/bionicman69/StarTrek_TNG_Style_LTX23) |
| Surfaces Realism | 2.3 | 0.35 GB | Materials realism — kills the "plastic" look: wet asphalt, concrete pores, scuffs, wood grain (unconditional, no trigger; rank 32) | [![joeygambino](https://img.shields.io/badge/joeygambino-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/joeygambino/ltx23-surfaces-realism-lora/resolve/main/ltx23_surfaces_v1.safetensors) |
| Squish – One Hand Only | 2 | 1.11 GB | One-handed squish animation | [![kabachuha](https://img.shields.io/badge/kabachuha-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/kabachuha/ltx2-squish-one-hand) |
| Turkish Cinema (Yeşilçam) | 2.3 | 0.33 GB | Nostalgic Yeşilçam Turkish-cinema look — warm tones, classic film atmosphere (0.7 str) | [![SOLRICKS](https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SOLRICKS/LTX-2.3-Yesilcam-Turkish-Cinema) |
| UE5 Style | 2.3 | — | Unreal Engine 5 cinematic look (trigger `ue5_style`; gated repo) | [![SOLRICKS](https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SOLRICKS/ltx-2-3-ue5-style-lora) |
| WHATUSEE | 2 | 0.86 GB | "What do you see" transition — zooms into the eye, then pulls deep (trigger `WHATUSEE`) | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/WHATUSEE_LTX-2-19B_LoRA) |
| Wild West Style | 2.3 | 0.71 GB | Wild West look | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Wild_West_Style_LoRa) |

◦ **Gated repos** (sign in to Hugging Face to download; sizes unverified): OmerHagawa PixelArt, SOLRICKS UE5 Style, vrgamedevgirl84 ClayMationStyle.

◦ EllaPriest45's LTX-2.3 / LTX-2.5 weights are **split across sub-repos** — the collections are indexed in block 20 under [`❖ EllaPriest45 (model mirror)`](#finetune-ellapriest45), and the individual adapters are filed in the tables matching their type (`❖ Character / Face-Swap`, `❖ IC-LoRA · Edit`, `❖ Motion`). The 10Eros / Sulphur-2 **character and action** LoRAs live in [`LTX2.3_Characters`](https://huggingface.co/EllaPriest45/LTX2.3_Characters) / [`LTX2.3_Actions`](https://huggingface.co/EllaPriest45/LTX2.3_Actions), not here.

◦ The Alissonerdx [`LTX-LoRAs`](https://huggingface.co/Alissonerdx/LTX-LoRAs) repo also ships **EditAnything Global** and **Inpaint Masked** builds — filed under `❖ IC-LoRA · Edit` / `❖ IC-LoRA · Outpaint`.

◦ The SyFeee Chinese-drama set (character, canny / depth / pose IC-LoRAs, ID, plain-AV) is filed under `❖ Character / Face-Swap`, `❖ IC-LoRA · Control` and `❖ Audio / Foley` respectively.

<a id="lora-special"></a>

### ▣ Special & Enhancers

Combined table of enhancer, special, control, audio, camera, restoration and pipeline LoRAs, grouped into sub-tables by **Type**. (`Ver` = target LTX version: 2 / 2.3 / 2.5.)

#### ❖ IC-LoRA · Control

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| 3D Render to Photoreal IC-LoRA | 2.3 | 0.33 GB | 3D viewport to photoreal video (trigger `3DREAL`; `3DREAL-strong-v2` 0.33 GB, `3DREAL-light` 0.16 GB) | [![fal](https://img.shields.io/badge/fal-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/fal/LTX-2.3-3DREAL-LoRA) |
| Any-Trajectory-Instruction IC-LoRA | 2.3 | 0.33 GB | ATI spline-trajectory control | [![yuvraj108c](https://img.shields.io/badge/yuvraj108c-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/yuvraj108c/LTX-2.3-22b-IC-LoRA-Any-Trajectory-Instruction) |
| BBox-Control IC-LoRA | 2.5 | 0.33 GB | Bounding-box / regional prompting control (rank 32, step 3000; workflow + node pack in repo) | [![yuvraj108c](https://img.shields.io/badge/yuvraj108c-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/yuvraj108c/LTX-2.5-22b-IC-LoRA-BBox-Control) |
| Canny Control IC-LoRA | 2 | — | Canny edge conditioning | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Canny-Control) |
| Chinese Drama IC-LoRA — Canny | 2.3 | 1.71 GB | Canny edge / line-art conditioning — composition and architectural layout from reference outlines (step 6000; stack with the char LoRA) | [![SyFeee](https://img.shields.io/badge/SyFeee-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SyFeee/ltx2.3-chinese-drama-iclora-canny) |
| Chinese Drama IC-LoRA — Depth | 2.3 | 1.71 GB | Monocular depth conditioning (Depth-Anything-3) — transfers 3D structure, strong on interior scenes | [![SyFeee](https://img.shields.io/badge/SyFeee-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SyFeee/ltx2.3-chinese-drama-iclora-depth) |
| Chinese Drama IC-LoRA — Pose | 2.3 | 1.71 GB | DWPose 133-keypoint skeleton conditioning — transfers pose while preserving the drama style (step 6000) | [![SyFeee](https://img.shields.io/badge/SyFeee-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SyFeee/ltx2.3-chinese-drama-iclora-pose) |
| Depth Control IC-LoRA | 2 | — | Depth-map conditioning | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Depth-Control) |
| Depth Control IC-LoRA (RunningHub mirror) | 2 | 0.65 GB | Depth-map conditioning (624 MiB single-file mirror) | [![RunningHubAI](https://img.shields.io/badge/RunningHubAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/RunningHubAI/rh-ltx-2-19b-ic-lora-depth-control.safetensors-lora/resolve/main/ltx-2-19b-ic-lora-depth-control.safetensors) |
| Greenscreen Avatar IC-LoRA | 2.3 | — | Greenscreen avatar compositing | [![OmerHagawa](https://img.shields.io/badge/OmerHagawa-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/OmerHagawa/ltx2-greenscreen-avatar-ic-lora-vertical-v1) |
| IC luminance map | 2 | — | Luminance / particle-map control | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/ltx-2_IC_LUMIPARTICLES) |
| IC-LoRA-Cameraman v1 | 2.3 | — | Cameraman framing control | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-Cameraman_v1) |
| IC-LoRA-Cameraman v2 | 2.3 | — | Cameraman framing control | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-Cameraman_v2) |
| IC-LoRA-CrossView Prompt v0.9 | 2.3 | — | Cross-view prompt warp | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-CrossView-Prompt) |
| IC-LoRA-CrossView Warp v0.9 | 2.3 | 0.19 GB | Cross-view spatial warp | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-CrossView-Warp) |
| IC-LoRA-CrossView Warp v2 | 2.3 | 0.33 GB | Cross-view spatial warp | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-CrossView-Warp_v2) |
| Ingredients IC-LoRA (Comfy-Org / Lightricks) | 2.3 | 1.31 GB | Ingredient / multi-subject scene | [![Comfy-Org](https://img.shields.io/badge/Comfy--Org-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Comfy-Org/ltx-2.3/resolve/main/split_files/loras/ltx-2.3-22b-ic-lora-ingredients-0.9.safetensors) ┊ [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Ingredients/resolve/main/ltx-2.3-22b-ic-lora-ingredients-0.9.safetensors) |
| Ingredients IC-LoRA (Lightricks) | 2.5 | 1.31 GB | Multi-subject / reference-sheet scene | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Ingredients/resolve/main/ltx-2.5-22b-ic-lora-ingredients-0.9.safetensors) |
| Ingredients-Multishot IC-LoRA | 2.3 | — | Multi-shot ingredient scenes | [![linoyts](https://img.shields.io/badge/linoyts-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/linoyts/ltx2.3-ic-lora-ingredients-multishot) |
| LipDub IC-LoRA | 2.3 | 2.47 GB | Lip-sync dubbing control | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-LipDub/resolve/main/ltx-2.3-22b-ic-lora-dubit-0.9.safetensors) |
| ltx2-compile-keytest IC-LoRA | 2.3 | — | Compilation / keyframe test | [![ltx-community](https://img.shields.io/badge/ltx--community-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/ltx-community/ltx2-compile-keytest) |
| MergeGreen IC-LoRA | 2.3 | — | Green-screen merge control | [![siraxe](https://img.shields.io/badge/siraxe-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/siraxe/MergeGreen_IC-lora_ltx2.3) |
| Motion Track Control IC-LoRA | 2.3 | — | Motion-track conditioning | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Motion-Track-Control) |
| Pose Control IC-LoRA | 2 | — | Pose-skeleton conditioning | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Pose-Control) |
| Realisdance IC-LoRA | 2.3 | 0.33 GB | Dance pose / motion control | [![Kijai](https://img.shields.io/badge/Kijai-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Kijai/LTX2-IC-LoRAs/resolve/main/realisdance_ltx2.3_ic-lora_step_02000.safetensors)  |
| SAM3D Body v42 IC-LoRA | 2.3 | 0.65 GB | 3D body segmentation control | [![Kijai](https://img.shields.io/badge/Kijai-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Kijai/LTX2-IC-LoRAs/resolve/main/ltx23_sam3dbody_v42_restarts-step00004000.comfy.safetensors)  |
| Staging IC-LoRA 512 | 2.3 | — | Scene staging / layout control | [![Nightfury16](https://img.shields.io/badge/Nightfury16-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nightfury16/ltx2.3-staging-ic-lora-512) |
| SYSTMS FLW IC-LoRA | 2.3 | — | Flow / curve conditioning | [![systms](https://img.shields.io/badge/systms-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/systms/SYSTMS-FLW-IC-LORA-LTX-2.3) |
| Union Control IC-LoRA | 2.3 | — | Unified multi-condition control | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control) |
| Union Control IC-LoRA (LTX-2 19b) | 2 | 0.65 GB | Unified multi-condition control for LTX-2 19b (ref 0.5 variant) | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Union-Control/resolve/main/ltx-2-19b-ic-lora-union-control-ref0.5.safetensors) |

◦ **LipDub** is published under two repo ids - `Lightricks/LTX-2.3-22b-IC-LoRA-LipDub` and `Lightricks/LTX-2.3-22b-IC-LoRA-DubIt` are the **same repository** (identical last-modified timestamp, download count and the same single weight). The file on disk is `ltx-2.3-22b-ic-lora-dubit-0.9.safetensors` even though the card names a `lipdub` file - trust the tree, not the card. The `Comfy-Org/ltx-2.3` split carries a byte-identical copy under `split_files/loras/`.

#### ❖ IC-LoRA · Restore

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Black Magic IC-LoRA | 2.3 | 0.33 GB | General restoration cleanup | [![FuzzPuppy](https://img.shields.io/badge/FuzzPuppy-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/FuzzPuppy/LTX-2.3-Black-Magic-LoRA/resolve/main/black-magic-ic-lora-450.safetensors) |
| Clean-Plate IC-LoRA | 2.3 | 0.31 GB | Clean-plate object removal | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Clean-Plate) |
| Clean-Plate IC-LoRA | 2.5 | 0.33 GB | Clean-plate object removal | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Clean-Plate/resolve/main/ltx-2.5-22b-ic-lora-clean-plate-1.0.safetensors) |
| Colorization IC-LoRA | 2.3 | 0.91 GB | B&W to color | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Colorization/resolve/main/ltx-2.3-22b-ic-lora-colorization-0.9.safetensors) |
| Colorization IC-LoRA | 2.5 | 0.91 GB | B&W to color | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Colorization/resolve/main/ltx-2.5-22b-ic-lora-colorization-0.9.safetensors) |
| DeArchive LTX-2.3 | 2.3 | — | Archive-quality restoration | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/ltx-2.3-dearchive-lora) |
| Deblur IC-LoRA | 2.3 | 0.91 GB | Deblur / sharpen | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Deblur/resolve/main/ltx-2.3-22b-ic-lora-deblur-0.9.safetensors) |
| Deblur IC-LoRA | 2.5 | 0.91 GB | Deblur / sharpen | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Deblur/resolve/main/ltx-2.5-22b-ic-lora-deblur-0.9.safetensors) |
| Decompression IC-LoRA | 2.3 | 0.91 GB | Remove compression artifacts | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Decompression/resolve/main/ltx-2.3-22b-ic-lora-decompression-0.9.safetensors) |
| Decompression IC-LoRA | 2.5 | 0.91 GB | Remove compression artifacts | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Decompression/resolve/main/ltx-2.5-22b-ic-lora-decompression-0.9.safetensors) |
| IC-LoRA-Colorizer | 2.3 | 0.33 GB | Add color to footage | [![DoctorDiffusion](https://img.shields.io/badge/DoctorDiffusion-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/DoctorDiffusion/LTX-2.3-IC-LoRA-Colorizer) |
| IC-LoRA-Deinterlace | 2.3 | — | Deinterlace video | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2.3-22b-IC-LoRA-Deinterlace) |
| IC-LoRA-MotionDeblur | 2.3 | — | Remove motion blur | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2.3-22b-IC-LoRA-MotionDeblur) |
| IC-LoRA-ReFocus | 2.3 | — | Refocus / depth-of-field | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2.3-22b-IC-LoRA-ReFocus) |
| IC-LoRA-Uncompress | 2.3 | — | Decompress artifacts | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2.3-22b-IC-LoRA-Uncompress) |
| Instant-Shave IC-LoRA | 2.3 | 0.65 GB | Remove facial hair | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Instant-Shave/resolve/main/ltx-2.3-22b-ic-lora-instant-shave-0.9.safetensors) |
| LensRemover IC-LoRA | 2.3 | 0.33 GB | Remove lens / glass artifacts | [![JanKanta](https://img.shields.io/badge/JanKanta-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/JanKanta/ltx-2.3-22b-ic-lora-lens_remover/resolve/main/lens-remover-ltx23-ic-lora.safetensors) |
| LTX-2 IC-LoRA-Ungrade | 2 | — | Upscale / ungrade (LTX-2) | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2-19b-IC-LoRA-Ungrade) |
| LTX-2.3 IC-LoRA-Ungrade | 2.3 | — | Upscale / ungrade (LTX-2.3) | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2.3-22b-IC-LoRA-Ungrade) |
| Restore IC-LoRA | 2.5 | 1.71 GB | Archival footage restoration (v2v) — decayed/damaged historical video | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Restore/resolve/main/ltx-2.5-22b-ic-lora-restore-1.0.safetensors) |
| RoadReady IC-LoRA | 2.3 | 0.33 GB | Road-surface cleanup (removes cracks/stains; LTX LoRA Jam) | [![DriveEK](https://img.shields.io/badge/DriveEK-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/DriveEK/roadready-ltx23-iclora/resolve/main/roadready_iclora_ltx23_step2000_rank32.safetensors) |

#### ❖ IC-LoRA · Outpaint

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| IC-LoRA-Outpaint | 2.3 | — | Extend frame borders | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/LTX-2.3-22b-IC-LoRA-Outpaint) |
| In-Outpainting IC-LoRA | 2.3 | 1.31 GB | Inpaint + outpaint | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-In-Outpainting/resolve/main/ltx-2.3-22b-ic-lora-in-outpainting-0.9.safetensors) |
| Inpaint Masked R2V | 2.3 | 0.33 GB | Masked region-based inpainting for reference-to-video (rank 32, 3000 steps) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/LTX-LoRAs/resolve/main/ltx23_inpaint_masked_r2v_rank32_v1_3000steps.safetensors) |
| Inpaint Masked T2V — 2500 steps | 2.3 | 1.31 GB | Masked region-based inpainting for text-to-video (rank 128) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/LTX-LoRAs/resolve/main/ltx23_inpaint_masked_t2v_rank128_v1_02500steps.safetensors) |
| Inpaint Masked T2V — 10000 steps | 2.3 | 1.31 GB | Masked region-based inpainting for text-to-video (rank 128) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/LTX-LoRAs/resolve/main/ltx23_inpaint_masked_t2v_rank128_v1_10000steps.safetensors) |
| VR-360-Outpaint IC-LoRA | 2.3 | — | 360 deg VR outpainting | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/VR-360-Outpaint-LTX2.3-IC-LoRA) |

#### ❖ IC-LoRA · Relight

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Day-To-Night IC-LoRA | 2.3 | 0.33 GB | Day to night relight | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Day-To-Night/resolve/main/ltx-2.3-22b-ic-lora-day-to-night-0.9.safetensors) |
| Day-To-Night IC-LoRA | 2.5 | 0.33 GB | Day to night relight | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Day-To-Night/resolve/main/ltx-2.5-22b-ic-lora-day-to-night-0.9.safetensors) |
| Golden Hour IC-LoRA | 2.3 | 0.33 GB | Golden-hour lighting | [![Hoffm4nz](https://img.shields.io/badge/Hoffm4nz-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Hoffm4nz/LTX-2.3-22b-IC-LoRA-Golden-Hour) |
| Golden Hour IC-LoRA | 2.5 | 0.33 GB | Golden-hour relighting (v2v) — trigger `ADD GOLDEN HOUR`; rank 32, default release is step 500 | [![Hoffm4nz](https://img.shields.io/badge/Hoffm4nz-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Hoffm4nz/LTX-2.5-22b-IC-LoRA-Golden-Hour/resolve/main/ltx-2.5-22b-ic-lora-golden-hour.safetensors) |
| Relight IC-LoRA | 2.3 | 0.33 GB | Relight scene lighting | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Relight/resolve/main/ltx-2.3-22b-ic-lora-relight-1.0.safetensors) |
| Relight LoRA (step 3000) | 2.5 | 0.33 GB | Reference-conditioned relight (rank 32; steps 500–3000 in /checkpoints) | [![NeuralLightStage](https://img.shields.io/badge/NeuralLightStage-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/NeuralLightStage/LTX-2.5-relight-lora) |


◦ The **2.5 Golden Hour** release ships four extra checkpoints for a warmer look — `checkpoints/lora_weights_step_00250` (milder) to `…_step_01000` (warmest); the root file is the recommended step-500 default. The 2.3 adapter stays on its own repo.

#### ❖ IC-LoRA · Edit

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| EditAnything Global — 6000 steps (prodigy) | 2.3 | 1.31 GB | Global object editing (rank 128, 6000 steps) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/LTX-LoRAs/resolve/main/ltx23_edit_anything_global_rank128_v1_6000steps_prodigy.safetensors) |
| EditAnything Global — 9000 steps (adamw) | 2.3 | 1.31 GB | Global object editing (rank 128, 9000 steps) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/LTX-LoRAs/resolve/main/ltx23_edit_anything_global_rank128_v1_9000steps_adamw.safetensors) |
| EditAnything v2.0 (EllaPriest45 mirror) | 2.5 | 2.47 GB | Remove / replace / add / restyle objects or people (ships its own workflow JSON) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/EditAnything%20v2.0%20-%20LTX%202.5.safetensors) |
| IC-LoRA-EditRefVid v1 | 2.3 | — | Reference-video editing | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_IC-LoRA-EditRefVid_v1) |
| LTX2.3-ICEdit-Insight | 2.3 | — | Insight-guided editing | [![joyfox](https://img.shields.io/badge/joyfox-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/joyfox/LTX2.3-ICEdit-Insight) |
| Singularity OmniCine Preview 0.1 | 2.3 | — | Cinematic edit pipeline (preview) | [![WarmBloodAban](https://img.shields.io/badge/WarmBloodAban-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/WarmBloodAban/Singularity_LTX-2.3_OmniCine_Preview0.1) |
| Singularity OmniCine V1 | 2.3 | 2.57 GB | Cinematic edit pipeline | [![WarmBloodAban](https://img.shields.io/badge/WarmBloodAban-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/WarmBloodAban/Singularity-LTX-2.3_OmniCine_V1) |

#### ❖ IC-LoRA · Effect

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Alpha-Gen IC-LoRA | 2.5 | 1.31 GB | Alpha-matte generation / background removal (v2v) — hair, smoke, fur, fire, sheer fabric | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen/resolve/main/ltx-2.5-22b-ic-lora-alpha-gen-0.9.safetensors) |
| Alpha Gen (EllaPriest45 mirror) | 2.5 | 1.31 GB | Alpha-matte generation — filename caps it at 145 frames / 1920×1080 max, 1 str; ships its own workflow JSON | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/Alpha%20Gen%20-%20LTX2.5%20-%20145frames%20max%2C1920x1080%20max%2C1str.safetensors) |
| Cel-Character IC-LoRA | 2.5 | 0.33 GB | Live-action → 2D cel character (rank 32; bg stays photographic) | [![Baberg](https://img.shields.io/badge/Baberg-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Baberg/ltx-2.5-22b-ic-lora-cel-character/resolve/main/ltx25-iclora-cartoon-cum3250.safetensors) |
| Cinemagraph LoRA | 2.3 | 0.20 GB | Selective-motion cinemagraph (i2v) | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-LoRA-Cinemagraph/resolve/main/ltx-2.3-22b-lora-cinemagraph-0.9.safetensors) |
| Cinemagraph LoRA | 2.5 | 0.20 GB | Selective-motion cinemagraph (i2v) | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-LoRA-Cinemagraph/resolve/main/ltx-2.5-22b-lora-cinemagraph-0.9.safetensors) |
| Cross-Eyed (stereo) IC-LoRA | 2.3 | 0.33 GB | Stereoscopic / cross-eyed | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Cross-Eyed/resolve/main/ltx-2.3-22b-ic-lora-cross-eyed-0.9.safetensors) |
| Exploded-View XPLDV LoRA | 2.5 | 0.40 GB | Product exploded-view disassembly (i2v, v5) | [![DigitalByte](https://img.shields.io/badge/DigitalByte-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/DigitalByte/LTX-2.5-Exploded-View-XPLDV/resolve/main/ltx-2.5-xpldv_v5-lora.safetensors) |
| FXIC LTX2 IC-LoRA | 2 | — | VFX / FX effect control | [![oumoumad](https://img.shields.io/badge/oumoumad-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/oumoumad/fxic-ltx2-iclora) |
| GameTwirl turntable LoRA | 2.5 | 0.43 GB | i2v turntable — spins a game asset 360° in place, camera fixed (trigger `gametwirl`; step 3000) | [![NanoMathias](https://img.shields.io/badge/NanoMathias-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/NanoMathias/ltx-2.5-gametwirl/resolve/main/lora_weights_step_03000.safetensors) |
| Hairwind wind-in-hair IC-LoRA (v01) | 2.3 | 0.33 GB | Reference-video VFX: adds wind and storm to hair in existing footage (rank 32, step 3000, bf16, 480 A/B pairs, header-verified); trigger `WINDSTORM`, 960x544, 8n+1 frames, 30 steps, CFG 3.0 — **work in progress** | [![gutpunkt](https://img.shields.io/badge/gutpunkt-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/gutpunkt/Hairwind-LTX2.3-IC-LoRA/resolve/main/hairwind_v01_ltx23_ic_lora.safetensors) |
| IC-LoRA-UI (linoyts) | 2.3 | — | UI / screen overlay | [![linoyts](https://img.shields.io/badge/linoyts-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/linoyts/ltx2-ic-lora-ui) |
| Sandstorm IC-LoRA | 2.5 | 0.33 GB | Sandstorm / dust-haze weather effect (v2v) — trigger `ADD SANDSTORM` plus a density line (light dust haze → near whiteout); rank 32, step 2000 | [![Hoffm4nz](https://img.shields.io/badge/Hoffm4nz-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Hoffm4nz/LTX-2.5-22b-IC-LoRA-Sandstorm/resolve/main/ltx-2.5-22b-ic-lora-sandstorm.safetensors) |
| Seamless-Equirectangular LoRA | 2.3 | — | Seamless 360 deg equirect | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/Seamless-Equirectangular-LTX2.3-LoRA) |
| TTM IC-LoRA | 2.3 | — | Texture / transition morph | [![siraxe](https://img.shields.io/badge/siraxe-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/siraxe/TTM_IC-lora_ltx2.3) |
| Water-Simulation IC-LoRA | 2.3 | 0.91 GB | Water simulation effect | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Water-Simulation/resolve/main/ltx-2.3-22b-ic-lora-water-simulation-0.9.safetensors) |
| Water-Simulation IC-LoRA | 2.5 | 0.91 GB | Water simulation effect | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Water-Simulation/resolve/main/ltx-2.5-22b-ic-lora-water-simulation-0.9.safetensors) |


◦ The **Sandstorm** IC-LoRA is a v2v adapter: feed a clear clip in as the reference, keep the LoRA on the stage that still sees it and pass `--skip-stage-2` so it runs at its native 960×544. Density is set by the prompt, not by the LoRA strength — keep strength at 1.0.

◦ **Hairwind v01** is explicitly experimental: trained on 96 synthetic Blender calm/windy hair pairs, it transfers only subtly to live-action footage, affects hair only (not clothing or foliage) and ties wind direction to head orientation; v02 with world-fixed wind is in development.

#### ❖ Camera

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Camera Control: dolly-in (LTX-2) | 2 | — | Dolly-in move | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-In) |
| Camera Control: dolly-left (LTX-2) | 2 | — | Dolly-left move | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Left) |
| Camera Control: dolly-out (LTX-2) | 2 | — | Dolly-out move | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Out) |
| Camera Control: dolly-right (LTX-2) | 2 | — | Dolly-right move | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Dolly-Right) |
| Camera Control: jib-down (LTX-2) | 2 | — | Jib-down move | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Down) |
| Camera Control: jib-up (LTX-2) | 2 | — | Jib-up move | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Jib-Up) |
| Camera Control: static (LTX-2) | 2 | — | Locked / static camera | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-LoRA-Camera-Control-Static) |
| EarthZoomOut | 2 | 0.86 GB | Zoom-out from the subject all the way to outer space (trigger `EARTHZO`; steps 1000–2000) | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/EarthZoomOut-LoRA-LTX-2-19b) |
| Formula1 Cockpit T-Cam LoRA | 2.3 | — | F1 onboard T-cam view | [![mxturbo](https://img.shields.io/badge/mxturbo-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/mxturbo/Formula1-Cockpit-T-Cam-LTX2.3) |
| FPV motion LoRA | 2.3 | 0.31 GB | Smooth FPV drone motion | [![chsengni](https://img.shields.io/badge/chsengni-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/chsengni/ltx2.3-fpv-motion) |
| HERO CAM | 2 | 0.86 GB | Hero-cam framing (steps 1500 / 2000) | [![Nebsh](https://img.shields.io/badge/Nebsh-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nebsh/LTX2_Herocam_Lora) |
| Layout-to-Render IC-LoRA | 2.5 | 1.31 GB | Render a shot from a layout / blocking sketch (v2v, `camera-control`); ships its own two-stage distilled workflow | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render/resolve/main/ltx-2.5-22b-ic-lora-layout-to-render-1.0.safetensors) |
| Object POV | 2 | 0.86 GB | Object point-of-view shot (step 2000) | [![Nebsh](https://img.shields.io/badge/Nebsh-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nebsh/POVObject) |
| ReelBids crane-down camera LoRA | 2.5 | 0.20 GB | Crane-down camera move (steps 100–2000) | [![AhsanHareem](https://img.shields.io/badge/AhsanHareem-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AhsanHareem/reelbids-ltx25-cranedown-lora) |
| ReelBids crane-down camera LoRA v2 | 2.5 | 0.20 GB | Crane-down camera move (v2, with dataset samples; steps 100–2000) | [![AhsanHareem](https://img.shields.io/badge/AhsanHareem-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AhsanHareem/reelbids-ltx25-cranedown-lora-v2) |
| ReelBids crane-up camera LoRA | 2.5 | 0.20 GB | Crane-up camera move (steps 100–2000) | [![AhsanHareem](https://img.shields.io/badge/AhsanHareem-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AhsanHareem/reelbids-ltx25-craneup-lora) |
| ReelBids dolly-in camera LoRA | 2.5 | 0.20 GB | Dolly-in (speed token) | [![AhsanHareem](https://img.shields.io/badge/AhsanHareem-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AhsanHareem/reelbids-ltx25-camera-lora) |
| ReelBids orbit camera LoRA | 2.5 | 0.20 GB | Orbit camera move (steps 100–2000) | [![AhsanHareem](https://img.shields.io/badge/AhsanHareem-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AhsanHareem/reelbids-ltx25-orbit-lora) |
| ReelBids orbit camera LoRA v4mixed | 2.5 | 0.20 GB | Orbit camera move (v4 mixed blend; steps 100–2000) | [![AhsanHareem](https://img.shields.io/badge/AhsanHareem-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AhsanHareem/reelbids-ltx25-orbit-lora-v4mixed) |

#### ❖ Audio / Foley

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| akuspace-ltx25 v0.5 | 2.5 | 0.16 GB | Audio-reactive space FX | [![KoshiMazaki](https://img.shields.io/badge/KoshiMazaki-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/KoshiMazaki/akuspace-ltx25) |
| American Accent (audio) LoRA | 2.3 | 0.18 GB | American-accent TTS | [![joeygambino](https://img.shields.io/badge/joeygambino-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/joeygambino/ltx23-accent-american-audio-lora/resolve/main/ltx23_accent_american_v2_rank32.safetensors) |
| AVC-Reward LoRA | 2 | 1.23 GB | Audio-video consistency RL (reward-tuned) | [![Tsuki0512](https://img.shields.io/badge/Tsuki0512-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Tsuki0512/LTX-2-AVCReward-LoRA/resolve/main/adapter_model.safetensors) |
| Audio-Only-Context IC-LoRA (audio-only) | 2.3 | 0.16 GB | Audio-only context gen | [![fbjr](https://img.shields.io/badge/fbjr-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/fbjr/LTX-2.3-22b-IC-LoRA-Audio-Only-Context/resolve/main/audio_only_step_01000.safetensors) |
| Audio-Only-Context IC-LoRA (cross-modal) | 2.3 | 0.29 GB | Audio + video context gen | [![fbjr](https://img.shields.io/badge/fbjr-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/fbjr/LTX-2.3-22b-IC-LoRA-Audio-Only-Context/resolve/main/cross_modal_step_01000.safetensors) |
| DJ LoRA | 2.3 | 1.71 GB | DJ / mixing visuals | [![zzmicer](https://img.shields.io/badge/zzmicer-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/zzmicer/ltx2-dj-lora-lr5e4-rank128/resolve/main/lora_weights_step_01800.safetensors) |
| DramaBox TTS IC-LoRA (r128) | 2.3 | 0.67 GB | Expressive TTS extracted from Resemble AI DramaBox (audio branch; r64 also in repo) | [![guey-khala-mari](https://img.shields.io/badge/guey--khala--mari-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/guey-khala-mari/LTX-2.3-Resemble-Ai-Dramabox-IC-LoRa/resolve/main/lora/resemble_ai_dramabox_ic_lora_r128_comfyui.safetensors) |
| DramaBox TTS IC-LoRA (r64) | 2.3 | 0.34 GB | Expressive TTS extracted from Resemble AI DramaBox (audio branch; smaller rank) | [![guey-khala-mari](https://img.shields.io/badge/guey--khala--mari-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/guey-khala-mari/LTX-2.3-Resemble-Ai-Dramabox-IC-LoRa/resolve/main/lora/resemble_ai_dramabox_ic_lora_r64_comfyui.safetensors) |
| Foley LoRA | 2.3 | — | Foley sound synthesis | [![FuzzPuppy](https://img.shields.io/badge/FuzzPuppy-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/FuzzPuppy/LTX-2.3-Foley-LoRA) |
| Foley-V2A LoRA | 2.3 | 0.22 GB | Video to audio (foley) | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-LoRA-Foley-V2A) |
| Guitar LoRA | 2.3 | 1.71 GB | Guitar-playing visuals | [![zzmicer](https://img.shields.io/badge/zzmicer-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/zzmicer/ltx2.3-22b-guitar-lora/resolve/main/lora_weights_step_03000.safetensors) |
| JUST-DUB-IT (LipDubbing) | 2 | 4.93 GB | Lip-sync dubbing | [![justdubit](https://img.shields.io/badge/justdubit-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/justdubit/justdubit/resolve/main/ltx-2-19b-ic-lora-lipdubbing.safetensors) |
| OmniNFT RL-LoRA (Kijai mirror) | 2.3 | 0.62 GB | Audio-driven RL (mirror) | [![Kijai](https://img.shields.io/badge/Kijai-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Kijai/LTX2.3_comfy/resolve/main/loras/LTX-2.3-OmniNFT-RL-Lora_bf16.safetensors) |
| OmniNFT RL-LoRA (LTX-2) | 2 | 1.23 GB | Audio-driven RL (LTX-2) | [![zghhui](https://img.shields.io/badge/zghhui-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/zghhui/OmniNFT/resolve/main/LTX-2-RL-Lora/adapter_model.safetensors) |
| OmniNFT RL-LoRA (LTX-2.3) | 2.3 | 1.23 GB | Audio-driven RL (LTX-2.3) | [![zghhui](https://img.shields.io/badge/zghhui-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/zghhui/OmniNFT/resolve/main/LTX-2.3-RL-Lora/adapter_model.safetensors) |
| Sax (audio) LoRA | 2 | 0.40 GB | Saxophone-playing visuals | [![zzmicer](https://img.shields.io/badge/zzmicer-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/zzmicer/ltx2-sax-lora-noaudio/resolve/main/lora_weights_step_04000.safetensors) |
| SyFe Plain-AV LoRA | 2.3 | 0.86 GB | Plain audio/video LoRA — six checkpoints: production v1 / v2 (0.86 GB), bilingual and cuval builds (0.43 GB), a tv run (0.86 GB) and a unified v5 (0.11 GB) | [![SyFeee](https://img.shields.io/badge/SyFeee-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SyFeee/LTX-2.3-SyFe-Plain-AV-LoRA) |
| Violin (8s) LoRA | 2.3 | 0.86 GB | Violin-playing visuals | [![zzmicer](https://img.shields.io/badge/zzmicer-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/zzmicer/ltx2-violin8s-lora/resolve/main/lora_weights_step_03000.safetensors) |

◦ **AVC-Reward LoRA** ([Tsuki0512](https://huggingface.co/Tsuki0512/LTX-2-AVCReward-LoRA)) is the **LTX-2 dev** adapter optimized against AVC-Reward, an event-centric audio-video consistency reward model ([arXiv:2610.22321](https://arxiv.org/abs/2610.22321) · [project page](https://tsuki0512.github.io/AVC-Reward.github.io/) · [code](https://github.com/Tsuki0512/AVC-Reward)) that scores event-level temporal synchronization and attribute alignment between the audio and video tracks. Research usage: merge into `ltx-2-19b-dev.safetensors` with the repo's `merge_lora.py`, then run the author's inference script — not a drop-in ComfyUI LoRA.

#### ❖ I2V Adapter

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Image-to-Video Adapter LoRA | 2 | — | Image to video adapter | [![MachineDelusions](https://img.shields.io/badge/MachineDelusions-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/MachineDelusions/LTX-2_Image2Video_Adapter_LoRa) |
| Image-to-Video Adapter LoRA (siraxe variant) | 2 | 2.62 GB | I2V adapter (mirror) | [![siraxe](https://img.shields.io/badge/siraxe-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/siraxe/MachineDelusions_LTX-2_Image2Video_Adapter_LoRa) |
| VBVR-lora-I2V | 2.3 | — | VBVR image to video | [![LiconStudio](https://img.shields.io/badge/LiconStudio-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/LiconStudio/Ltx2.3-VBVR-lora-I2V) |
| VBVR-lora-I2V Special | 2.3 | — | VBVR I2V (special) | [![LiconStudio](https://img.shields.io/badge/LiconStudio-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/LiconStudio/Ltx2.3-VBVR-lora-I2V) |

#### ❖ Enhance / Upscale

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| CQ Enhancer — images (r128) | 2.5 | 1.32 GB | Image enhancer (r128) | [![CQdesign](https://img.shields.io/badge/CQdesign-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/CQdesign/LTX-2.5-CQ-Video-and-Image-Enhancer-LoRAs/resolve/main/ltx2.5-CQ-enhancer-lora-for-images-rank128.safetensors) |
| CQ Enhancer — videos (r128) | 2.5 | 1.32 GB | Video enhancer (r128) | [![CQdesign](https://img.shields.io/badge/CQdesign-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/CQdesign/LTX-2.5-CQ-Video-and-Image-Enhancer-LoRAs/resolve/main/ltx2.5-CQ-enhancer-lora-for-videos-rank128.safetensors) |
| CQ Enhancer V2 (video) | 2.5 | 1.34 GB | Generative video enhance/restore — more natural, ghost-free (use the V2 workflow) | [![CQdesign](https://img.shields.io/badge/CQdesign-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/CQdesign/LTX-2.5-CQ-Video-and-Image-Enhancer-LoRAs/resolve/main/ltx2.5-CQ-enhancer-lora-V2.safetensors) |
| CQ Enhancer V2 (video) — RunningHub mirror | 2.5 | 1.34 GB | Same V2 video weights as above (1,278 MiB), mirrored by RunningHub for one-click online runs | [![RunningHubAI](https://img.shields.io/badge/RunningHubAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/RunningHubAI/rh-ltx2.5-cq-enhancer-lora-v2.safetensors-lora/resolve/main/ltx2.5-CQ-enhancer-lora-V2.safetensors) |
| CrispLora | 2.3 | — | Sharpen / detail boost | [![VetoBugger](https://img.shields.io/badge/VetoBugger-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/VetoBugger/LTX2.3-CrispLora) |
| Detailer IC-LoRA | 2 | — | Add fine detail | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2-19b-IC-LoRA-Detailer) |
| Enhancer1 | 2.3 | — | General enhancer | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX2.3_Enhancer1) |
| Enhancer2 | 2.3 | — | General enhancer | [![vrgamedevgirl84](https://img.shields.io/badge/vrgamedevgirl84-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vrgamedevgirl84/LTX2.3_enhancer2) |
| HDR IC-LoRA | 2.3 | — | HDR tone mapping | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-HDR) |
| LTX Image Upscaler (upscalify IC5) | 2.3 | 0.81 GB | Conceptual upscale LoRA for blurry / pixelated stills → up to 1920×1920 — trigger `4psc4l1fy, a blurry pixelated image transitions into a static sharp high quality image` (rank 128; the bundled workflow is strongly recommended) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/LTX%20Image%20Upscaler%20-%20LTX2.3%20-%204psc4l1fy%2Ca%20blurry%20pixelated%20image%20transitions%20into%20a%20static%20sharp%20high%20quality%20image.safetensors) |
| Pixel-Spatial-Upscaler IC-LoRA | 2.3 | 0.65 GB | Spatial upscale x2 | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler/resolve/main/ltx-2.3-22b-ic-lora-pixel-spatial-upscaler-x2-0.9.safetensors) |
| Pixel-Spatial-Upscaler IC-LoRA | 2.3 | 0.65 GB | Spatial upscale x4 | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Pixel-Spatial-Upscaler/resolve/main/ltx-2.3-22b-ic-lora-pixel-spatial-upscaler-x4-0.9.safetensors) |
| Pixel-Spatial-Upscaler IC-LoRA | 2.5 | 327.32 MB | Spatial upscale x2 | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Pixel-Spatial-Upscaler/resolve/main/ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0.safetensors) |
| Refine-Details IC-LoRA | 2.5 | 1.31 GB | Detail refinement / micro-contrast boost (v2v, upscaling) | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Refine-Details/resolve/main/ltx-2.5-22b-ic-lora-refine-details-1.0.safetensors) |
| SDR-To-HDR IC-LoRA | 2.5 | 1.31 GB | SDR → HDR conversion (v2v) — paper [arXiv:2604.11788](https://arxiv.org/abs/2604.11788) | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-SDR-To-HDR/resolve/main/ltx-2.5-22b-ic-lora-sdr-to-hdr-1.0.safetensors) |
| Skin-Hair LoRA | 2.3 | — | Skin / hair refinement | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/LTX-2.3-skin-hair) |
| Upscale IC-LoRA | 2.3 | — | Upscale resolution | [![Zlikwid](https://img.shields.io/badge/Zlikwid-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Zlikwid/LTX_2.3_Upscale_IC_Lora) |

◦ The SDR-To-HDR IC-LoRA ships a small companion scene embedding that must be loaded alongside the main weights: [`ltx-2.5-22b-ic-lora-sdr-to-hdr-scene-emb.safetensors`](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-SDR-To-HDR/resolve/main/ltx-2.5-22b-ic-lora-sdr-to-hdr-scene-emb.safetensors) (12.61 MB).

◦ The **LTX Image Upscaler** LoRA ships with its own workflow — [`LTX Image Upscaler - LTX2.3 - 4psc4l1fy,….json`](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/LTX%20Image%20Upscaler%20-%20LTX2.3%20-%204psc4l1fy%2Ca%20blurry%20pixelated%20image%20transitions%20into%20a%20static%20sharp%20high%20quality%20image.json) (258 KB), mirrored from the author's `EllaPriest45/LTX2.3_base` drop folder (no primary Hugging Face repo exists for this LoRA).

#### ❖ Character / Face-Swap

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Arcane-Jinx v1 | 2.3 | 1.71 GB | Jinx character design inspired by Arcane (step 21000) | [![Cseti](https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Cseti/LTX2.3-22B_Arcane-Jinx_v1) |
| Bender (Futurama) | 2.3 | 0.67 GB | Bender character LoRA — triggers `2d animation`, `Bender the bending robot` | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.3-Bender) |
| Best Face Swap — bernini r64 high-noise (WAN22) | 2 | 0.61 GB | Face / head swap (WAN22) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap-Video/resolve/main/wan22/headswap_bernini_r64_73f640_step3000_high_noise.safetensors) |
| Best Face Swap — bernini r64 low-noise (WAN22) | 2 | 0.61 GB | Face / head swap (WAN22) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap-Video/resolve/main/wan22/headswap_bernini_r64_73f640_step3000_low_noise.safetensors) |
| Best Face Swap — head_swap_v1 13500 ff (LTX-2) | 2 | 1.31 GB | Head swap (first frame) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap-Video/resolve/main/ltx-2/head_swap_v1_13500_first_frame.safetensors) |
| Best Face Swap — head_swap_v1 8750 flf (LTX-2) | 2 | 1.31 GB | Head swap (first+last) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap-Video/resolve/main/ltx-2/head_swap_v1_8750_first_and_last_frame.safetensors) |
| Best Face Swap — head_swap_v2 multimodes (LTX-2) | 2 | 1.32 GB | Head swap (multi-mode) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap-Video/resolve/main/ltx-2/head_swap_v2_multimodes.safetensors) |
| Best Face Swap — head_swap_v3 r-adaptive (LTX-2.3) | 2.3 | 1.36 GB | Head swap (adaptive rank) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap-Video/resolve/main/ltx-2.3/head_swap_v3_rank_adaptive_fro_098.safetensors) |
| Best Face Swap — head_swap_v3 r64 (LTX-2.3) | 2.3 | 0.65 GB | Head swap (rank 64) | [![Alissonerdx](https://img.shields.io/badge/Alissonerdx-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Alissonerdx/BFS-Best-Face-Swap-Video/resolve/main/ltx-2.3/head_swap_v3_rank_64.safetensors) |
| Best Face Swap R128 (EllaPriest45 mirror) | 2.5 | 0.65 GB | Face swap (rank 128; R64 also in repo) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/BFS%20-%20Best%20Face%20Swap%20R128%20-%20LTX2.5.safetensors) |
| Best Face Swap R64 (EllaPriest45 mirror) | 2.5 | 0.65 GB | Face swap (rank 64; R128 also in repo) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/BFS%20-%20Best%20Face%20Swap%20R64%20-%20LTX2.5.safetensors) |
| Donald Trump | 2 | 0.62 GB | Donald Trump character likeness | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.DonaldTrump) |
| Euni (portrait, cometa21) | 2.5 | 0.43 GB | Character identity — Euni portrait LoRA (rank 32, 1500 steps, trigger `euni`) | [![cometa21](https://img.shields.io/badge/cometa21-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/cometa21/euni-lora-ltx25/resolve/main/lora_weights_step_01500.safetensors) |
| GroupPhoto | 2 | 0.86 GB | Multi-person group-photo composition — other people gather around an input subject (trigger `GR0UP`, I2V) | [![TheBurgstall](https://img.shields.io/badge/TheBurgstall-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TheBurgstall/GroupPhoto-LoRA-LTX-2-19b) |
| Homelander | 2.3 | 1.35 GB | The Boys' Homelander character IC-LoRA — trigger `HeroHomelander` (+ optional `wearing red leather gloves` / `dark blue cape and ornate red-and-gold collar`); rank-64 v1 / rank-32 v2 (0.67 GB), 1500 steps; occasional letterbox bars | [![ssjenforcer191](https://img.shields.io/badge/ssjenforcer191-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/ssjenforcer191/Homelander_LTX2.3) |
| Iara v2 (identity) | 2.5 | 0.62 GB | Character identity — Iara v2 (step 1000; 750 also in repo) | [![aztro](https://img.shields.io/badge/aztro-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/aztro/ltx-2.5-iara-v2-lora/resolve/main/checkpoints/lora_weights_step_01000.safetensors) |
| Jesse (identity, trial) | 2.3 | 0.32 GB | Experimental character identity — Jesse (rank 32, 100-step trial on 15 stills, trigger `jesseperson`; unvalidated, no voice) | [![mckitai](https://img.shields.io/badge/mckitai-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/mckitai/jesse-ltx23-trial/resolve/main/jesse-ltx23-trial-official-prefix.safetensors) |
| Jenna Coleman | 2.3 | 1.35 GB | Jenna Coleman character LoRA (rank 64) | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.3-Jenna_Coleman) |
| Kermit the Frog | 2.3 | 0.67 GB | Kermit the Frog character LoRA (v2.12) | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.3-Kermit_the_Frog) |
| Licon MSR V1 (LTX-2.5, Multiple Subject Ref) | 2.5 | 1.31 GB | Multi-subject reference | [![LiconStudio](https://img.shields.io/badge/LiconStudio-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/LiconStudio/LTX-2.5-Multiple-Subject-Reference/resolve/main/LTX-2.5-Licon-MSR-V1.safetensors) |
| Licon MSR V2 (LTX-2.5, Multiple Subject Ref) | 2.5 | 2.21 GB | Multi-subject reference (v2; V1 + per-scene validation sets also in repo) | [![LiconStudio](https://img.shields.io/badge/LiconStudio-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/LiconStudio/LTX-2.5-Multiple-Subject-Reference/resolve/main/LTX-2.5-Licon-MSR-V2.safetensors) |
| Licon MSR V2 (Multiple Subject Ref) | 2.3 | — | Multi-subject reference | [![LiconStudio](https://img.shields.io/badge/LiconStudio-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/LiconStudio/LTX-2.3-Multiple-Subject-Reference) |
| LTX-2.3 Dual-Character LoRA | 2.3 | — | Two-character scene | [![SyFeee](https://img.shields.io/badge/SyFeee-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SyFeee/LTX2.3-Dual-Character-en) |
| LTX2.3_Characters (EllaPriest45 collection) | 2.3 | 139 GB | Per-celebrity / per-character likeness collection (394 weights; mirrors indexed in block 20) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_Characters) |
| Marge Simpson | 2.3 | 0.67 GB | Marge Simpson character LoRA trained on LTX-2.3 Dev — triggers `2d animation`, `Marge Simpson` (use `2d animation` to avoid 3D output) | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.3-Marge_Simpson) |
| Rick and Morty v2 | 2.3 | 1.35 GB | Rick and Morty animated style (v2, trained on the Smith and Rick Sanchez characters; 6000-step checkpoint also in repo — the older BETA repo now redirects here) | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.3-Rick_And_Morty_v2) |
| SyFeee Chinese Drama char LoRA | 2.3 | 0.86 GB | Historical-drama character trained on 78 episodes — live-action photoreal Han-dynasty / wuxia generation; triggers `char_0_person`–`char_9_person`, 0.8–0.9 str (step 3000) | [![SyFeee](https://img.shields.io/badge/SyFeee-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SyFeee/ltx2.3-chinese-drama-charlora) |
| SyFeee ID-LoRA | 2.3 | 1.16 GB | Identity preservation across frames — two checkpoints (`id_lora_ours_768` step 3000 / `id_lora_ours_704` step 6000) | [![SyFeee](https://img.shields.io/badge/SyFeee-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/SyFeee/LTX-2.3-SyFe-ID-LoRA) |
| Tessy (identity) | 2.5 | 0.43 GB | Character identity — Tessy (step 1500; 250–1250 also in repo) | [![aztro](https://img.shields.io/badge/aztro-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/aztro/ltx-2.5-tessy-lora/resolve/main/checkpoints/lora_weights_step_01500.safetensors) |
| Tessy (identity, cometa21) | 2.5 | 0.86 GB | Character identity — Tessy in TV / podcast settings (rank 64, 500 steps, trigger `tessy`) | [![cometa21](https://img.shields.io/badge/cometa21-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/cometa21/tessy-lora-ltx25/resolve/main/lora_weights_step_00500.safetensors) |
| Wednesday Addams | 2.3 | 0.67 GB | Wednesday Addams character LoRA | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.3-Wednesday_Addams) |

#### ❖ Motion

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Better NSFW motion v2.0 vSulphur | 2.3 | 0.65 GB | NSFW motion/physics boost (Sulphur-2 tuned) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/Better%20NSFW%20motion%20v2.0%20vSulphur%20-%20LTX2.3.safetensors) |
| Audio-Reactive LoRA | 2.3 | — | Audio-reactive motion | [![100percentrobot](https://img.shields.io/badge/100percentrobot-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/100percentrobot/LTX-2.3-Audio-Reactive-LORA) |
| Audio-Reactive LoRA v2 (RunningHub mirror) | 2.3 | 1.35 GB | Audio-reactive motion (v2) | [![RunningHubAI](https://img.shields.io/badge/RunningHubAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/RunningHubAI/rh-ltx2.3-audio-reactive-lora-v2.safetensors-lora/resolve/main/ltx2.3_audio_reactive_lora_v2.safetensors) |
| CQ Freeform Motion Transfer LoRA | 2.5 | 0.81 GB | Transfer any motion to a different character or object — prompt strongly affects the result; consistency fades past ~30 s | [![CQdesign](https://img.shields.io/badge/CQdesign-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/CQdesign/LTX-2.5-CQ-Freeform-Motion-Transfer-LoRAs/resolve/main/ltx2.5-CQ-freeform-motion-transfer-lora.safetensors) ┊ [![Ydudjsb](https://img.shields.io/badge/Ydudjsb-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Ydudjsb/LTX-2.5-CQ-Freeform-Motion-Transfer-LoRAs/resolve/main/ltx2.5-CQ-freeform-motion-transfer-lora.safetensors) |
| EllaPriest45 LTX2.3_Actions (collection) | 2.3 | 154 GB | Huge NSFW action / motion / pose collection (188 weights), plus EditAnything v1.1 (2-stage), Best-FaceID and OmniCine — pairs with 10Eros / Sulphur-2; mirrors indexed in block 20 | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_Actions) |
| Handheld run | 2 | 0.43 GB | Handheld camera-run motion (step 2000) | [![Nebsh](https://img.shields.io/badge/Nebsh-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Nebsh/LTX2_Handheld_run) |
| lynaNSFW DR34ML4Y AIO | 2.3 | 1.94 GB | AIO (all-in-one) NSFW LoRA — V1 / V2 / V3 builds (NSFW content only) | [![lynaNSFW](https://img.shields.io/badge/lynaNSFW-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/lynaNSFW/DR34ML4Y_AIO_NSFW_LTX23) |
| Motion Enhancer (N54W) | 2.3 | 2.27 GB | Boost motion dynamics | [![rzgar](https://img.shields.io/badge/rzgar-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/rzgar/LTX-2.3-Motion-Enhancer-n4w/resolve/main/LTX-2.3-Motion-Enhancer-n4w.safetensors) |
| Motion Stabilizer | 2.3 | — | Stabilize shaky footage | [![vpakarinen](https://img.shields.io/badge/vpakarinen-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/vpakarinen/motion-stabilizer-ltx-23) |
| Se0ulSeeker i2v NSFW collection | 2.3 | 27.45 GB | NSFW image-to-video LoRA collection (27 weights; NSFW content only) | [![Se0ulSeeker](https://img.shields.io/badge/Se0ulSeeker-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Se0ulSeeker/ltx_2.3_i2v_nsfw_loras) |
| Slow-Motion Control LoRA (i2v) | 2.5 | 0.65 GB | Slow-motion / speed control for i2v (auto-gated — sign in to download; repo ships a speed-control workflow and a distilled demo script) | [![Lightricks](https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Lightricks/LTX-2.5-22b-LoRA-Slow-Motion-Control/resolve/main/ltx-2.5-22b-lora-slow-motion-control-1.0.safetensors) |
| Squish | 2 | 0.43 GB | Squash-and-stretch squish motion | [![ovi054](https://img.shields.io/badge/ovi054-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/ovi054/LTX-2-19b-Squish-LoRA) |
| Sulphur Gyrating Hips | 2.3 | 0.67 GB | NSFW hip-thrust motion — trigger phrase `She thrusts her hips in a sexual manner` | [![Playtime-AI](https://img.shields.io/badge/Playtime--AI-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Playtime-AI/LTX-2.3_Sulphur-Gyrating_Hips) |


◦ **Ydudjsb** re-uploads the CQdesign motion-transfer weights byte-for-byte (812,454,088 B) together with the workflow JSON - listed as a mirror on the CQdesign row above; see also [❖ Ydudjsb](#wf-ydudjsb).
#### ❖ Adapter / Pipeline

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| LTX-2.5-cmf (full pipeline, 4-bit CMF) | 2.5 | 22.07 GB | Full 4-bit CMF pipeline | [![infosave](https://img.shields.io/badge/infosave-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/infosave/LTX-2.5-cmf) |
| Wan2.1 VAE Adapter | 2 | 0.45 GB | Wan2.1 VAE bridge | [![HDHCDev](https://img.shields.io/badge/HDHCDev-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/HDHCDev/Ltx2_2_Wan2.1_VAE_Adapter) |

#### ❖ Distill

| LoRA | Ver | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| Distilled LoRA 384-1.1 n4w (full rank) | 2.3 | 7.61 GB | Distillation (full rank) | [![rzgar](https://img.shields.io/badge/rzgar-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/rzgar/ltx-2.3-22b-distilled-lora-384-1.1-n4w/resolve/main/ltx-2.3-22b-distilled-lora-384-1.1_n4w.safetensors) |
| Distilled LoRA 384-1.1 n4w (rank 128) | 2.3 | 2.58 GB | Distillation (rank 128) | [![rzgar](https://img.shields.io/badge/rzgar-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/rzgar/ltx-2.3-22b-distilled-lora-384-1.1-n4w/resolve/main/ltx-2.3-22b-distilled-lora-384-1.1_rank_128_n4w.safetensors) |
| DMD LoRA (r256) | 2.3 | 5.10 GB | DMD few-step distillation — the DMD deltas extracted from JoyAI Echo, reshaped from the LTX 384 1.1 shapes with audio taken from the official distilled LoRA | [![TenStrip](https://img.shields.io/badge/TenStrip-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora/resolve/main/LTX2.3_DMD_reshaped_r256.safetensors) |
| DMD LoRA Hybrid v1 | 2.3 | 5.10 GB | DMD hybrid v1 — flat 0.5 blend across blocks 0–12, then a cosine ramp 0.5→0 over blocks 13–25 | [![TenStrip](https://img.shields.io/badge/TenStrip-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora/resolve/main/LTX2.3_DMD_hybrid_v1.safetensors) |
| DMD LoRA Hybrid v2 | 2.3 | 5.10 GB | DMD hybrid v2 — blocks 0–29 replaced with the 384 distilled LoRA at 0.8 video / 1.0 audio | [![TenStrip](https://img.shields.io/badge/TenStrip-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora/resolve/main/LTX2.3_DMD_hybrid_v2.safetensors) |
| JoyAI-Echo_r256 | 2.3 | 4.99 GB | JoyAI-Echo distill extracted for LTX-2.3 (from [jdopensource/JoyAI-Echo](https://huggingface.co/jdopensource/JoyAI-Echo)) — boosts prompt adherence and motion a little; use at 0.4–0.7 | [![TenStrip](https://img.shields.io/badge/TenStrip-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TenStrip/LTX2.3_JoyAI_Lora_Extracted/resolve/main/JoyAI-Echo_r256.safetensors) |
| JoyAI-Echo-content_r256 | 2.3 | 5.10 GB | Content-only variant of the extracted JoyAI-Echo distill | [![TenStrip](https://img.shields.io/badge/TenStrip-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/TenStrip/LTX2.3_JoyAI_Lora_Extracted/resolve/main/JoyAI-Echo-content_r256.safetensors) |
| DMD+Distill hybrid `b25-47` | 2.3 | 3.69 GB | DMD for the first blocks + Distill v1.0 @0.6 on the end blocks — smoother movement, cleanest colours (ComfyUI / Kohya layout) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b25-47_s06.safetensors) |
| DMD+Distill hybrid `b25-47` (WanGP) | 2.3 | 3.69 GB | Same merge in WanGP layout (prefix-stripped keys) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b25-47_s06_wgp.safetensors) |
| DMD+Distill hybrid `b35-47` | 2.3 | 2.61 GB | Balanced mix of DMD movement and Distill v1.0 colours (ComfyUI / Kohya layout) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b35-47_s06.safetensors) |
| DMD+Distill hybrid `b35-47` (WanGP) | 2.3 | 2.61 GB | Same merge in WanGP layout (prefix-stripped keys) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b35-47_s06_wgp.safetensors) |
| DMD+Distill hybrid `b35-47` (WanGP v2) | 2.3 | 2.61 GB | Same merge re-exported in diffusers PEFT layout (`diffusion_model.*`, 4,980 tensors) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b35-47_s06_wgp_v2.safetensors) |
| DMD+Distill hybrid `b35-47` (WanGP v3) | 2.3 | 2.56 GB | Diffusers PEFT re-export with a reduced tensor set (4,896 tensors / 1.28 B params vs 4,980 / 1.30 B) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b35-47_s06_wgp_v3.safetensors) |
| DMD+Distill hybrid `b45-46` | 2.3 | 1.59 GB | Maximum DMD movement — blocks 45–46 replaced (ComfyUI / Kohya layout) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b45-46_s06.safetensors) |
| DMD+Distill hybrid `b45-46` (WanGP) | 2.3 | 1.59 GB | Same merge in WanGP layout (prefix-stripped keys) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b45-46_s06_wgp.safetensors) |
| DMD+Distill hybrid `b45-47` | 2.3 | 1.65 GB | Maximum DMD movement with a colour-burn fix on the final output blocks (ComfyUI / Kohya layout) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b45-47_s06.safetensors) |
| DMD+Distill hybrid `b45-47` (WanGP) | 2.3 | 1.65 GB | Same merge in WanGP layout (prefix-stripped keys) | [![maximsobolev275](https://img.shields.io/badge/maximsobolev275-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/maximsobolev275/LTX2.3-DMD-Distill-Lora-Hybrids/resolve/main/ltx23_dmd%2Bd10_b45-47_s06_wgp.safetensors) |
| 10Eros v1.4 fro99-AVGRank104 (averaged merge) | 2.3 | 3.48 GB | Averaged multi-source LoRA merge for 10Eros v1.4 — verified by header: 5,172 tensors / 3,448 `lora_A`+`lora_B` pairs, per-layer dynamic rank (~104 avg), bf16 | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_checkpoints/resolve/main/10Eros%20v1.4%20fro99-AVGRank104%20-%20LTX2.3.safetensors) |
| 10Eros v1.4 Wan2GP fro99-AVGRank104 | 2.3 | 3.48 GB | Wan2GP-oriented build of the same averaged merge (4,302 tensors / 2,868 LoRA pairs — a reduced tensor set) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_checkpoints/resolve/main/10Eros%20v1.4%20Wan2GP%20fro99-AVGRank104%20-%20LTX2.3.safetensors) |
| DMD Distill 72energy | 2.3 | 1.73 GB | DMD few-step distillation (72energy build) | [![EllaPriest45](https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/EllaPriest45/LTX2.3_base/resolve/main/DMD%20Distill%2072energy%20-%20LTX2.3.safetensors) |

◦ **DMD+Distill hybrids** — by [maximsobolev275](https://huggingface.co/maximsobolev275). The DMD LoRA gives fast movement but burns colour and contrast; the official Distill v1.0 gives clean colour but sluggish motion. These hybrids take **DMD for the movement** (early blocks) and replace the end blocks with **Distill v1.0 at 0.6 strength**. Use **4–8 steps, CFG 1.0, LoRA strength 1.0** (or 0.8–0.9 for the heavier blends); the audio layers are kept from DMD. The block-range variants trade off: `b45-46` = maximum movement, `b45-47` = maximum movement plus a colour-burn fix on the final blocks, `b35-47` = balanced, `b25-47` = cleanest colours. The three key layouts are `lora_unet_*` (ComfyUI / Kohya), prefix-stripped (WanGP), and `diffusion_model.*` (diffusers PEFT).

<a id="lora-id-lora"></a>

### ▣ ID-LoRA (Identity-Driven In-Context LoRA)

**ID-LoRA** is a method that enables identity-preserving audio-video generation in a single model. It jointly generates a subject's appearance and voice, letting a text prompt, a reference image, and a short audio clip govern both modalities together. Built on top of LTX-2.3 (22B), it is the **first method to personalize visual appearance and voice within a single generative pass**.

Unlike cascaded pipelines that treat audio and video separately, ID-LoRA operates in a **unified latent space** where a single text prompt can simultaneously dictate the scene's visual content, environmental acoustics, and speaking style—while preserving the subject's vocal identity and visual likeness.

**Key Features:**
- Text prompt controls the scene and content
- Reference image preserves the subject's visual likeness
- Short audio clip preserves the subject's vocal identity
- Single unified generation pass for both appearance and voice

**Available LoRAs for LTX-2.3:**

| LoRA | LoRA Rank | Size | Description | Download |
| :--- | :---: | :---: | :--- | :--- |
| ID-LoRA-TalkVid-3K | 128 | 1.16 GB | Identity + voice (TalkVid) | [![AviadDahan](https://img.shields.io/badge/AviadDahan-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AviadDahan/LTX-2.3-ID-LoRA-TalkVid-3K) ┊ [![Comfy-Org](https://img.shields.io/badge/Comfy--Org-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Comfy-Org/ltx-2.3/resolve/main/split_files/loras/ltx-2.3-id-lora-talkvid-3k.safetensors) |
| ID-LoRA-CelebVHQ-3K | 128 | 1.16 GB | Identity + voice (CelebVHQ) | [![AviadDahan](https://img.shields.io/badge/AviadDahan-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/AviadDahan/LTX-2.3-ID-LoRA-CelebVHQ-3K) ┊ [![Comfy-Org](https://img.shields.io/badge/Comfy--Org-lightgrey?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/Comfy-Org/ltx-2.3/resolve/main/split_files/loras/ltx-2.3-id-lora-celebvhq-3k.safetensors) |

**Resources:**
- [Project Page](https://id-lora.github.io/) | [GitHub](https://github.com/ID-LoRA/ID-LoRA) | [Paper (arXiv: 2603.10256)](https://arxiv.org/abs/2603.10256)

<p id="nodes" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ ComfyUI Nodes

### ▣ Custom Node Collections

* [10S-Comfy-nodes](https://github.com/TenStrip/10S-Comfy-nodes) by TenStrip - Custom ComfyUI nodes for improving motion quality when working with LTX 2.3's combined audio/video latent pipeline. Includes Latent Cross Fade Auto Concat, Audio Latent Stretch, Latent Motion Sharpener, Latent Temporal Upsampler, Latent Motion Retime, and Latent Temporal Inpainter for clean 30fps output from 24fps sampled models.

* [Deno Custom Nodes](https://github.com/Deno2026/comfyui-deno-custom-nodes) by Deno2026 - Practical ComfyUI custom nodes focused on fast real-world workflow improvements including (Deno) Resize Box, Multi Image Loader, LTX Sequencer, LTX Model Loader, Easy Model Download Helper, LTX Multi LoRA Loader, and LTX Prompt Guide.

* [PromptRelay](https://github.com/kijai/ComfyUI-PromptRelay) by kijai - Enables consistent multilingual lip-sync while maintaining voice consistency across languages. Distributes video latent frames across segments with smart prompt node supporting inline and block syntax styles.

* [WhatDreamsCost ComfyUI](https://github.com/WhatDreamsCost/WhatDreamsCost-ComfyUI) by WhatDreamsCost - LTX Director 2.0 plus a variety of custom ComfyUI nodes and workflows for creating AI-generated video content including Multi Image Loader, LTX Sequencer, LTX Keyframer, Speech Length Calculator, Load Video UI, and Load Audio UI. 1.7k+ stars.

* [ComfyUI-Sapiens2](https://github.com/kijai/ComfyUI-Sapiens2) by kijai - ComfyUI nodes for Sapiens2 computer vision models from Facebook Research. Supports pose estimation, body-part segmentation, surface normal estimation, and pointmap estimation with model variants from 400M to 5B parameters.

* [ComfyUI-OrbitX2V](https://github.com/OrientLuna/ComfyUI-OrbitX2V) by OrientLuna - ComfyUI nodes for the OrbitX2V low-VRAM inference engine (quantized DiT loaders, block streaming, sparse attention, fast VAE decode). Required to load the [MiniMini-LTX2.5-22B](#checkpoints) Mixed-W6W4 + SVDQuant weights and MiniMini-H3 NVFP4 models; engine: [OrbitX2V](https://github.com/OrientLuna/OrbitX2V).


<p id="training" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓ LoRA Training

For training **LTX LoRAs**, the community uses a variety of official scripts, community-developed forks, and cloud-based platforms.

### Primary Local Training Tools

* **Official LTX-2 Trainer:** This is the standard Python-based package for training LoRAs, full fine-tuning, and In-Context (IC) LoRAs. It is designed for Linux and requires CUDA and Triton.
    * **Link:** [Official LTX-2 Trainer Repository](https://github.com/Lightricks/LTX-2/tree/main/packages/ltx-trainer)
* **Musubi-Tuner (AkaneTendo25 Fork):** Widely considered the **fastest and most efficient** local trainer for LTX-2 and 2.3. It features significantly smaller cache sizes (up to 12x smaller than AI Toolkit) and better iteration speeds, reaching up to **2 iterations per second on an RTX 5090**.
    * **Link:** [AkaneTendo25 Musubi-Tuner Fork](https://github.com/AkaneTendo25/musubi-tuner)
* **AI Toolkit (by Ostris):** A popular third-party tool that supports LTX-2 character and image-to-video LoRAs. While beginner-friendly, some users reported issues with audio training on the main branch.
    * **Link:** [Official AI Toolkit Repository](https://github.com/ostris/ai-toolkit)
* **AI Toolkit: BIG-DADDY-VERSION (ArtDesignAwesome Fork):** This specific fork was created to **fix broken audio and voice training** in the original AI Toolkit. It is optimized for hardware like the RTX 5090.
    * **Link:** [ArtDesignAwesome AI Toolkit Fork](https://github.com/ArtDesignAwesome/ai-toolkit_BIG-DADDY-VERSION)
* **rs-nodes (richservo):** A collection of nodes that includes a **full LTX Lora trainer directly within ComfyUI**. It is designed to be memory-efficient, allowing training on cards with as little as **11GB-12GB of VRAM** by using ComfyUI's native weight loaders.
    * **Link:** [rs-nodes ComfyUI Trainer](https://github.com/richservo/rs-nodes)
* **SimpleTuner:** A highly optimized trainer for Linux that supports LTX-2 and is noted for its ability to handle larger datasets on limited VRAM via block swapping.
    * **Link:** [SimpleTuner Repository](https://github.com/bghira/SimpleTuner)

<a id="training-cloud"></a>

### Cloud Training Platforms

* **Fal.ai:** Provides a dedicated cloud trainer for custom styles and effects, though it is primarily limited to image-based training datasets.
    * **Link:** [Fal.ai LTX2 Video Trainer](https://fal.ai/models/fal-ai/ltx2-video-trainer)
* **RunComfy:** A cloud service that offers a pre-configured AI Toolkit setup specifically for LTX-2 training.
    * **Link:** [RunComfy LTX-2 Training](https://www.runcomfy.com/trainer/ai-toolkit/ltx-2-lora-training)

<a id="training-dataset"></a>

### Essential Dataset & Captioning Tools

* **Taz's Ultimate Captioning Tool:** A Hugging Face space frequently used by the community to generate the **long, detailed, cinematographic prompts** (around 200 words) that LTX-2 requires for high-quality training.
    * **Link:** [LoRA Caption Assistant (Hugging Face)](https://huggingface.co/spaces/comfyuiman/loracaptionertaz_v2)
* **AI Video Clipper & LoRA Captioner:** A modular pipeline designed to automate local dataset creation using WhisperX and Qwen2-VL, including support for RTX 5090 Blackwell cards.
    * **Link:** [AI Video Clipper & LoRA Captioner](https://github.com/cyberbol/AI-Video-Clipper-LoRA)

<a id="training-requirements"></a>

### Training Requirements Summary

* **Dataset:** Videos should typically be cut to **121 frames** (exactly 4.84 seconds) to align with the model's architectural "8n+1" rule.
* **Hardware:** While 16GB VRAM is possible with extreme offloading in tools like **rs-nodes**, **24GB is the practical minimum** for quantized training. For best results and speed, **48GB to 80GB (H100 or RTX 6000)** is preferred.
* **Precision:** It is now officially recommended to train on the **full BF16 model** for LTX 2.3 rather than FP8 for superior quality.


<p id="wf" align="center">◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆◇◆</p>

## ▓  Workflow & Technical Notes

### ❖ RuneXX

**[RuneXX](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows) LTX-2.3 / 2.5 Workflows:**

> **Note:** per the author, these workflows target LTX-2.3 models but are largely backwards-compatible — most work as-is with LTX-2.5 models swapped in ("Most all should work").

* [I2V T2V Basic](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/LTX-2.3_-_I2V_T2V_Basic.json)
* [I2V T2V Basic GGUF](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/LTX-2.3_-_I2V_T2V_Basic_GGUF.json)
* [I2V T2V Basic for checkpoint models](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/LTX-2.3_-_I2V_T2V_Basic_for_checkpoint_models.json)
* [I2V T2V Dev Full-Steps](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/LTX-2.3_-_I2V_T2V_Dev_Full-Steps.json)
* [I2V T2V Simple Single Pass](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/LTX-2.3_-_I2V_T2V_Simple_single_pass.json)
* [T2V Basic](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/LTX-2.3_-_T2V_Basic.json)
* [T2V Simple Single Pass](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/LTX-2.3_-_T2V_Simple_single_pass.json)

**Movie-Maker:**

* [I2V Short-Story PromptRelay-Timeline multi-image multi-sequence](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/LTX-2.3_-_I2V_Short-Story_PromptRelay-Timeline_multi-image_multi-sequence.json)
* [I2V Short-Story PromptRelay multi-image multi-sequence](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/LTX-2.3_-_I2V_Short-Story_PromptRelay_multi-image_multi-sequence.json)
* [I2V T2V Short-Story PromptRelay-Timeline multi-sequence](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/LTX-2.3_-_I2V_T2V_Short-Story_PromptRelay-Timeline_multi-sequence.json)
* [I2V T2V Short-Story PromptRelay multi-sequence](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/LTX-2.3_-_I2V_T2V_Short-Story_PromptRelay_multi-sequence.json)

*Prompt-Relay-Custom-Audio:*
* [I2V Short-Story PromptRelay-Timeline multi-image custom audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/Prompt-Relay-Custom-Audio/LTX-2.3_-_I2V_Short-Story_PromptRelay-Timeline_multi-image_custom_audio.json)
* [I2V Short-Story PromptRelay multi-image custom audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/Prompt-Relay-Custom-Audio/LTX-2.3_-_I2V_Short-Story_PromptRelay_multi-image_custom_audio.json)
* [I2V T2V Short-Story PromptRelay-Timeline custom audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/Prompt-Relay-Custom-Audio/LTX-2.3_-_I2V_T2V_Short-Story_PromptRelay-Timeline_custom_audio.json)
* [I2V T2V Short-Story PromptRelay-Timeline custom audio latent-guider](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/Prompt-Relay-Custom-Audio/LTX-2.3_-_I2V_T2V_Short-Story_PromptRelay-Timeline_custom_audio_latent-guider.json)

*Prompt-Relay-Dev-Model:*
* [I2V T2V Short-Story PromptRelay-Timeline multi-sequence Dev model](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Movie-Maker/Prompt-Relay-Dev-Model/LTX-2.3_-_I2V_T2V_Short-Story_PromptRelay-Timeline_multi-sequence_Dev-model.json)

**Multi-ref-character-sheet:**

* [I2V Multi-subject Reference Licon-MSR V1-lora (older version)](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/Older-Version/LTX-2.3_-_I2V_multi-subject-reference_Licon-MSR-V1-lora_older_version.json)
* [I2V Multi-subject Reference Licon-MSR V2 LTX-Ingredients OmniNTF Experimental](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/LTX-2.3_-_I2V_multi-subject-reference_Licon-MSR-V2-lora-combo_Experimental.json)
* [I2V Multi-subject Reference Licon-MSR V2-lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/LTX-2.3_-_I2V_multi-subject-reference_Licon-MSR-V2-lora.json)
* [T2V/R2V Character Sheet Best-Face-ID LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/LTX-2.3_-_T2V_R2V_character-sheet_Best-Face-ID-Lora.json)
* [T2V/R2V Face-ref + audio-ref Best-Face-ID LoRA + ID-LoRA audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/LTX-2.3_-_T2V_R2V_face-ref-audio-ref_Best-Face-ID-Lora-ID-Lora_audio.json)
* [T2V/R2V Face-ref + custom audio Best-Face-ID LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/LTX-2.3_-_T2V_R2V_face-ref-custom-audio_Best-Face-ID-Lora.json)
* [T2V/R2V Face-ref image only Best-Face-ID LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/LTX-2.3_-_T2V_R2V_face-ref-image_Best-Face-ID-Lora.json)

**Helper-wf:**

* [Flux-Klein Character Sheet from ref image](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/Helper-wf/Flux_Klein_-_Character_Sheet_from_ref_image.json)
* [Ideogram Reference Sheet for Ingredients LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/Helper-wf/Ideogram_-_Reference_Sheet_for_Ingredients_lora.json)
* [Krea-2 Character Sheet from prompt (4panel lora)](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/Helper-wf/Krea-2_-_Character-Sheet_from_prompt_4panel-lora.json)
* [Krea-2 Character Sheet from ref image (4panel lora)](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/Helper-wf/Krea-2_-_Character-Sheet_from_ref_image_4panel-lora.json)
* [Qwen-Image Character Sheet from ref image ZIT refiner](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Multi-ref-character-sheet/Helper-wf/Qwen_Image_-_Character_Sheet_from_ref_image_ZIT_refiner.json)

**Talking-Avatar-TTS:**

* [I2V T2V Talking Avatar (Qwen-TTS)](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Talking-Avatar-TTS/LTX-2.3_-_I2V_T2V_Talking_Avatar_(voice_clone_with_Qwen-TTS).json)
* [I2V T2V Talking Avatar (Fish-Audio-Pro)](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Talking-Avatar-TTS/LTX-2.3_-_I2V_T2V_Talking_Avatar_(voice_clone_with_Fish-Audio-Pro).json)
* [I2V T2V Talking Avatar (OmniVoice-TTS)](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Talking-Avatar-TTS/LTX-2.3_-_I2V_T2V_Talking_Avatar_(voice_clone_with_OmniVoice-TTS).json)

**Video-2-Video:**

*Just-Talk — add voice to silent video:*
* [V2V Just Talk Prompt Lip-synced Voice](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Just-Talk_add_voice_to_silent_video/LTX-2.3_-_V2V_Just_Talk_prompt_lip-synced-voice_to_any_video.json)
* [V2V Just Talk Prompt Lipsynced Voice Sam3](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Just-Talk_add_voice_to_silent_video/LTX-2.3_-_V2V_Just_Talk_prompt_lipsynced-voice_to_any_video_Sam3.json)
* [V2V Just Talk Custom Audio Lip-synced To Any Video](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Just-Talk_add_voice_to_silent_video/LTX-2.3_-_V2V_Just_Talk_custom_audio_lip-synced_to_any_video.json)
* [V2V Just Talk Dub Any Silent Video Multilanguage](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Just-Talk_add_voice_to_silent_video/LTX-2.3_-_V2V_Just_Talk_dub_any_silent_video_multilanguage.json)

*Extend-Any-Video:*
* [V2V Extend Any Video](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Extend-Any-Video/LTX-2.3_-_V2V_Extend_Any_Video.json)
* [V2V Extend Any Video Multi-Extend Long Video](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Extend-Any-Video/LTX-2.3_-_V2V_Extend_Any_Video_Multi-Extend_long_video.json)
* [V2V Extend Any Video towards Last-Frame-image](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Extend-Any-Video/LTX-2.3_-_V2V_Extend_Any_Video_towards_Last-Frame-image.json)

*Inpaint:*
* [V2V Inpainting Inpaint-T2V-lora Sam3-Masking](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Inpaint/LTX-2.3_-_V2V_inpainting_Inpaint-T2V-lora_Sam3-Masking.json)
* [V2V Inpainting Inpaint-T2V-lora Sam2-Point-Masking](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Inpaint/LTX-2.3_-_V2V_inpainting_Inpaint-T2V-lora_Sam2-Point-Masking.json)

*Shot-to-Shot-Transition:*
* [V2V Shot-to-Shot Transition Systms-FLW-lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Shot-to-Shot-Transition/LTX-2.3_-_V2V_shot-to-shot-transition_Systms-FLW-lora.json)
* [V2V Shot-to-Shot Transition MergeGreen IC-Lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Shot-to-Shot-Transition/LTX-2.3_-_V2V_shot-to-shot-transition_MergeGreen-IC-Lora.json)
* [V2V Shot-to-Shot Transition Re-Take Inpaint](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/Shot-to-Shot-Transition/LTX-2.3_-_V2V_shot-to-shot-transition_Re-Take_inpaint.json)

*Other:*
* [V2V Remove Watermark Subtitles ICEdit-Insight-lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_remove_watermark_subtitles_ICEdit-Insight-lora.json)
* [V2V Expand Any Video IC-Lora-Outpaint](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_Expand_Any_Video_IC-Lora-Outpaint.json)
* [V2V Foley Add Sound To Any Video (Foley-Lora)](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_Foley_Add_Sound_To_Any_Video_Foley-Lora.json)
* [V2V ReTake recreate any section of any video](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_ReTake_recreate_any_section_of_any_video.json)
* [V2V Video-Edit remove add replace restyle EditAnything-Lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_Video-Edit_remove_add_replace_restyle_EditAnything-Lora.json)
* [V2V High Dynamic Range IC-HDR-lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_high_dynamic_range_IC-HDR-lora.json)
* [V2V Just-Dub-It Multilanguage Dubbing IC-Lora-LipDub](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_Just-Dub-It_multilanguage_dubbing_IC-Lora-LipDub.json)
* [V2V Change Viewpoint Angle CrossView-Lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_Change_viewpoint_angle_CrossView-Lora.json)
* [V2V Upscale Any Video Pixel-Spatial-Lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_Upscale-Any-Video-Pixel-Spatial-Lora.json)
* [V2V Mass Remove People Clean-Plate-Lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Video-2-Video/LTX-2.3_-_V2V_mass_remove_people_Clean-Plate-Lora.json)

**Music-Video-Creator:**
* [I2V T2V Music-Video multi-scene full render](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/LTX-2.3_-_I2V_T2V_Music-Video_multi-scene_full_render.json)
* [I2V T2V Music-Video multi-scene save per segment](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/LTX-2.3_-_I2V_T2V_Music-Video_multi-scene_save_per_segment.json)
* [I2V T2V Music-Video Prompt-Relay multi-scene save per segment](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/LTX-2.3_-_I2V_T2V_Music-Video_Prompt-Relay_multi-scene_save_per_segment.json)
  * **Helper-Workflows:**
    * [AceStep-XL create music from a prompt](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/Helper-Workflows/AceStep-XL_create_music_from_a_prompt.json)
    * [Flux-Klein transform firstframe](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/Helper-Workflows/Flux-Klein_transform_firstframe.json)
    * [Qwen-Image transform firstframe next scene or different angle LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/Helper-Workflows/Qwen-Image_transform_firstframe_next_scene_or_different_angle_lora.json)
    * [Video merge combine with interpolate upscale](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/Helper-Workflows/Video_merge_combine_with_interpolate_upscale.json)

**Others:**
* [I2V T2V Basic custom audio with Gemma-API example](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Others/LTX-2.3_-_I2V_T2V_Basic_custom_audio_with_Gemma-API_example.json)

**Custom-Audio:**

* [I2V T2V Basic ID-Lora Reference Audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Custom-Audio/LTX-2.3_-_I2V_T2V_Basic_ID-Lora_reference_audio.json) 
* [I2V T2V Dev Custom Audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Custom-Audio/LTX-2.3_-_I2V_T2V_Dev_Custom_Audio.json) 
* [I2V T2V Basic Custom Audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Custom-Audio/LTX-2.3_-_I2V_T2V_Basic_Custom_Audio.json) 

**First-Last-Frame:**
* [First-Last-Frame Workflows](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/tree/main/First-Last-Frame)
* [FLF2V First Last Frame](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/First-Last-Frame/LTX-2.3_-_FLF2V_First-Last-Frame.json)
* [FLF2V First Last Frame Custom Audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/First-Last-Frame/LTX-2.3_-_FLF2V_First-Last-Frame_custom_audio.json)
* [FLF2V First Last Frame Transition LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/First-Last-Frame/LTX-2.3_-_FLF2V_First-Last-Frame_transition_lora.json)
* [FML2V First Middle Last Frame Guider](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/First-Last-Frame/LTX-2.3_-_FML2V_First_Middle_Last_Frame_guider.json)
* [FML2V First Middle Last Frame Guider Custom Audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/First-Last-Frame/LTX-2.3_-_FML2V_First_Middle_Last_Frame_guider_custom_audio.json)

**Long-Video-Experimental:**

* [I2V T2V Long Video Custom Audio Loop](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Long-Video-Experimental/LTX-2.3_-_I2V_T2V_Long_Video_Custom_Audio_Loop.json)
* [I2V T2V Long Video Custom Audio](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Long-Video-Experimental/LTX-2.3_-_I2V_T2V_Long_Video_Custom_Audio.json)
* [I2V T2V Long Video Custom Audio singlepass loop](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Long-Video-Experimental/LTX-2.3_-_I2V_T2V_Long_Video_Custom_Audio_singlepass_loop.json)

**3-Pass-Experimental:**

* [I2V T2V Experimental 3-pass 1.5x Upscaler](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/3-Pass-Experimental/LTX-2.3_-_I2V_T2V_Experimental_3-Pass.json)
* [I2V T2V DEV Experimental 3-Pass](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/3-Pass-Experimental/LTX-2.3_-_I2V_T2V_DEV_Experimental_3-Pass.json)

**Control-reference:**

* [I2V TV2V Transfer Camera Movements IC-Cameraman LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Control-reference/LTX-2.3_-_IV2V_TV2V_transfer_camera_movements_IC-Cameraman_lora.json)
* [I2V TV2V Transfer Body Movements IC-Union-Control-lora DWPose](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Control-reference/LTX-2.3_-_IV2V_TV2V_transfer_body_movements_IC-Union-Control-lora_DWPose.json)
* [I2V TV2V Transfer Body Movements IC-Union-Control-lora SDPose](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Control-reference/LTX-2.3_-_IV2V_TV2V_transfer_body_movements_IC-Union-Control-lora_SDPose.json)
* [I2V TV2V Transfer Body Movements IC-RealisDance-lora](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Control-reference/LTX-2.3_-_IV2V_TV2V_transfer_body_movements_IC-RealisDance-lora.json)


**Helper-Workflows:**

* [AceStep-XL Create Music From a Prompt](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/Helper-Workflows/AceStep-XL_create_music_from_a_prompt.json)
* [Flux-Klein Transform Firstframe](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/Helper-Workflows/Flux-Klein_transform_firstframe.json)
* [Qwen-Image Transform Firstframe Next Scene or Different Angle LoRA](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Music-Video-Creator/Helper-Workflows/Qwen-Image_transform_firstframe_next_scene_or_different_angle_lora.json)

**Other-examples:**

* [I2V T2V Basic Custom Audio with Gemma-API](https://huggingface.co/RuneXX/LTX-2.3-2.5-Workflows/resolve/main/Others/LTX-2.3_-_I2V_T2V_Basic_custom_audio_with_Gemma-API_example.json)

<details>
  <summary>RuneXX LTX-2 Workflows old pre_feb2026</summary>
* [First Last Frame (guide node)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20First%20Last%20Frame%20(guide%20node).json)
* [First Last Frame (in-place node)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20First%20Last%20Frame%20(in-place%20node).json)
* [First Middle Last Frame (guide node)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20First%20Middle%20Last%20Frame%20(guide%20node).json)
* [I2V Basic (GGUF)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20Basic%20(GGUF).json)
* [I2V Basic](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20Basic.json)
* [I2V IC-Control (pose)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20IC-Control%20(pose).json)
* [I2V Simple First Middle Last Frame (1-pass K-Sampler)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20Simple%20First%20Middle%20Last%20Frame%20(1-pass%20K-Sampler).json)
* [I2V Talking Avatar (voice clone Qwen-TTS)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20Talking%20Avatar%20(voice%20clone%20Qwen-TTS).json)
* [I2V and T2V (beta test sampler previews)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20and%20T2V%20(beta%20test%20sampler%20previews).json)
* [I2V and T2V Basic (Custom Audio)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20and%20T2V%20Basic%20(Custom%20Audio).json)
* [I2V and T2V IC-Control (All-In-One Pose Canny Depth)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20and%20T2V%20IC-Control%20(All-In-One%20Pose%20Canny%20Depth).json)
* [I2V and T2V Simple (1-pass K-Sampler)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20and%20T2V%20Simple%20(1-pass%20K-Sampler).json)
* [I2V and T2V Simple (1-pass)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20I2V%20and%20T2V%20Simple%20(1-pass).json)
* [T2V Basic (GGUF)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20T2V%20Basic%20(GGUF).json)
* [T2V Basic (low vram)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20T2V%20Basic%20(low%20vram).json)
* [T2V Basic](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20T2V%20Basic.json)
* [V2A Foley (add sound to any video)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20V2A%20Foley%20(add%20sound%20to%20any%20video).json)
* [V2V (extend any video)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20V2V%20(extend%20any%20video).json)
* [V2V Head Swap Experimental (BFS lora)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20V2V%20Head%20Swap%20Experimental%20(BFS%20lora).json)
* [V2V Just Dub It (experimental)(translate speech auto dubbing)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20V2V%20Just%20Dub%20It%20(experimental)(translate%20speech%20auto%20dubbing).json)
* [V2V Just Dub It (with voice clone)(auto dubbing translation)(experimental)](https://huggingface.co/RuneXX/LTX-2-Workflows/resolve/main/older_comfy_pre_feb2026/LTX-2%20-%20V2V%20Just%20Dub%20It%20(with%20voice%20clone)(auto%20dubbing%20translation)(experimental).json)
</details>

<p align="center">═══●═══●═══●═══●═══●═══●═══●═══●═══</p>

### ❖ SOLRICKS

**[SOLRICKS](https://huggingface.co/SOLRICKS/LTX-2-5-ComfyUI-Workflows) LTX-2.5 ComfyUI Workflows:**

T2V + I2V with audio support, controlled from a simplified main node (switch T2V/I2V, custom audio, duration, resolution, FPS, seed, prompt enhancement). Uses a two-stage generation-and-refinement setup for higher quality. The repo also bundles the two IC-LoRAs used (`ltx-2.3-22b-ic-lora-ingredients-0.9` and `union-control-ref0.5`).

* [LTX-2.5 T2V I2V Audio — Dev](https://huggingface.co/SOLRICKS/LTX-2-5-ComfyUI-Workflows/resolve/main/LTX-2.5_T2V_I2V_Audio-Dev.json)
* [LTX-2.5 T2V I2V Audio — V2](https://huggingface.co/SOLRICKS/LTX-2-5-ComfyUI-Workflows/resolve/main/LTX-2.5_T2V_I2V_Audio-V2.json)
* [LTX-2.5 Audio IC-LoRA](https://huggingface.co/SOLRICKS/LTX-2-5-ComfyUI-Workflows/resolve/main/LTX-2.5-Audio-IC-LoRA.json)
* [LTX-2.5 ICLoRA Ingredients Two Stage V2](https://huggingface.co/SOLRICKS/LTX-2-5-ComfyUI-Workflows/resolve/main/LTX-2.5-ICLoRA-Ingredients-Two-Stage-V2.json)
* [LTX-2.5 ReTake Green Screen Composite V2](https://huggingface.co/SOLRICKS/LTX-2-5-ComfyUI-Workflows/resolve/main/LTX-2.5-ReTake-Green-Screen-Composite-V2.json)
* [LTX-2.5 V2V Upscaler](https://huggingface.co/SOLRICKS/LTX-2-5-ComfyUI-Workflows/resolve/main/LTX-2.5-V2V-Upscaler.json)

<a id="wf-embriotapir"></a>

### ❖ embriotapir

**[embriotapir](https://huggingface.co/embriotapir/LTX-2.5-MSR-DualStage-Workflow) LTX-2.5 MSR Dual-Stage Workflow:**

Tidied-up ComfyUI workflow for **LTX-2.5 Multi-Subject Reference (MSR)** video generation — up to 5 reference images blended via learned MSR slot embeddings — with an optional toggleable **2x latent-upscale + low-noise refinement** second stage (one-click bypass via rgthree Fast Groups Bypasser). Shared Set/Get nodes keep prompts/FPS/duration in sync across both stages.

Requires: [ComfyUI-LTX2.5-MSR](https://github.com/liconstudio/ComfyUI-LTX2.5-MSR), [ComfyUI-PromptRelay](https://github.com/kijai/ComfyUI-PromptRelay), [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes), [rgthree-comfy](https://github.com/rgthree/rgthree-comfy), [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite).

* [LTX2.5 MSR — CLEAN](https://huggingface.co/embriotapir/LTX-2.5-MSR-DualStage-Workflow/resolve/main/LTX2.5-MSR%20-%20CLEAN.json)

**[LTX-2.5 Dance Motion Transfer (Pose)](https://huggingface.co/embriotapir/LTX-2.5-Dance-Motion-Transfer-Pose-ComfyUI)** - workflow-only repo. Copies the body motion of a reference dance video onto the person in a single image, using the LTX-2.5 distilled model with the [Union Control IC-LoRA](#lora-special) and DWPose. A single output-resolution node drives aspect ratio and megapixels, the reference clip is loaded with frame controls (use 8n+1 frames), the first frame is locked to the dancer image, and stage-2 sigma presets are selectable from a dropdown. Tested on ComfyUI 0.42.0 / RTX 3090 24 GB at 33 frames, 9:16, 0.3 MP.

* [LTX-2.5_Dance_Motion_Transfer_Pose.json](https://huggingface.co/embriotapir/LTX-2.5-Dance-Motion-Transfer-Pose-ComfyUI/resolve/main/LTX-2.5_Dance_Motion_Transfer_Pose.json)

<a id="wf-lightricks"></a>

### ❖ Lightricks

**[LTX-2.3](https://github.com/Lightricks/ComfyUI-LTXVideo/tree/master/example_workflows/2.3)**:
* [ICLoRA Motion Track Control](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.3/LTX-2.3_ICLoRA_Motion_Track_Distilled.json)
* [Union Control](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.3/LTX-2.3_ICLoRA_Union_Control_Distilled.json)
* [Single Stage](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.3/LTX-2.3_T2V_I2V_Single_Stage_Distilled_Full.json)
* [Two Stage](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.3/LTX-2.3_T2V_I2V_Two_Stage_Distilled.json)

**[LTX-2](https://github.com/Lightricks/ComfyUI-LTXVideo/tree/master/example_workflows/2.0)**:
* [Text to Video Full](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.0/LTX-2_T2V_Full_wLora.json)
* [Text to Video Distilled](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.0/LTX-2_T2V_Distilled_wLora.json)
* [Image to Video Full](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.0/LTX-2_I2V_Full_wLora.json)
* [Image to Video Distilled](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.0/LTX-2_I2V_Distilled_wLora.json)
* [ICLoRA](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.0/LTX-2_ICLoRA_All_Distilled.json)
* [Video to Video Detailer](https://raw.githubusercontent.com/Lightricks/ComfyUI-LTXVideo/refs/heads/master/example_workflows/2.0/LTX-2_V2V_Detailer.json)

**[LTX-2.5 Layout-to-Render](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render)**:
* [Two Stage Distilled](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render/resolve/main/LTX-2.5_ICLoRA_Layout_To_Render_Two_Stage_Distilled.json) - companion workflow for the [Layout-to-Render IC-LoRA](#lora-special)

<a id="wf-chriscoletech"></a>

### ❖ ChrisColeTech

Example workflows bundled with the ChrisColeTech Uncensored Turbo merges — [LTX-2.5 v1.1](#finetune-chriscoletech-25) and [LTX-2.3 v1.4](#finetune-chriscoletech-23). The **2.5 v1.1** set uses the `comfyui-gguf-loader` and `RTX Super Resolution` custom nodes, and the repo asks for a **nightly** `comfyui-gguf-loader` build.

**[LTX-2.5 Uncensored Turbo v1.1](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/tree/main/workflow_examples):**
* [I2V simple](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/workflow_examples/ltx25_i2v_simple.json)
* [T2V simple](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/workflow_examples/ltx25_t2v_simple.json)
* [Giga distilled](https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8/resolve/main/workflow_examples/giga_ltx25_distilled.json)

**[LTX-2.3 Uncensored Turbo v1.4](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/tree/main/workflow_examples):**
* [T2AV NSFW](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/workflow_examples/LTXV23_v1.4_T2AV_nsfw.json)
* [I2AV NSFW](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/workflow_examples/LTXV23_v1.4_I2AV_nsfw.json)
* [A2AV NSFW](https://huggingface.co/ChrisColeTech/LTX-2.3-uncensored-v1.4-FP8/resolve/main/workflow_examples/LTXV23_v1.4_A2AV_nsfw.json)

<a id="wf-vrgamedevgirl84"></a>

### ❖ vrgamedevgirl84

**[vrgamedevgirl84](https://huggingface.co/vrgamedevgirl84) LTX 2.3 Music Video Creator:**

* [Music Video Creator Workflow](https://huggingface.co/vrgamedevgirl84/LTX_2.3_Music_Video_Creator_ComfyUI)
  * Prompt Creator Workflow - Audio upload, beat detection, scene timing, lyrics analysis, style selection, prompt generation
  * Text-to-Video Workflow - LoRA integration, advanced prompt controls, Remake Mode, video stitching
  * Image-to-Video Workflow - Uses Z-Image Turbo and LTX 2.3
  * Requirements: ComfyUI, LTX 2.3 models, Z-Image Turbo model, FFmpeg, vrgamedevgirl custom nodes
  
### ❖ EllaPriest45

**[EllaPriest45](https://huggingface.co/EllaPriest45) LTX-2.3 / LTX-2.5 ComfyUI Workflows:**

> **Note:** the author's LTX assets are **split across sub-repos** (see [`EllaPriest45 (model mirror)`](#finetune-ellapriest45)). Workflows live in their own `LTX2.3_workflows` repo, and several `LTX2.5_actions` / `LTX2.5_base` weights ship with a matching workflow JSON alongside them.

**[`EllaPriest45/LTX2.3_workflows`](https://huggingface.co/EllaPriest45/LTX2.3_workflows)** — 155 ComfyUI workflow JSONs for LTX-2.3 (~0.7 GB total). A representative selection:

* [LTX 2.3 All-In-One](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/1.%20LTX%202.3%20All-In-One-1%20260606-1.json)
* [LTX 2.3 Replace Anyone in Video](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/1.%20LTX%202.3%20Replace%20Anyone%20in%20Video%20260523-4.json)
* [LTX 2.3 Camera Man](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/LTX%202.3%20Camera%20Man.json)
* [LTX 2.3 Head Swap V3](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/LTX%202.3%20Head%20Swap%20V3.json)
* [LTX 2.3 Day To Night V1](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/LTX%202.3%20Day%20To%20Night%20V1.json)
* [LTX 2.3 Edit Anything Distill V1](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/LTX%202.3%20Edit%20Anything%20Distill%20V1.json)
* [LTX 2.3 HDR IC LoRA WORKFLOW](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/LTX%202.3%20HDR%20IC%20LoRA%20WORKFLOW.json)
* [10Eros 10-SNodes I2V Basic v4](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/10Eros_10SNodes_I2VBasic_v4.json)
* [10Eros LikenessGuideHelper I2V v3.2](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/10Eros_10SNodes_LikenessGuideHelper_I2V_v3.2.json)
* [FFLF Seed Hunter Multiroll Workflow](https://huggingface.co/EllaPriest45/LTX2.3_workflows/resolve/main/FFLF%20Seed%20Hunter%20Multiroll%20Workflow%20-%20LTX2.3.json)

**Workflows bundled with `LTX2.5_actions` weights** (each sits next to its LoRA in the repo):

* [EditAnything v2.0 — LTX 2.5](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/EditAnything%20v2.0%20-%20LTX%202.5%20-%20remove%2C%20replace%2C%20add%2C%20restyle.json)
* [Alpha Gen — LTX2.5](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/Alpha%20Gen%20-%20LTX2.5%20-%20145frames%20max%2C1920x1080%20max%2C1str.json)
* [BFS Best Face Swap R64 — LTX2.5](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/BFS%20-%20Best%20Face%20Swap%20R64%20-%20LTX2.5.json)
* [ALittleMoreSharpness R32 — LTX2.5](https://huggingface.co/EllaPriest45/LTX2.5_actions/resolve/main/ALittleMoreSharpness%20R32%20-%20LTX2.5%20-%20Enhance%20this%20video%20with%20sharp%2Ccrisp%20details%20while%20preserving%20a%20natural%20photorealistic%20appearance.json)

**Workflows bundled with `LTX2.5_base`:**

* [Multiple Subject Reference — Image 1, 2, 3](https://huggingface.co/EllaPriest45/LTX2.5_base/resolve/main/Multiple%20Subject%20Reference%20LORA%20-%20LTX%202.5%20-%20Image%201%2CImage%202%2CImage%203.json)
* [Multiple Subject Reference — Subject 1, 2, 3](https://huggingface.co/EllaPriest45/LTX2.5_base/resolve/main/Multiple%20Subject%20Reference%20LORA%20-%20LTX%202.5%20-%20Subject%201%2C2%2C3.json)

<a id="wf-tenstrip"></a>

### ❖ TenStrip

**[TenStrip](https://huggingface.co/TenStrip) LTX-2.3 workflow packs** — from the author of the 10Eros merge family (see [`❖ 10Eros`](#finetune-10eros)). These workflows expect the **[10S-Comfy-nodes](https://github.com/TenStrip/10S-Comfy-nodes)** custom nodes, which are published on the ComfyUI registry / Manager — update them whenever a new workflow is uploaded. The author describes the pack as quality-first and time-costly: **expect 1–5 minute run times**.

**[`TenStrip/LTX2.3-10Eros_Workflows`](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows):**

* [I2V Basic (DMD V5)](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/10Eros_10SNodes_I2V_Basic_DMD_V5.json) — the workflow referenced by the 10Eros v1.3 model card and by the v1.5 fp8 card
* [I2V FaceID v2](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/10Eros_10SNodes_I2V_FaceID_v2.json) — Face-ID I2V implementation, from [Alissonerdx/LTX-Best-Face-ID](https://huggingface.co/Alissonerdx/LTX-Best-Face-ID)

**Legacy set** (`Old/`):

* [I2V v2](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/Old/10Eros_10SNodes_I2V_v2.json)
* [I2V v3 (TiledSampler)](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/Old/10Eros_10SNodes_I2V_v3_TiledSampler.json)
* [9-16 Vertical (TiledSampler)](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/Old/10Eros_10SNodes_9-16Vertical_TiledSampler.json)
* [InstantAction I2V](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/Old/10Eros_10SNodes_InstantAction_I2V.json)
* [LikenessGuideHelper I2V v3.2](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/Old/10Eros_10SNodes_LikenessGuideHelper_I2V_v3.2.json)
* [TripleSample I2V](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/Old/10Eros_10SNodes_TripleSample_I2V.json)
* [TripleSample — custom audio / music video](https://huggingface.co/TenStrip/LTX2.3-10Eros_Workflows/resolve/main/Old/10Eros_10SNodes_TripleSample_Custom-Audio-Music-Video.json)

**[`TenStrip/Workflows`](https://huggingface.co/TenStrip/Workflows)** — earlier, lighter setups:

* [10Eros i2v / v2v](https://huggingface.co/TenStrip/Workflows/resolve/main/10Eros_i2v.json) — SDE-heavy sampling with red nodes marking the adjustment points; often better with the split sampler removed and `euler_cfg` only
* [LTX2 simple i2v — LoRA stacking](https://huggingface.co/TenStrip/Workflows/resolve/main/10StripLTX2-i2v-Loras-simple.json) — res2s with lower distilled strength (rank-175 distilled LoRA at 0.75–0.9) and many stacked LoRAs
* [XLP Coyottes HyperLoRA](https://huggingface.co/TenStrip/Workflows/resolve/main/XLP_CoyottesWorkflow_HyperLora.json)

**Companion workflow shipped with a model** — the v1.5 fp8 build carries its own copy of the DMD V5 graph adapted to the fp8mixed weights:

* [I2V Basic DMD V5 — 1.5 fp8 variant](https://huggingface.co/LokkenJP/10EROS_1.5_fp8_exp_learned/resolve/main/workflows/10Eros_10SNodes_I2V_Basic_DMD_V5_1.5fp8.json)

◦ The DMD V5 graph expects the [TenStrip DMD LoRA](https://huggingface.co/TenStrip/LTX2.3_DMD_Lora) and the [Distilled LoRA v1.1 experiments](https://huggingface.co/TenStrip/LTX2.3_Distilled_Lora_1.1_Experiments) — for the fp8 transformer build the author points at [Kijai's split files](https://huggingface.co/Kijai/LTX2.3_comfy/tree/main) and notes the fp8mixed variant is preferable to plain fp8. The older FaceID workflow uses [cg-sigmas](https://github.com/chrisgoringe/cg-sigmas).

### ❖ CQdesign

**[CQdesign](https://huggingface.co/CQdesign) LTX-2.5 LoRA workflows:**

* [LTX2.5 — CQ Freeform Motion Transfer LoRA](https://huggingface.co/CQdesign/LTX-2.5-CQ-Freeform-Motion-Transfer-LoRAs/resolve/main/workflow/LTX2.5%20-%20CQ%20freeform%20motion%20transfer%20lora.json) — companion workflow for the freeform motion-transfer LoRA (see [`❖ Motion`](#lora-special)).

<a id="wf-ydudjsb"></a>

### ❖ Ydudjsb

**[Ydudjsb](https://huggingface.co/Ydudjsb) LTX-2.5 LoRA workflows:**

* [LTX2.5 - CQ Freeform Motion Transfer LoRA](https://huggingface.co/Ydudjsb/LTX-2.5-CQ-Freeform-Motion-Transfer-LoRAs/resolve/main/workflow/LTX2.5%20-%20CQ%20freeform%20motion%20transfer%20lora.json) - mirror of the CQdesign workflow, bundled with the mirror weights

<a id="wf-lvladikov"></a>

### ❖ lvladikov

**[LTX-2.5 Stage 1: 2-Step Distillation LoRA](https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA)** - four ComfyUI workflows for the [rank-64 step-distillation LoRA](#ckpt-distilled-lora) that cuts stage 1 from 8 steps to 2. Each graph also loads NVIDIA's one-step SoL-Refiner-LTX-2.3 and PrunaAI's pruned VAE decoder; the local and Comfy Cloud pairs differ only in where those models are loaded from. Trained at 576x320 / 320x576 stage-1 resolution, giving 1152x640 / 640x1152 after refining.

* [T2V - local](https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA/resolve/main/ltx25_stage1_2step_lora_t2v_local.json)
* [T2V - Comfy Cloud](https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA/resolve/main/ltx25_stage1_2step_lora_t2v_comfy_cloud.json)
* [I2V - local](https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA/resolve/main/ltx25_stage1_2step_lora_i2v_local.json)
* [I2V - Comfy Cloud](https://huggingface.co/lvladikov/LTX-2.5-Stage1-Distill-2step-LoRA/resolve/main/ltx25_stage1_2step_lora_i2v_comfy_cloud.json)

<a id="wf-bennydaball"></a>

### ❖ BennyDaBall

**[Hy-Nomas x LTX-2.5 Audio Workflows](https://huggingface.co/BennyDaBall/Hy-Nomas-x-LTX-2.5-Audio-Workflows)** - gives Tencent's audio-less **Hy-Nomas** 8B video world model a soundtrack with the stock LTX-2.5 distilled model, with **no training and no new weights**. The clip is padded to LTX's 8n+1 frame grid, encoded at half size with LTX's video VAE and then **frozen** (`LTXV Freeze Latent`, noise mask 0) so LTX can generate only the audio against the frozen video; the decoded audio is muxed onto the untouched full-resolution frames. MIT; the repo ships only workflows, example world/sound prompts and demo clips.

* [Add Audio to Any Video](https://huggingface.co/BennyDaBall/Hy-Nomas-x-LTX-2.5-Audio-Workflows/resolve/main/workflows/hynomas_x_ltx25_add_audio_to_video.json) - core ComfyUI nodes only; loads a Hy-Nomas world, a saved Drive or any clip, writes a sound prompt
* [Text to World with Audio](https://huggingface.co/BennyDaBall/Hy-Nomas-x-LTX-2.5-Audio-Workflows/resolve/main/workflows/hynomas_x_ltx25_text_to_world_with_audio.json) - writes a 2-segment Hy-Nomas world and scores it with LTX-2.5 in one run; needs the `Comfyui-HY-Nomas-T8` node pack

<a id="wf-orientluna"></a>

### ❖ OrientLuna

**[MiniMini-LTX2.5-22B](https://huggingface.co/OrientLuna/MiniMini-LTX2.5-22B)** — ComfyUI 2-stage workflow for the [Mixed-W6W4 + SVDQuant r=32 distilled LTX-2.5 DiT](#checkpoints). Runs on 16 GB cards (tested on an RTX 5060 Ti 16 GB): `768×448×49f` base latent, 8-step distilled Stage-2a, x2 spatial latent upscale to `1536×896` / 1024p, 3-step Stage-2b refine, tiled video VAE decode and audio VAE decode. Loads the DiT through `OrbitX2VLoadDiT` from [ComfyUI-OrbitX2V](https://github.com/OrientLuna/ComfyUI-OrbitX2V) (≥ 0.5.5) — not stock ComfyUI `Load Diffusion Model`. Companions: `gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` (mirrored in the repo), `ltx-2.5-video-vae-bf16`, `ltx-2.5-audio-vae-bf16`, `ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0`.

* [ComfyUI 16 GB 2-stage workflow](https://huggingface.co/OrientLuna/MiniMini-LTX2.5-22B/resolve/main/workflow_comfyui_16g_2stage.json) - `768×448` base → x2 1024p, 8-step Stage-2a + 3-step Stage-2b refine, `VAEDecodeTiled`

<a id="wf-comfyui"></a>

### ❖ ComfyUI

* [Text-to-video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/templates/video_ltx2_t2v.json)
* [Text-to-video Distilled (faster, 8 steps)](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/templates/video_ltx2_t2v_distilled.json)
* [Image-to-video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/templates/video_ltx2_i2v.json)
* [Image-to-video Distilled (faster, 8 steps)](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/templates/video_ltx2_i2v_distilled.json)
* [Depth control](https://github.com/Comfy-Org/workflow_templates/raw/refs/heads/main/templates/video_ltx2_depth_to_video.json)
* [Canny control](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/templates/video_ltx2_canny_to_video.json)
* [Pose control](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/templates/video_ltx2_pose_to_video.json)


<!-- MARKDOWN LINKS & IMAGES -->
[stars-shield]: https://img.shields.io/github/stars/wildminder/awesome-ltx2.svg?style=for-the-badge
[stars-url]: https://github.com/wildminder/awesome-ltx2/stargazers
[telegram-shield]: https://img.shields.io/badge/TokenDiff-26A5E4?style=for-the-badge&logo=telegram&logoColor=white
[telegram-url]: https://t.me/TokenDiff
[x-shield]: https://img.shields.io/badge/wildmindai-000000?style=for-the-badge&logo=x&logoColor=white
[x-url]: https://x.com/wildmindai

[gh-Abiray]: https://img.shields.io/badge/Abiray-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-joeygambino]: https://img.shields.io/badge/joeygambino-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Hoffm4nz]: https://img.shields.io/badge/Hoffm4nz-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-JanKanta]: https://img.shields.io/badge/JanKanta-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-EllaPriest45]: https://img.shields.io/badge/EllaPriest45-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Owen777]: https://img.shields.io/badge/Owen777-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-elismasilva]: https://img.shields.io/badge/elismasilva-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-junchaoh-cs]: https://img.shields.io/badge/junchaoh--cs-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-elix3r]: https://img.shields.io/badge/elix3r-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-JoaoZaokk]: https://img.shields.io/badge/JoaoZaokk-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-szwagros]: https://img.shields.io/badge/szwagros-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-OpenMOSS-Team]: https://img.shields.io/badge/OpenMOSS--Team-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-RhoCassiopeiae]: https://img.shields.io/badge/RhoCassiopeiae-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Stuubs]: https://img.shields.io/badge/Stuubs-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ApolloRaines]: https://img.shields.io/badge/ApolloRaines-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-colinb83]: https://img.shields.io/badge/colinb83-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[badge-int4mixedtensorwise]: https://img.shields.io/badge/int4mixedtensor-17a2b8?style=flat-square
[badge-int4]: https://img.shields.io/badge/INT4_Quality-17a2b8?style=flat-square

[badge-IQ1_M]: https://img.shields.io/badge/IQ1__M-e05d44?style=flat-square
[badge-IQ1_S]: https://img.shields.io/badge/IQ1__S-e05d44?style=flat-square
[badge-IQ2_M]: https://img.shields.io/badge/IQ2__M-e05d44?style=flat-square
[badge-IQ2_S]: https://img.shields.io/badge/IQ2__S-e05d44?style=flat-square
[badge-IQ2_XS]: https://img.shields.io/badge/IQ2__XS-e05d44?style=flat-square
[badge-IQ2_XXS]: https://img.shields.io/badge/IQ2__XXS-e05d44?style=flat-square
[badge-IQ3_M]: https://img.shields.io/badge/IQ3__M-fe7d37?style=flat-square
[badge-IQ3_S]: https://img.shields.io/badge/IQ3__S-fe7d37?style=flat-square
[badge-IQ3_XS]: https://img.shields.io/badge/IQ3__XS-fe7d37?style=flat-square
[badge-IQ3_XXS]: https://img.shields.io/badge/IQ3__XXS-fe7d37?style=flat-square
[badge-IQ4_NL]: https://img.shields.io/badge/IQ4__NL-dfb317?style=flat-square
[badge-IQ4_XS]: https://img.shields.io/badge/IQ4__XS-dfb317?style=flat-square
[gh-AX1Y2JP]: https://img.shields.io/badge/AX1Y2JP-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-AviadDahan]: https://img.shields.io/badge/AviadDahan-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Comfy--Org]: https://img.shields.io/badge/Comfy--Org-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DaSiWa]: https://img.shields.io/badge/DaSiWa-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DreamFast]: https://img.shields.io/badge/DreamFast-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-FusionCow]: https://img.shields.io/badge/FusionCow-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-fbjr]: https://img.shields.io/badge/fbjr-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Kijai]: https://img.shields.io/badge/Kijai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Levmar]: https://img.shields.io/badge/Levmar-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Lightricks]: https://img.shields.io/badge/Lightricks-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-mradermacher]: https://img.shields.io/badge/mradermacher-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-QuantStack]: https://img.shields.io/badge/QuantStack-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-SexGod1979]: https://img.shields.io/badge/SexGod1979-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Sikaworld1990]: https://img.shields.io/badge/Sikaworld1990-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-SOLRICKS]: https://img.shields.io/badge/SOLRICKS-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-SulphurAI]: https://img.shields.io/badge/Sulphur_2_base-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-TenStrip]: https://img.shields.io/badge/TenStrip-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-TheStageAI]: https://img.shields.io/badge/TheStageAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Unsloth]: https://img.shields.io/badge/Unsloth-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Winnougan]: https://img.shields.io/badge/Winnougan-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-drbaph]: https://img.shields.io/badge/drbaph-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-silveroxides]: https://img.shields.io/badge/silveroxides-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-vantagewithai]: https://img.shields.io/badge/vantagewithai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-rockerBOO]: https://img.shields.io/badge/rockerBOO-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-realrebelai]: https://img.shields.io/badge/realrebelai-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-vonkaiser]: https://img.shields.io/badge/vonkaiser-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-BennyDaBall]: https://img.shields.io/badge/BennyDaBall-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-tsolful]: https://img.shields.io/badge/tsolful-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-guillaume127]: https://img.shields.io/badge/guillaume127-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ChrisColeTech]: https://img.shields.io/badge/ChrisColeTech-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-pyros-vault]: https://img.shields.io/badge/pyros--vault-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ibyteohdear]: https://img.shields.io/badge/ibyteohdear-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DeepNeuralNerd]: https://img.shields.io/badge/DeepNeuralNerd-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DmitryDB]: https://img.shields.io/badge/DmitryDB-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-CornLogic]: https://img.shields.io/badge/CornLogic-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-LokkenJP]: https://img.shields.io/badge/LokkenJP-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-cicalooo]: https://img.shields.io/badge/cicalooo-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-milo01]: https://img.shields.io/badge/milo01-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-lvladikov]: https://img.shields.io/badge/lvladikov-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-OrientLuna]: https://img.shields.io/badge/OrientLuna-lightgrey?style=flat-square&logo=huggingface&logoColor=white

[badge-BF16]: https://img.shields.io/badge/BF16-0077cc?style=flat-square
[badge-F16]: https://img.shields.io/badge/F16-0077cc?style=flat-square
[badge-Q2_K]: https://img.shields.io/badge/Q2__K-e05d44?style=flat-square
[badge-Q2_K_S]: https://img.shields.io/badge/Q2__K__S-e05d44?style=flat-square
[badge-Q3_K_M]: https://img.shields.io/badge/Q3__K__M-fe7d37?style=flat-square
[badge-Q3_K_S]: https://img.shields.io/badge/Q3__K__S-fe7d37?style=flat-square
[badge-Q3_K_L]: https://img.shields.io/badge/Q3__K__L-fe7d37?style=flat-square
[badge-Q4_0]: https://img.shields.io/badge/Q4__0-dfb317?style=flat-square
[badge-Q4_1]: https://img.shields.io/badge/Q4__1-dfb317?style=flat-square
[badge-Q4_K_M]: https://img.shields.io/badge/Q4__K__M-dfb317?style=flat-square
[badge-Q4_K]: https://img.shields.io/badge/Q4__K-dfb317?style=flat-square
[badge-Q4_K_S]: https://img.shields.io/badge/Q4__K__S-dfb317?style=flat-square
[badge-Q4_KS]: https://img.shields.io/badge/Q4__K__S-dfb317?style=flat-square
[badge-Q5_0]: https://img.shields.io/badge/Q5__0-97c00f?style=flat-square
[badge-Q5_1]: https://img.shields.io/badge/Q5__1-97c00f?style=flat-square
[badge-Q5_K_M]: https://img.shields.io/badge/Q5__K__M-97c00f?style=flat-square
[badge-Q5_K_S]: https://img.shields.io/badge/Q5__K__S-97c00f?style=flat-square
[badge-Q6_K]: https://img.shields.io/badge/Q6__K-0077cc?style=flat-square
[badge-Q8_0]: https://img.shields.io/badge/Q8__0-28a745?style=flat-square
[badge-UD-Q2_K]: https://img.shields.io/badge/UD-Q2__K-e05d44?style=flat-square
[badge-UD-Q3_K_M]: https://img.shields.io/badge/UD-Q3__K__M-fe7d37?style=flat-square
[badge-UD-Q4_K_M]: https://img.shields.io/badge/UD-Q4__K__M-dfb317?style=flat-square
[badge-UD-Q4_K_S]: https://img.shields.io/badge/UD-Q4__K__S-dfb317?style=flat-square
[badge-UD-Q5_K_M]: https://img.shields.io/badge/UD-Q5__K__M-97c00f?style=flat-square
[badge-UD-Q2_K_XL]: https://img.shields.io/badge/UD-Q2__K__XL-e05d44?style=flat-square
[badge-UD-Q3_K_XL]: https://img.shields.io/badge/UD-Q3__K__XL-fe7d37?style=flat-square
[badge-UD-Q4_K_XL]: https://img.shields.io/badge/UD-Q4__K__XL-dfb317?style=flat-square
[badge-UD-Q5_K_XL]: https://img.shields.io/badge/UD-Q5__K__XL-97c00f?style=flat-square
[badge-UD-IQ1_M]: https://img.shields.io/badge/UD-IQ1__M-e05d44&style=flat-square
[badge-UD-IQ1_S]: https://img.shields.io/badge/UD-IQ1__S-e05d44&style=flat-square
[badge-UD-IQ2_M]: https://img.shields.io/badge/UD-IQ2__M-e05d44&style=flat-square
[badge-UD-IQ2_XXS]: https://img.shields.io/badge/UD-IQ2__XXS-e05d44&style=flat-square
[badge-UD-IQ3_XXS]: https://img.shields.io/badge/UD-IQ3__XXS-fe7d37&style=flat-square
[badge-UD-Q6_K_XL]: https://img.shields.io/badge/UD-Q6__K__XL-0077cc&style=flat-square
[badge-UD-Q8_K_XL]: https://img.shields.io/badge/UD-Q8__K__XL-28a745&style=flat-square
[badge-bf16]: https://img.shields.io/badge/bf16-0077cc?style=flat-square
[badge-fp4]: https://img.shields.io/badge/fp4-ffc107?style=flat-square
[badge-fp8]: https://img.shields.io/badge/fp8-28a745?style=flat-square
[badge-fp8_input_scaled]: https://img.shields.io/badge/fp8__input__scaled-fe7d37?style=flat-square
[badge-int8mixedtensorwise]: https://img.shields.io/badge/int8mixedtensorwise-17a2b8?style=flat-square
[badge-int8tensormixed]: https://img.shields.io/badge/int8tensormixed-17a2b8?style=flat-square
[badge-int8mixedrowwise]: https://img.shields.io/badge/int8mixed_rowwise-17a2b8?style=flat-square
[badge-mxfp8_block32]: https://img.shields.io/badge/mxfp8__block32-20c997?style=flat-square
[badge-mxfp8mixed]: https://img.shields.io/badge/mxfp8mixed-20c997?style=flat-square
[badge-w6w4svdq]: https://img.shields.io/badge/mixed--w6w4--svdq32-17a2b8?style=flat-square
[badge-nvfp4]: https://img.shields.io/badge/nvfp4-6f42c1?style=flat-square
[gh-BingoG]: https://img.shields.io/badge/BingoG-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-CoachBate]: https://img.shields.io/badge/CoachBate-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Cseti]: https://img.shields.io/badge/Cseti-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ssjenforcer191]: https://img.shields.io/badge/ssjenforcer191-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-rzgar]: https://img.shields.io/badge/rzgar-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-TheDivergentAI]: https://img.shields.io/badge/TheDivergentAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white

[gh-Harsha001]: https://img.shields.io/badge/Harsha001-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-diverofdark]: https://img.shields.io/badge/diverofdark-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Rin247]: https://img.shields.io/badge/Rin247-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-mlx-community]: https://img.shields.io/badge/mlx--community-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-dgrauet]: https://img.shields.io/badge/dgrauet-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ddalcu]: https://img.shields.io/badge/ddalcu-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-notapalindrome]: https://img.shields.io/badge/notapalindrome-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-xocialize]: https://img.shields.io/badge/xocialize-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-MLXBits]: https://img.shields.io/badge/MLXBits-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-MrMofer]: https://img.shields.io/badge/MrMofer-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[badge-mlxq4]: https://img.shields.io/badge/mlx__q4-8957e5?style=flat-square
[badge-mlxq8]: https://img.shields.io/badge/mlx__q8-8957e5?style=flat-square
[badge-rocmfp4]: https://img.shields.io/badge/rocmfp4-ed1c24?style=flat-square
[badge-rocmfpx]: https://img.shields.io/badge/rocmfpx-ed1c24?style=flat-square
[badge-int8]: https://img.shields.io/badge/int8-17a2b8?style=flat-square
