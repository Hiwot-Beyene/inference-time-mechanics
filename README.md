# Knowledge Gap Formulation (Week 12)

This folder captures one full knowledge-gap exercise for **Hiwot Beyene** ([@hiwot-beyene](https://huggingface.co/hiwot-beyene)): from a technical question, to packaged answers and comms (thread, summaries, signoff, sources), plus a reciprocal long-form explainer for your partner.

## What this is for

- Document how a technical question was sharpened and answered (inference-time mechanics: **prefill vs decode**, KV, **`cost_pareto`**).
- Package the distillations in long-form social format (`thread.md`) and closure artifacts (`signoff.md`, `grounding_commit.md`).
- Record collaboration checkpoints (morning / evening summaries).

## Layout (this directory)

- `README.md`  
  Short guide to the folder and file purposes.

- `question.md`  
  Your Week 12 research question (decoder-only `generate()`, prefill vs decode, measurement, **`input_context`** / **`cost_pareto`**).

- `thread.md`  
  Six-post thread version of the answer to `question.md` (TTFT/TPOT, logging, prefix caching, portfolio hooks).

- `sources.md`  
  Canonical references (partner explainer citations), Tenacious-Bench artifact paths, and tools/patterns (streamer timing, optional profiler, prefix KV reuse).

- `morning_call_summary.md`  
  Brief note on what was ambiguous and how the question was sharpened.

- `evening_call_summary.md`  
  Brief note on feedback and revisions.

- `signoff.md`  
  Your gap-closure judgment after internalizing the prefill/decode story.

- `grounding_commit.md`  
  Grounding note tying the discussion to **`run_sealed_ablation.py`**, **`model_card.md`**, and phase-aware **`cost_pareto`** language.

- `explainer.md`  
  Reciprocal long-form explainer: your answer to **your partner’s** question (attention sinks / two-message layout / `generate_model`).

## External links

- **Portfolio / code:** [github.com/Hiwot-Beyene/tenacious-bench](https://github.com/Hiwot-Beyene/tenacious-bench)  
- **Writing:** [hiwotbeyene.substack.com](https://hiwotbeyene.substack.com/)  
- **Hugging Face:** [huggingface.co/hiwot-beyene](https://huggingface.co/hiwot-beyene)  
- **X thread** (add when posted): `https://x.com/hiwot-beyene/status/<tweet-id>`  
