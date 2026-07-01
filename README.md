# Provenance Guard

A backend API for classifying submitted creative text as human-written or AI-generated. Built for creative sharing platforms that need to surface attribution transparently, score uncertainty honestly, and give creators a path to appeal misclassifications.

---

## Running the Project

```bash
# Install dependencies
pip install -r requirements.txt

# Add your Groq API key to .env
echo "GROQ_API_KEY=your_key_here" > .env

# Start the server
python app.py
# Runs on http://localhost:5001
```

**Endpoints:**
| Method | Path | Purpose |
|---|---|---|
| `POST` | `/submit` | Submit text for attribution analysis |
| `POST` | `/appeal` | Contest a classification |
| `GET` | `/log` | View audit log entries |

---

## Architecture Overview

A submitted piece of text enters `POST /submit` and is assigned a UUID (`content_id`). It then passes through two independent detection signals in sequence: an LLM-based semantic assessment via Groq, and a pure-Python stylometric analysis measuring structural variance. Their scores are combined into a single weighted confidence value, which maps to one of three transparency label variants. Every step — both signal scores, the combined confidence, and the attribution — is written to the structured JSON audit log before the response is returned.

When a creator appeals via `POST /appeal`, the system looks up the original `content_id`, updates its status to `"under_review"`, and appends an appeal record capturing the creator's reasoning alongside the original decision. No automated re-classification occurs.

```
SUBMISSION FLOW
===============
POST /submit → [Signal 1: Groq LLM] → [Signal 2: Stylometrics]
             → [Confidence Scoring] → [Transparency Label]
             → [Audit Log] → JSON Response

APPEAL FLOW
===========
POST /appeal → lookup content_id → update status → append appeal log entry → confirmation
```

---

## Detection Signals

### Signal 1 — Groq LLM (`llm_score`)

**What it measures:** Semantic and stylistic coherence as assessed holistically by `llama-3.3-70b-versatile`. The model reads the text as a whole and evaluates whether vocabulary, sentence construction, logical flow, and stylistic consistency match AI-generation patterns versus human authorship.

**Why it works:** AI-generated text tends toward consistent formality, balanced clause structure, and avoidance of errors or idiosyncratic phrasing. Human writing includes hesitation markers, informal asides, tonal shifts, and personal voice. The model is trained on enough of both to distinguish them.

**Output:** Float `0.0–1.0` (1.0 = confident AI). Extracted from a structured JSON response.

**What it misses:** Well-edited AI output and formal human writing (academic papers, legal prose) that naturally exhibits AI-like regularity. Also unreliable on texts under ~50 words.

---

### Signal 2 — Stylometric Heuristics (`style_score`)

**What it measures:** Three structural/statistical properties computed in pure Python:

1. **Sentence length variance** — coefficient of variation of word counts per sentence. AI text produces sentences of similar length; human writing is more variable. Low variance → higher AI score.
2. **Type-token ratio (TTR)** — unique words / total words. AI output clusters in a predictable mid-range band (0.55–0.75). We score proximity to that band: inside it → higher AI score.
3. **Punctuation variety** — ratio of unique punctuation characters to total punctuation. Human writers use em-dashes, ellipses, exclamation marks irregularly. AI text is punctuationally uniform. Low variety → higher AI score.

**Why it works:** AI models optimize for fluency and coherence, producing statistically uniform text at the structural level. Human writing carries the irregularity of actual thought.

**Output:** Average of three sub-scores, float `0.0–1.0` (1.0 = AI-like).

**What it misses:** Formal human writing (essays, academic prose) scores high here — deliberate structure mimics AI regularity. Poetry with repetition also scores artificially high.

---

### Why This Pairing

These two signals are genuinely independent: one is semantic (what the text means and how it reads holistically), the other is structural (measurable statistics about word and punctuation patterns). A text can fool one signal but rarely both simultaneously, which is what makes the combination more informative than either alone.

---

## Confidence Scoring

### Combination Formula

