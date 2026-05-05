# Research question — paired gap research (inference-time mechanics)

**To:** my Week 12 pair partner  
**From:** Hiwot  
**Purpose:** This is the question I need your **600–1,000 word explainer** (and 4–6 post thread) to answer, after we **sharpen it together on the morning call** if anything is ambiguous—per the Week 12 **negotiation pattern** (brief p. 47–55).

---

## 1. Cohort topic (today)

**Topic:** *Inference-time mechanics* (Week 12 topic-bank spine).

**Subtopics from the challenge document I’m explicitly connecting to this question:**

| Subtopic (challenge doc) | How this question uses it |
|----------------------------|----------------------------|
| *“The actual cost of a single inference call broken into **prefill and decode** phases”* | **Primary** — I cannot yet decompose my own measured latency this way. |
| *“**KV cache** mechanics; why prefix caching matters for cost; how cache invalidation actually works”* | **Primary** — I need to relate **decode**-phase work to **KV** growth and reuse, not hand-wave “the model runs.” |
| *“**Speculative decoding**, draft models, and where the speedup actually comes from”* | **Not this question** — I triaged it out for today (see §3) so your explainer stays resolvable in one piece. |
| *“**Attention sinks** and **streaming** context…”* | **Not this question** — same triage; optional follow-up week. |

---

## 2. Rubric self-check (Week 12 four properties)

The program scores questions on these four dimensions (brief p. 87–98, voting rubric p. 246–255). This draft is written to satisfy them:

| Property | How this question satisfies it |
|----------|-------------------------------|
| **Diagnostic** | Names a **specific** blind spot: I report aggregate **ms/pair** but cannot attribute time to **prefill vs decode** or defend how **KV** scales with my prompt. |
| **Grounded in cohort work** | Tied to **named outputs** of my shipped Week 11 eval harness and corpus shape (`cost_pareto`, `model_card.md`, `input_context`). |
| **Generalizable** | Any FDE running **decoder-only LMs** with **long prompts + bounded completions** (chat, RAG, eval loops) hits the same decomposition problem—not idiosyncratic to my repo. |
| **Resolvable** | One colleague can answer in **600–1,000 words** with mechanisms + one profiling or measurement recipe—not a textbook chapter. |

---

## 3. Gap triage (what I considered and what I rejected)

The brief asks the asker to **explore broadly**, then **triage** what is trivial lookup vs vague unease vs the **one** gap worth your day (brief p. 31–37).

| # | Candidate gap | Why I’m **not** making it today’s question |
|---|----------------|-------------------------------------------|
| 1 | **Prefill vs decode** decomposition of wall-clock for my ablation (below) | **Selected** — see §5. |
| 2 | **Streaming** user-visible decode + **attention sinks** + first-chunk quality in a conversion-engine-style agent | Strong for Week 10 UX, but needs **extra** scope (streaming token loop + sink literature) and risks a threadbare explainer unless we narrow hard—save for a follow-up day. |
| 3 | **LoRA / PEFT** changing **KV tensor layout** vs base-only forward | Sharp, but **orthogonal** to phase split; better as a focused question when the cohort topic skews training/adapters. |
| 4 | **Speculative decoding** break-even for **~200-token** completions like my `cost_pareto` rows | Would duplicate cohort subtopic “speculative decoding” **without** fixing my immediate inability to read **prefill vs decode** in existing traces—**wrong ordering** for compounding. |
| 5 | **Hosted prompt caching** vs **local KV** / billing telemetry | Valuable for production, but overlaps vendor surfaces and can balloon past 1k words—defer until I can name **one** API I actually run in prod. |

**Commitment:** One question only (brief: sending three soft questions avoids the work).

---

## 4. The gap in one paragraph (what I actually don’t know)

My Week 11 **sealed preference ablation** records **mean wall-clock ms per pair** and **mean completion tokens** in `reports/model_card.md` under **`cost_pareto`**. Completion length is **roughly flat** across **baseline / trained / prompt_only**, so I’m not mistaking “slower model” for “longer generation.” What I **still cannot defend** is **how wall time splits** between (**a**) **prefill**: processing the **prompt + task context** before the first generated token, including building the **KV cache** for that prefix—and (**b**) **decode**: **autoregressive** steps that **extend** KV and emit each new token. Without that split, I cannot justify **what to change** if I grow Tenacious-Bench **`input_context`** (longer brief, bench snapshot, etc.), **nor** how to read LoRA vs baseline deltas as **compute-bound vs memory-bound vs phase-bound**.

---

## 5. Final research question (please answer this)

> **Question.** For **decoder-only** causal LM inference (e.g. Hugging Face **Transformers** `generate()` on a **small instruct** model used in a **pairwise scoring harness**):  
> **(1)** What is the **precise operational definition** of **prefill vs decode** in this stack—where does **KV cache** first appear, and how does work accumulate across subsequent decode steps?  
> **(2)** How can I **measure or approximate** the fraction of **wall-clock time** spent in prefill vs decode **in practice** (timers, profiler hooks, framework counters—whatever you judge load-bearing)?  
> **(3)** If I **increase prompt tokens** (richer `input_context` in my benchmark tasks) while holding **completion length** roughly fixed—as my **`cost_pareto`** setup suggests—which knob dominates: **prefill attention cost**, **KV memory / bandwidth**, or **decode throughput**—and **what would I log or benchmark** in a rerun to **prove** where time went?

---

## 6. Grounding in my Week 10–11 artifacts (for your explainer’s hook)

Please anchor examples or “why this matters” to something concrete I ship:

| Artifact | Path / pointer | Relevance |
|----------|----------------|-----------|
| Held-out cost table | `tenacious-bench/reports/model_card.md` → **Held-out evaluation** → **`cost_pareto`** (`ms_per_pair_mean`, `completion_tokens_mean` by arm) | This is the **number I quote but cannot decompose**. |
| Ablation harness | `tenacious-bench/scripts/run_sealed_ablation.py` (generation / timing per pair) | Same **loop class** I need to interpret. |
| Prompt-heavy tasks | `tenacious-bench` built JSONL: **`input_context`** (brief, bench, thread, optional snapshot) | Where **prompt growth** would stress **prefill/KV** before decode length changes. |
| Week 10 (optional bridge) | Conversion-engine **compose / trace** paths if you mention production agents | I may extend the same reasoning to **streaming** later—not required to answer §5. |

**Portfolio edit I commit after your explainer lands:** Clarify **`cost_pareto`** / CFO memo / model card language so I state **phase-aware** latency reasoning, not only aggregate ms.

---

## 7. Scope so your 600–1,000 words can land

**In scope:** Decoder-only transformer **prefill vs decode**, **KV** role per phase, **measurement** guidance my stack class can run, **qualitative** prediction when **prompt tokens** increase.

**Explicitly out of scope unless one sentence helps:** Full **speculative decoding** mathematics; **vendor-specific** API pricing tables; **LoRA training** theory—mention LoRA **only** if needed to explain why **adapter forward** might shift **relative** prefill vs decode cost vs base.

---

## 8. What “gap closed” means for me (evening sign-off)

I’ll treat the gap as **closed** if I can (i) **draw a diagram or timeline** of prefill vs decode for one forward pass, (ii) **name one concrete measurement** I would add to my ablation harness, and (iii) **rewrite one paragraph** in my published Week 11 materials so I’m not implying total ms is a single mysterious bucket.

---

