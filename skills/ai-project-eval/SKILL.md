---
name: "ai-project-eval"
description: "Evaluate an AI project idea: find and score similar prior work, grill the user on ambiguities, and produce a short reading list and possible collaborators."
---

# AI Project Evaluation

Outputs: (1) prior-art similarity scores + novelty verdict, (2) decision ledger, (3) reading list + collaborators.
Be terse. Judge the idea; don't cheerlead. A false novelty claim costs months.

## 0. Intake → structured spec

Fill from the user's pitch. Mark unknowns `?` — they seed Phase 2.

| Field | Content |
|---|---|
| Problem | What fails today, for whom |
| User | Who consumes the output |
| I/O | Input → output, one concrete example |
| Method | Model/technique/architecture |
| Data | Source, size, labels, licensing |
| Eval | Metric, baseline, benchmark |
| Novelty claims | 2–4 atomic claims C1..Cn ("first to X", "Y beats Z on W") |
| Constraints | Compute, privacy, timeline, deployment |

If Problem or I/O is `?`, ask before searching.

## 1. Prior art

### 1a. Retrieval loop (min 3 rounds, max 8)

**Round 1 queries (6–10, run in parallel):**
- problem-first, method-first, domain+task
- older/adjacent terminology and synonyms
- one *idea-level paraphrase*: describe the mechanism without its buzzwords (keyword search misses paraphrased concepts)

**Each round:** search → read abstracts of top hits → score overlap → write new queries from gaps and newly discovered terms/names.

**Expansion (from round 2):**
- Snowball: references and citations of the 2–3 closest papers
- Embedding neighbors: Semantic Scholar recommendations seeded with the closest papers as positives, off-target hits as negatives
- Snippet/full-text search for method-level phrases absent from abstracts
- Recency sweep: arXiv last ~6 months for concurrent work

**Stop** when two consecutive rounds add no candidate scoring ≥35.

**Sources:** Semantic Scholar, arXiv, OpenAlex, ACL Anthology, OpenReview, Google Scholar; GitHub, Hugging Face (models/datasets/papers); products (company sites, YC, Product Hunt); domain benchmarks/shared tasks.

**Access order:** a Semantic Scholar connector/MCP if present → WebFetch on `https://api.semanticscholar.org/graph/v1/paper/search?query=<q>&fields=title,year,venue,abstract,authors,citationCount,externalIds` (also `/paper/{id}/references`, `/paper/{id}/citations`, `/recommendations/v1/papers`) → WebSearch.

Every candidate needs a retrieved link. Never cite a paper not seen in results.

### 1b. Scoring

Score top 5–8 candidates, 0–3 per facet (0 none, 1 loose, 2 substantial, 3 same). Score only from text actually read (abstract minimum; full text for the top 3). For any facet ≥2, record the overlapping phrase as evidence.

| Facet | Weight |
|---|---|
| Problem/purpose | 0.30 |
| Method/mechanism | 0.25 |
| Data/domain | 0.20 |
| Output/user | 0.15 |
| Evaluation | 0.10 |

Similarity = Σ(weight × score) / 3 × 100.

| Score | Label | Implication |
|---|---|---|
| ≥80 | Duplicate | Pivot, or reframe as replication/extension |
| 60–79 | Close | Novelty must be explicit and testable |
| 35–59 | Adjacent | Reuse their data/baselines |
| <35 | Distant | Background only |

**Per-claim table:** Claim · Closest work · Overlap evidence · Novelty (High/Med/Low).

**Novelty rules:**
- "Apply X to Y" is Low unless Y forces a new method or yields a non-obvious finding.
- New dataset/hyperparameters/combination of two known parts without interaction = Low.
- Concurrent work (<6 months) counts as overlap; flag separately.

**Calibration:** LLM novelty scores are miscalibrated, worst at the extremes, even when the rationale reads well. Therefore:
- Never call an idea highly novel before ≥3 rounds + expansion.
- Confidence (high/med/low) reflects search coverage, not conviction.
- The score is triage; the evidence column is the argument.

**Verdict:** novel / incremental / not novel · confidence · justification (rounds run, closest work) · positioning: how to frame the contribution against the closest 3.

## 2. Grill

**Backbone (Heilmeier):** What are you trying to do, no jargon? How is it done today and what limits it? What's new and why will it work? Who cares? Risks? Cost and time? Midterm and final exams for success?

**Method:**
- Walk the decision tree upstream-first: problem → success criterion → data → method → scope → deployment. Downstream answers depend on upstream ones.
- Lead with the closest prior art from Phase 1: "X already does Y — what's your delta?"
- Each question carries your best-guess answer so the user can confirm or correct.
- One question at a time for dependent decisions; AskUserQuestion batch (≤4) only for independent ones.

**Rules:**
- Reject vague answers ("better accuracy", "lots of data"); demand the number, source, or baseline.
- Name contradictions between answers.
- Running ledger: Resolved / Open / Assumed.
- Stop when no high-impact item is Open, or the user stops. "Grill lightly" = one round.

## 3. Reading list and collaborators

**Reading list (5–8 max):**
- Must-read (2–3): closest prior art
- Method (1–2): foundational paper or best tutorial for the core technique
- Eval (1–2): benchmark/dataset the project should report on
- Survey (0–1): only if recent

Each: title, link, why, which section. Drop redundant items.

**Collaborators (3–6):**
- Authors of the closest works (Semantic Scholar author record: affiliation, recent papers)
- Authors of papers citing the closest work in the last ~2 years (active frontier)
- Maintainers of key repos/datasets
- Faculty/labs at the user's institution in the area
- Practitioners/orgs that are the target user

Rank by recency × overlap; drop anyone with no output in ~3 years. Each: name, affiliation, public page link, why (specific work), suggested ask (feedback, data access, co-advising, pilot). Public professional info only; never guess emails.

## Report

```
# <Project> — Evaluation
## Spec          (updated with grill answers)
## Prior art     (scored table, per-claim table, verdict + confidence)
## Decisions     (Resolved / Open / Assumed)
## Risks         (top 3, each with mitigation or kill criterion)
## Reading list
## Collaborators
## Next step     (one action, ≤1 week)
## Search log    (rounds, queries, sources, stop reason)
```

Deliver as a doc if the user will keep it; otherwise in chat.

## Checks before delivering
- Every work and person links to a page actually retrieved.
- Similarity arithmetic recomputed.
- Verdict consistent with the highest score and per-claim table.
- ≥3 search rounds logged before any "novel" verdict.
- Reading list ≤8 items.