```
confidence = (0.60 × llm_score) + (0.40 × style_score)
```

The LLM signal gets higher weight because it captures semantic context that heuristics cannot access. The stylometric signal adds independent structural evidence and prevents the LLM from being the sole arbiter.

### Thresholds

| Confidence | Attribution | Label Shown |
|---|---|---|
| ≥ 0.75 | `likely_ai` | ⚠️ AI-Generated Content Detected |
| 0.45 – 0.74 | `uncertain` | ❓ Attribution Unclear |
| < 0.45 | `likely_human` | ✅ Likely Human-Written |

### False-Positive Asymmetry

A false positive — labeling a human's work as AI-generated — causes real harm to a creator's reputation. The thresholds reflect this: we require **confidence ≥ 0.75** to label content as AI (not 0.50). The uncertain band is intentionally wide to capture edge cases honestly rather than force a binary verdict.

### Validation: Two Example Submissions

**Example 1 — Clearly human-written (casual, personal voice):**
> *"ok so i finally tried that new ramen place downtown and honestly? underwhelming. the broth was fine but they put WAY too much sodium in it and i was thirsty for like three hours after..."*

```json
{
  "llm_score": 0.17,
  "style_score": 0.3821,
  "confidence": 0.2548,
  "attribution": "likely_human"
}
```

**Example 2 — Likely AI-generated (uniform formal prose):**
> *"Artificial intelligence represents a transformative paradigm shift in modern society. It is important to note that while the benefits of AI are numerous, it is equally essential to consider the ethical implications. Furthermore, stakeholders across various sectors must collaborate to ensure responsible deployment."*

```json
{
  "llm_score": 0.91,
  "style_score": 0.4805,
  "confidence": 0.7382,
  "attribution": "uncertain"
}
```

The gap between these two cases is **0.483** — well above the 0.30 minimum that validates meaningful score variation. The AI-heavy text lands in `uncertain` rather than `likely_ai` because the stylometric score (0.48) pulls the weighted average just under 0.75. This is intentional: when signals disagree, the system says so honestly instead of forcing a verdict.

---

## Transparency Label

Three variants are returned in the `label` field of `POST /submit`. The `{pct}` value is derived from the confidence score.

### High-Confidence AI (`confidence ≥ 0.75`)
```
⚠️ AI-Generated Content Detected
Our system found strong indicators that this content was likely generated by an AI tool, not written by a human. Confidence: {pct}%. If you're the creator and believe this is incorrect, you can submit an appeal.
```

### Uncertain (`confidence 0.45–0.74`)
```
❓ Attribution Unclear
Our system could not confidently determine whether this content was written by a human or generated by AI. Confidence score: {pct}%. If you're the creator, you can provide context through an appeal.
```

### High-Confidence Human (`confidence < 0.45`)
```
✅ Likely Human-Written
Our system found strong indicators that this content was written by a human. Confidence: {pct}% human. No action needed.
```

---

## Rate Limiting

**Limits applied to `POST /submit`:**
- **10 requests per minute**
- **100 requests per day**

**Reasoning:**

A real creator submitting their own work would rarely need more than a few submissions per session. Ten per minute is generous for legitimate use — it allows rapid iteration while writing — without opening the door to automated flooding. The 100 per day cap reflects that even a prolific writer is unlikely to submit more than a handful of pieces daily; anything above that is a scraper or abuse pattern.

The asymmetry (tight per-minute, generous per-day) is intentional: it stops burst attacks while not penalizing a creator who submits steadily throughout the day.

**Rate limit test output (12 rapid requests — limit is 10/min):**
```
200
200
200
200
200
200
200
200
200
200
429
429
```

---

## Audit Log

Every submission and appeal is logged to `audit_log.json`. Sample entries from `GET /log`:

**Submission entry:**
```json
{
  "content_id": "db245381-fc8f-42da-b097-98038b046048",
  "creator_id": "test-user-1",
  "timestamp": "2026-07-01T02:16:53.342192+00:00",
  "attribution": "likely_human",
  "confidence": 0.3892,
  "llm_score": 0.21,
  "style_score": 0.6579,
  "status": "classified",
  "type": "submission"
}
```

