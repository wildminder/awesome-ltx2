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

