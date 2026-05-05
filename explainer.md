# Asker's Question

# Question: attention sinks and our LLM message layout

In `agent/services/enrichment/llm.py`, `OpenRouterJSONClient.generate_model` constructs a two-message chat where the system message is a single concatenated string (the caller's `system_prompt` plus fixed "valid JSON only / no markdown / don't invent evidence" instructions) placed before the user message, which is the full `json.dumps(user_payload)` and can be quite large. In streaming / long-context regimes, people discuss attention sinks and the disproportionate influence of early tokens. Mechanistically, why might the first lines of that system prompt shape later compliance (e.g., JSON-only, no markdown) more than a late reminder buried after a large or noisy user JSON—even though the model "sees" the entire context in one forward pass during prefill? What's one prompting or transcript-layout mitigation you would apply directly in how these messages are constructed in this code, and what tradeoff does it introduce?

---

# My Answer: Attention Sinks, Message Layout, and Why Prefill ≠ Equal Influence at Decode

> **Who this is for:** Engineers shipping **two-message** OpenAI-style chats (system + large JSON user payload) who need **strict JSON** outputs under **streaming** and long context—especially around `OpenRouterJSONClient.generate_model` in `agent/services/enrichment/llm.py`.

---

## Core concepts: prefill loads everything; decode decides what matters each step

A decoder-only LM does two things on every request:

1. **Prefill** — one forward pass over **all** prompt tokens (system + user). It builds the **KV cache**: stored keys and values per layer for every token position.
2. **Decode** — one forward pass per **new** token. Each step produces a query that **attends** to all prior keys (via causal mask). Attention is **softmax-normalized**: only finite probability mass is spread across positions.

So “the model saw the whole prompt in prefill” means: **those token representations exist in KV**. It does **not** mean: **every constraint token receives high attention mass on every decode step**.

```mermaid
flowchart LR
    subgraph PREFILL["Phase 1 — Prefill"]
        S["System tokens\n(early rules)"] --> KV["KV cacheQ filled\nfor all positions"]
        U["User JSON\n(large, noisy)"] --> KV
    end

    subgraph DECODE["Phase 2 — Decode (each new token)"]
        Q["Query at step t"] --> ATT["Softmax over\nall prior keys"]
        ATT --> OUT["Next token logits"]
    end

    KV --> ATT
```

**Takeaway:** Prefill is **availability**. Decode is **competition** for attention mass among thousands of keys.

---

## Why the first lines of the system prompt often “win” over a late reminder

Four mechanisms interact in production layouts like yours (short **system** prefix, then **huge** `json.dumps(user_payload)`):

### 1) Instruction prior (training distribution)

Chat-tuned models see **system** and **early** role boundaries as high-authority. The **first lines** of the concatenated system string are not “just earlier”; they are **semantically** aligned with “policy text” in the training mix. A reminder that only appears **after** megabytes of JSON is competing with (a) that prior and (b) **local** continuation pressure once decoding starts.

### 2) Positional distance and retrieval friction

Attention is **position-aware** (e.g. RoPE). Keys far from the current decode position can receive **lower logits** on many heads—especially when the middle of context is repetitive JSON (field names, braces). A “no markdown” line **buried inside or after** that blob is **far** in token index from early decode steps and can be **inconsistently** attended compared to the compact system header.

### 3) Attention sinks (sink heads / sink tokens)

Work on **attention sinks** shows some heads persistently route mass to **early** tokens (e.g. BOS-like or delimiter-like positions). Those tokens act as **buffers** that absorb attention that might otherwise go to mid-sequence constraints. If your late reminder sits in a **dense, repetitive** region, it may rarely “win” the softmax lottery step after step—even though it is in KV.

*Reference:* Xiao et al., *Efficient Streaming Language Models with Attention Sinks* (2023) — formalizes why **early** positions can disproportionately accumulate attention in streaming / long-context regimes.

### 4) Streaming makes mistakes irreversible in UX

Under **streaming**, the user sees the **first** emitted tokens immediately. If the model begins ` ``` ` or a prose preamble, **autoregressive momentum** makes recovery less likely than in a silent batch completion. Early system lines matter because they shape **early logits**; a constraint only present **late** may arrive too late to fix the visible trajectory.

---

## How this maps to your exact construction (system first, user JSON second)

Conceptually, `generate_model` builds:

| Message | Content | Token-length risk |
|--------|---------|-------------------|
| `system` | `caller_system_prompt` + **global JSON/evidence rules** | Usually moderate |
| `user` | `json.dumps(user_payload)` (**can be very large**) | Dominates context |

If someone places an extra “remember JSON only” string **only** deep inside the serialized JSON (or only at the end of `user_payload`), it is:

- **high index** (far from position 0),
- surrounded by **near-duplicate** structural tokens,
- a weaker **lexical outlier** than a crisp line at the top of `system`.

So compliance failures are often **not** “the model didn’t read the rule” but “the rule **lost softmax competition** during decode.”

```mermaid
flowchart TD
    subgraph MSG["Chat construction"]
        SYS["system:\nSHORT policy header\n(JSON-only, no markdown, …)"]
        USR["user:\nHUGE json.dumps(payload)\n(+ optional buried reminder)"]
    end

    SYS --> PREFILL["Prefill: all tokens → KV"]
    USR --> PREFILL

    PREFILL --> DEC["Decode: each step re-weights ALL keys"]

    DEC --> SINK["Early system / delimiters\ncan act as attention sinks"]
    DEC --> LATE["Late reminder in noisy JSON:\nweaker per-step retrieval"]

    style SINK fill:#c8401a,color:#fff
    style LATE fill:#7a6f62,color:#fff
```

---

## Mitigation you can apply **in this code path** (and what it costs)

**Mitigation: constraint sandwiching in the two-message API**

Keep the **authoritative** block on `system` (global visibility + instruction prior). **Also append the same compact constraint block to the end of the `user` message** after the JSON—e.g. `user_text = dumped_json + "\n\n" + SHARED_CONSTRAINTS`.

That mirrors what your grounding commit describes: one **shared constant** for the rules, reused in **both** places so constraints are:

1. **Globally** framed (system), and  
2. **Locally** adjacent to the last user tokens the model attends to **right before** assistant generation—improving retrieval on early assistant tokens without requiring a third chat turn.

**Tradeoffs (honest):**

| Benefit | Cost |
|--------|------|
| Stronger JSON / no-markdown adherence under long JSON | **More prompt tokens** → higher **prefill** cost and latency (TTFT) |
| Less reliance on “one perfect system paragraph” | Slightly **less room** left in the context window for evidence |
| Easier to audit (constant in one place) | If wording ever **diverges** between system and tail, models can get confused—which copy wins? |

For mission-critical JSON, teams often pair sandwiching with **structured decoding** (grammar / schema constraints). Tradeoff there: implementation complexity and sometimes throughput vs pure sampling.

---

## Proof: how you verify this isn’t hand-waving

**1) Grounding commit (real change)**  
The portfolio edit recorded in your grounding commit implements the sandwich: shared constant, system unchanged in spirit, **tail reinforcement on `user`**. Commit: `d22003e` — *“Implemented constraint sandwiching: a shared constant for system and user-tail reinforcement.”*

**2) Automated regression**  
Your tree adds / uses a unit test along the lines of `test_openrouter_generate_model_reinforces_constraints_after_user_json` in `agent/tests/unit/test_scoring_pipeline.py`: it asserts the **user** message ends with the same constraint text as the system policy. That is **proof the layout is constructed** as intended (structure verification).

**3) Behavioral A/B (recommended quick eval)**  
Hold model and temperature fixed; only move the constraint:

- **A:** constraints **system-only**  
- **B:** **sandwich** (system + tail on user)

Score **JSON parse rate**, **markdown violation rate**, and **first-token toxicity** (does the stream start with `{` vs prose) on N held-out payloads with **large** `user_payload`. If B wins on first-token JSON validity, you’ve demonstrated **decode-time** influence—not just “better prose in the prompt.”

---

## Summary

```mermaid
flowchart TD
    Q["Why do early system lines beat\na late JSON reminder?"] --> M["Prefill puts both in KV;\ndecode softmax chooses keys each step"]
    M --> F["Early system tokens:\ninstruction prior + sinks + position"]
    M --> G["Late reminder in huge JSON:\nweak salience, far positions"]
    F --> FIX["Mitigation: sandwich same compact rules\nsystem + tail of user message"]
    G --> FIX
    FIX --> T["Tradeoff: +tokens → +prefill cost;\nneed strict wording parity"]
```

**One-line answer:** Seeing the whole prompt in one prefill pass only guarantees **keys exist in KV**; **decode-time attention** decides which keys steer each token. Early system lines win because of **instruction priors**, **positional effects**, and **sink-like** routing—especially when the user message is a long, repetitive JSON sea. **Constraint sandwiching** (reuse a shared constant on **system** and **after** `json.dumps` on **user**) improves local retrievability at the cost of **extra prompt tokens** and slightly **tighter** context budget.

---

## Sources

* Xiao, G., *et al.* **Efficient Streaming Language Models with Attention Sinks.** arXiv:2309.17453 (2023). [https://arxiv.org/abs/2309.17453](https://arxiv.org/abs/2309.17453) — load-bearing for **attention sinks** and early-token effects in long / streaming inference.

* Vaswani, A., *et al.* **Attention Is All You Need.** NeurIPS (2017). [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762) — canonical reference for **scaled dot-product attention**, **softmax competition**, and **causal** masking that makes per-step key selection the core mechanism.
