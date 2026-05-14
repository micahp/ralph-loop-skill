# LLM Extraction for Noisy Legal Documents

**Context:** When regex-based field extraction from OCR text hits a hard ceiling (pattern coverage vs OCR quality), a small local LLM can handle edge cases that regex will never be robust at — variable marital status phrasing, OCR mangling, context disambiguation (sale location vs property address).

## When to Reach for This

Regex extraction is being patched iteratively and the recovery rate has plateaued. The remaining failures are OCR-specific (garbled characters, format variation) rather than missing patterns. A 2-3B model can handle these with zero-shot prompting.

## Model Selection

| Model | Size (Q4) | RAM | CPU Speed | Notes |
|-------|-----------|-----|-----------|-------|
| Gemma 4 E2B | 3.1 GB | ~4 GB | Moderate | Best fit for extraction. Exists on HF as `google/gemma-4-E2B-it` and `unsloth/gemma-4-E2B-it-GGUF`. Not on Ollama registry yet — needs manual GGUF import. |
| Gemma 3 4B | 3.3 GB | ~5 GB | Slow | Timed out at 120s on CPU for ~4000-token prompt. Too slow without GPU. |
| Gemma 3 1B | ~800 MB | ~1.5 GB | Fast | Might work for extraction but likely too small for noisy OCR. |

**Key finding:** The user specifically wants Gemma 4 (not Gemma 3) — the E2B efficient variant at ~2B effective params. `unsloth/gemma-4-E2B-it-GGUF` has Q4_K_M at 3.1 GB. Best route: import GGUF into Ollama via Modelfile since the model isn't on Ollama's registry.

## Infrastructure

- **Ollama** — installed and running at `localhost:11434`. CPU-only (no GPU detected).
- **llama.cpp** — alternative path for direct GGUF loading without Ollama.
- **outlines** — available via the `outlines` skill. Guarantees structured JSON output via FSM-based token filtering. Use with Pydantic models. But adds dependency overhead; for a spike, raw Ollama API with `format: json` works fine.

## Pydantic Schema for Foreclosure Extraction

See `src/foreclosure_schema.py` in the foreclosure-listings repo for the complete 20-field Pydantic model used as the extraction target.

## Prompt Design

See `src/llm_extract.py` for the working prompt template. Key elements:
- System prompt with extraction rules, format requirements, and critical disambiguation cues (e.g., "712 South Stagecoach Trail is NEVER the property address").
- OCR text truncated to 4000 tokens (context window limit for small models).
- Temperature 0.0 for deterministic output.
- `format: json` in Ollama to ensure valid JSON response.

## Fallback: Regex + LLM Hybrid

If LLM is too slow for batch processing (CPU-only), use this pattern:
1. Run regex extraction first (fast, catches 70%+ of cases).
2. For properties where regex returns None for critical fields, dispatch to LLM.
3. This way only ~20-30% of documents hit the slow LLM path.

## Speed Data

- **Gemma 3 4B on CPU:** Timed out at 120s for one ~4000-token prompt. Estimate 180-300s per document.
- **Gemma 4 E2B on CPU:** Estimated 60-120s per document (2B params, ~2x faster). Not yet benchmarked.
