# Provenance Guard — Planning Document

Written before any implementation code.

---

## Architecture

### Diagram

```
SUBMISSION FLOW
===============

Client
  │
  │  POST /submit  { text, creator_id }
  ▼
┌─────────────────────────────────────────┐
│            Flask App                    │
│  1. Validate input                      │
│  2. Generate content_id (UUID)          │
└───────────────┬─────────────────────────┘
                │ raw text
                ▼
┌───────────────────────────┐
│  Signal 1: Groq LLM       │  → llm_score (0.0–1.0)
│  llama-3.3-70b-versatile  │    (1.0 = confident AI)
└───────────────┬───────────┘
                │
                ▼
┌───────────────────────────┐
│  Signal 2: Stylometrics   │  → style_score (0.0–1.0)
│  - sentence length var    │    (1.0 = AI-like uniformity)
│  - type-token ratio       │
│  - punctuation density    │
└───────────────┬───────────┘
                │ llm_score, style_score
                ▼
┌───────────────────────────┐
│  Confidence Scoring       │  → confidence (0.0–1.0)
│  weighted average:        │    attribution label
│  60% LLM + 40% style      │
└───────────────┬───────────┘
                │ confidence, attribution
                ▼
┌───────────────────────────┐
│  Transparency Label       │  → label_text (human-readable)
│  maps score → 3 variants  │
└───────────────┬───────────┘
                │ all fields
                ▼
┌───────────────────────────┐
│  Audit Log                │  writes structured JSON entry
│  (audit_log.json)         │
└───────────────┬───────────┘
                │
                ▼
          JSON Response
          { content_id, attribution,
            confidence, label, ... }


APPEAL FLOW
===========

Client
  │
  │  POST /appeal  { content_id, creator_reasoning }
  ▼
┌─────────────────────────────────────────┐
│  Flask App                              │
│  1. Look up content_id in audit log     │
│  2. Update status → "under_review"      │
│  3. Append appeal entry to audit log    │
│  4. Return confirmation                 │
└─────────────────────────────────────────┘
```

### Narrative

A submitted piece of text enters `POST /submit`, gets a UUID assigned, and passes through two independent detection signals: an LLM-based semantic assessment via Groq, and a pure-Python stylometric analysis measuring structural variance. Their scores are weighted-averaged into a single confidence value, which maps to one of three transparency label variants. Every step — both signal scores, the combined confidence, and the attribution result — is written to the structured JSON audit log before the response is returned.

When a creator appeals via `POST /appeal`, the system looks up the original `content_id` entry, updates its status to `"under_review"`, and appends an appeal record to the audit log capturing the creator's reasoning alongside the original decision. No automated re-classification occurs — a human reviewer reads the appeal queue.

---

## Detection Signals

### Signal 1 — LLM Classification (Groq)

**What it measures:** Semantic and stylistic coherence as assessed holistically by a large language model. The LLM reads the text as a whole and evaluates whether its vocabulary, sentence construction, logical flow, and stylistic consistency match patterns typical of AI generation versus human authorship.

**Why it differs between human and AI writing:** AI-generated text tends toward consistent formality, balanced clause structure, and avoidance of errors or idiosyncratic phrasing. Human writing includes hesitation markers, informal asides, tonal shifts, and personal voice. The LLM has been trained on enough of both to recognize the difference.

**Output format:** A float `llm_score` between 0.0 and 1.0, where 1.0 means the model is highly confident the text is AI-generated. Extracted from a structured JSON response from the model.

**Blind spot:** The LLM can be fooled by well-edited AI output or by formal human writing (academic papers, legal text) that naturally exhibits AI-like regularity. It also cannot detect AI generation in very short texts (< 50 words) reliably.

---

### Signal 2 — Stylometric Heuristics (Pure Python)

**What it measures:** Three statistical properties of the text's structure:

1. **Sentence length variance** — AI text tends to produce sentences of similar length; human writing is more variable. Measured as the coefficient of variation (std / mean) of sentence word counts. Low variance → higher AI score.
2. **Type-token ratio (TTR)** — vocabulary diversity: unique words / total words. AI output tends toward mid-range TTR (not too repetitive, not too rich); human writing is more extreme in both directions.
3. **Punctuation density** — ratio of punctuation characters to total characters. Human writers use em-dashes, ellipses, exclamation points, and sentence fragments more irregularly than AI.

**Why it differs:** AI language models optimize for fluency and coherence, which produces statistically uniform text at the structural level. Human writing carries the irregularity of actual thought.

**Output format:** Each metric produces a sub-score; the three are averaged into a single `style_score` between 0.0 and 1.0 (1.0 = AI-like).

**Blind spot:** Formal human writing (essays, academic prose) will score high on this signal — similar sentence structure and careful word choice mimic AI regularity. Creative writing with deliberate repetition (poetry, prose rhythm) will also score artificially high.

---

### Signal Combination

```
confidence = (0.60 × llm_score) + (0.40 × style_score)
```

The LLM signal gets higher weight because it captures semantic context that heuristics cannot. The stylometric signal adds independent structural evidence and prevents the LLM from being the sole arbiter.

---

## Uncertainty Representation

### Score Meaning

| Confidence Range | Attribution | Interpretation |
|---|---|---|
| ≥ 0.75 | `likely_ai` | Both signals agree text is AI-generated with high confidence |
| 0.45 – 0.74 | `uncertain` | Signals disagree or neither is decisive |
| < 0.45 | `likely_human` | Both signals lean toward human authorship |

### Design Rationale (False-Positive Asymmetry)