**Appeal entry:**
```json
{
  "content_id": "6be4488b-f2ce-40fd-9877-ff488a8ebf65",
  "type": "appeal",
  "appeal_timestamp": "2026-07-01T02:19:15.262394+00:00",
  "creator_reasoning": "I wrote this myself from personal experience studying AI policy. I am a non-native English speaker and my academic background may make my writing appear more formal or structured than typical.",
  "original_attribution": "uncertain",
  "original_confidence": 0.7382,
  "status": "under_review"
}
```

**Original submission after appeal (status updated):**
```json
{
  "content_id": "6be4488b-f2ce-40fd-9877-ff488a8ebf65",
  "creator_id": "test-user-2",
  "timestamp": "2026-07-01T02:17:01.787804+00:00",
  "attribution": "uncertain",
  "confidence": 0.7382,
  "llm_score": 0.91,
  "style_score": 0.4805,
  "status": "under_review",
  "type": "submission"
}
```

---

## Known Limitations

**Non-native English speakers writing formally.** A creator whose second-language English is careful and grammatically consistent will produce low sentence-length variance and regular vocabulary — exactly the structural pattern that the stylometric signal flags as AI-like. The LLM signal may also score it higher because formal register correlates with AI output in training data. This system will frequently return `uncertain` or even `likely_ai` for such writers, producing a false positive. The wide uncertain band and easy appeal path are the primary mitigations, but they do not solve the underlying signal blindspot. A real deployment would need authorship history and platform context to correct for this.

**Very short text (under 50 words).** Stylometric metrics become unreliable with small samples — variance estimates are noisy, TTR is inflated simply because there are few tokens. Short submissions cluster in the uncertain band regardless of actual authorship. The system acknowledges this implicitly through the label ("Attribution Unclear"), but does not surface a warning to the user that the analysis is less reliable.

---

## Spec Reflection

**One way the spec helped:** Writing the three transparency label variants verbatim in `planning.md` before touching code forced a concrete design decision about what "uncertain" actually communicates to a non-technical user. Without that constraint, it would have been easy to write vague label copy like "We're not sure" and move on. Having the exact strings committed in the spec meant the implementation just had to match them — no design decisions left to make under pressure.

**One way implementation diverged from the spec:** The planning document specified that the `likely_ai` label would only appear at `confidence ≥ 0.75`. In practice, none of the test inputs crossed that threshold — the highest-scoring AI sample landed at 0.738 (`uncertain`). This is not a bug; it reflects the false-positive asymmetry working as designed. But it means the `likely_ai` label path was never triggered during testing, which is a gap in test coverage. A real deployment would need synthetic inputs engineered to cross 0.75 to validate that path end-to-end.

---

## AI Usage

**Instance 1 — Groq prompt design.**
I directed the AI tool to generate the LLM signal function, providing the architecture diagram and the signal specification from `planning.md`. The initial output used `temperature=0.7` and returned free-text assessments rather than structured JSON. I revised it to use `temperature=0.1` (reducing variability in the score) and added a regex fallback to extract the JSON object even if the model wrapped its response in markdown. I also changed the prompt from asking for a qualitative assessment to explicitly requiring `{"ai_probability": float}` format — the original prompt was too open-ended for reliable parsing.

**Instance 2 — Stylometric scoring logic.**
I directed the AI tool to generate the three stylometric sub-score functions given the planning spec's description of sentence length variance, TTR, and punctuation density. The generated TTR function simply returned the raw ratio, which is not useful as an AI signal on its own (short human texts have high TTR by default). I replaced it with a distance-from-band approach — scoring how close the TTR is to the 0.55–0.75 range where AI text typically clusters — which produces a more calibrated signal. The sentence length variance function also used standard deviation alone; I changed it to coefficient of variation (std / mean) so the score is normalized and comparable across texts of different average sentence lengths.