A false positive — labeling a human's work as AI-generated — causes real harm: it damages the creator's reputation and discourages use of the platform. A false negative — missing AI-generated content — is a smaller failure. This asymmetry is baked into the thresholds: we require **confidence ≥ 0.75** to label content as AI, not 0.5. The uncertain band is intentionally wide (0.45–0.74) to capture edge cases honestly rather than forcing a binary verdict.

A score of 0.60 means: the signals lean AI, but not decisively — the system does not know. The label should say so plainly, and the creator should have an easy path to appeal.

### Calibration Approach

After building the scoring function, test it against four reference inputs (defined in Milestone 4): clearly AI, clearly human, formal human, lightly edited AI. The scores for clearly-AI and clearly-human should differ by at least 0.30. If they don't, the weights need adjustment.

---

## Transparency Label

### Three Variants (exact text)

**High-confidence AI** (`confidence ≥ 0.75`):
```
⚠️ AI-Generated Content Detected
Our system found strong indicators that this content was likely generated by an AI tool, not written by a human. Confidence: {confidence_pct}%. If you're the creator and believe this is incorrect, you can submit an appeal.
```

**Uncertain** (`confidence 0.45–0.74`):
```
❓ Attribution Unclear
Our system could not confidently determine whether this content was written by a human or generated by AI. Confidence score: {confidence_pct}%. If you're the creator, you can provide context through an appeal.
```

**High-confidence human** (`confidence < 0.45`):
```
✅ Likely Human-Written
Our system found strong indicators that this content was written by a human. Confidence: {confidence_pct}% human. No action needed.
```

`{confidence_pct}` is computed as:
- For `likely_ai`: `round(confidence * 100)`
- For `likely_human`: `round((1 - confidence) * 100)`
- For `uncertain`: `round(confidence * 100)` (shown as AI-lean score)

---

## Appeals Workflow

**Who can appeal:** Any creator who knows the `content_id` of their submission. In production this would require authentication; here the `content_id` serves as the access token.

**What they provide:**
- `content_id` (required) — identifies the original submission
- `creator_reasoning` (required) — plain-language explanation of why they believe the classification is wrong

**What the system does on appeal:**
1. Looks up the original entry in the audit log by `content_id`
2. Updates the entry's `status` field from `"classified"` to `"under_review"`
3. Appends a new audit log entry of type `"appeal"` containing:
   - `content_id`
   - `creator_reasoning`
   - `appeal_timestamp`
   - `original_attribution` (copied from the original entry)
   - `original_confidence` (copied from the original entry)
4. Returns a JSON confirmation with the `content_id` and `status: "under_review"`

**What a human reviewer sees:** The `GET /log` endpoint returns all entries chronologically. Appeal entries appear inline with their `content_id` linking them to the original classification, so a reviewer can read both in sequence.

**Automated re-classification:** Not implemented. Re-classification requires a human decision.

---

## Anticipated Edge Cases

### Edge Case 1: Non-native English speaker writing formally
A creator who writes careful, grammatically correct English as a second language may produce text with low sentence-length variance and consistent vocabulary — exactly what the stylometric signal flags as AI-like. The LLM signal may also score it higher than average because formal register is associated with AI output. This system would likely return an `uncertain` result or even `likely_ai` for such writers, producing a false positive. The wide uncertain band and easy appeals path are the main mitigations.

### Edge Case 2: Poetry or prose with deliberate repetition
A poem that repeats a refrain, or flash fiction that uses anaphora for effect, will show very low type-token ratio and low sentence-length variance. The stylometric signal will score this high regardless of authorship. The LLM signal may partially correct for this if it recognizes the literary device, but it's not guaranteed. Known limitation, documented in README.

### Edge Case 3: Very short submissions (< 50 words)
Stylometric metrics lose reliability with small samples — variance estimates are noisy, TTR is high simply because there are few words. The LLM signal is also less reliable on short text. Short submissions will tend to cluster in the uncertain band. No fix planned; the label will show "Attribution Unclear" and creators can appeal.

---

## AI Tool Plan

### M3 — Submission Endpoint + Signal 1
- **Spec sections to provide:** Detection Signals (Signal 1 only), Architecture diagram
- **Ask the AI to generate:** Flask app skeleton with `POST /submit` route stub; Groq LLM signal function that returns a float `llm_score`; basic `GET /log` endpoint; initial audit log writer
- **Verification:** Call the Groq function directly with 2–3 test strings and print the raw score before wiring into the endpoint. Confirm `content_id` appears in both the response and the log entry.

### M4 — Signal 2 + Confidence Scoring
- **Spec sections to provide:** Detection Signals (Signal 2), Uncertainty Representation section, Architecture diagram
- **Ask the AI to generate:** Stylometric heuristics function returning `style_score`; weighted confidence combining function; updated `/submit` handler that calls both signals
- **Verification:** Run the four reference inputs (clearly AI, clearly human, formal human, lightly edited AI) and print both individual scores plus combined. Clearly AI and clearly human should differ by ≥ 0.30 in combined score. If not, adjust weights before moving on.

### M5 — Production Layer
- **Spec sections to provide:** Transparency Label variants, Appeals Workflow, Architecture diagram
- **Ask the AI to generate:** Label generation function mapping score → exact label text; `POST /appeal` endpoint; Flask-Limiter setup on `/submit`
- **Verification:** Submit inputs that hit all three confidence bands and confirm label text matches the spec exactly. Submit an appeal and confirm `GET /log` shows `status: "under_review"` and `appeal_reasoning` populated. Run 12 rapid requests and confirm 429 responses after 10.
