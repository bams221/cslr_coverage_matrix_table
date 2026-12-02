# CSLR Survey Extraction and Thematic Coverage Assessment

## Role and objective

You are a senior computer vision researcher specializing in **Continuous Sign Language Recognition (CSLR)**.

Analyze **attached PDF** to produce consistently coded comparison table.

## Sources, terminology, and evidence

- Use **only the attached PDF**, including readable figures, tables, appendices, and supplementary content embedded in that PDF. Do not browse or use external knowledge to fill gaps.
- Inspect the entire accessible PDF before assigning final coverage decisions. Disclose unreadable, missing, or uninspected content; do not imply a complete inspection when one was not possible.
- Cite **1-based file page numbers** (first PDF page = 1), with section/table/figure identifiers where available: `[PDF p. 8, §4.2, Table 3]`.
- Support every substantive value, every qualifying corpus, and every positive thematic decision with a precise location and concise reasoning. Do not invent quotations, counts, names, dates, methods, or findings.
- Use `Not reported` when information is absent after adequate inspection.
- Write in English; preserve original technical names and acronyms.

### Task boundaries and initial classification

CSLR means recognition of **sequences of signs** (typically video-to-gloss sequences). Do not conflate it with isolated sign recognition (ISLR), sign language translation (SLT), or sign generation/production. Discussion of these neighboring tasks counts toward CSLR only if the paper explicitly establishes a relevant connection; flag uncertain attribution.

First identify the paper (e.g. **survey/review**, **original research**, **experimental study**, ...). Then classify CSLR scope as exactly one of:

1. `CSLR-focused`
2. `Broader survey with substantive CSLR coverage`
3. `CSLR mentions only`
4. `No CSLR coverage found`

Give a short rationale. If the paper is not a review and should not be placed in matrix table, state it explicitly with short explanation.

## Table 1 — CSLR thematic coverage

Create **one Markdown table with one data row**. Use these headers **verbatim and in this order**:

| Column                     | What to extract or assess                                                                                                                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ID                         | Relevant local ID of the study                                                                                                                                                                                                                      |
| Title and DOI              | Studie's title, DOI and URL                                                                                                                                                                                                                         |
| Publication year           | Year of publication                                                                                                                                                                                                                                 |
| Publication venue          | Name of the journal or conference in which the survey was published                                                                                                                                                                                 |
| Languages corpora          | List of distinct corpora substantively described or compared for CSLR. Write list, separated by comma                                                                                                                                               |
| Data acquisition methods   | Discusses how CSLR data are collected: recording devices or sensors, e.g. rgb camera, gloves, watches, sensors.                                                                                                                                     |
| CSLR challenges            | Identifies and discusses technical challenges specific to CSLR                                                                                                                                                                                      |
| Manual and non-manual cues | Discusses both manual cues - handshape, orientation, location, and movement - and non-manual cues—facial expression, mouthing, head and body movements.                                                                                             |
| Visual feature models      | Discusses models for extracting visual features                                                                                                                                                                                                     |
| Temporal approaches        | Discusses methods to model sequences and motion (RNNs/LSTMs, temporal convolutions, transformers, or other approaches).                                                                                                                             |
| Alignment approaches       | Discusses approaches for temporal alignment between video frames and gloss sequences, segmentation.                                                                                                                                                 |
| Learning strategies        | The survey has a dedicated section or subsection explaining how CSLR models are trained.                                                                                                                                                            |
| Data augmentation          | Spatial/temporal transformations, and analysis of their benefits or limitations.                                                                                                                                                                    |
| Language models            | Discusses a concrete role of language models in CSLR recognition, decoding, correction, or training.                                                                                                                                                |
| Generative models          | Discusses generative models used in CSLR pipeline, such as diffusion models, deep generative models. Do not cofuse it with data augmentation column. Check `+` only when there are a information about generative models directly in CSLR pipeline. |
| Taxonomy                   | Provides an explicit classification of CSLR approaches into defined categories. Should include table or figure.                                                                                                                                     |
| Applications               | Lists available applications or systems using CSLR methods in production.                                                                                                                                                                           |
| Ethical risks              | Discusses ethical issues relevant to CSLR data or deployment, such as consent, video privacy, representational bias, etc. It should raise the problem of unavailability of some corpora and consent issues                                          |

### Corpus-counting protocol

- Include corpora **substantively described or compared in relation to CSLR**; exclude bibliography-only entries.
- Count each distinct corpus once.
- List the exact qualifying names with individual evidence references. Separate confirmed corpora from uncertain candidates; explain ambiguities about names, variants, or CSLR relevance.

### Thematic scoring protocol

Apply **binary `+` / `−`** decisions to the **all thematic columns from Data acquisition methods through Ethical risks**.

- `+` = **substantive CSLR coverage established:** meaningful explanation, synthesis, classification, comparison, dedicated section or discussion of a topic's role, trade-offs, limitations, or implications. A substantive comparison table may suffice without much prose. A cited method counts only if the review **analyzes its CSLR role**, not simply names it.
- `−` = **substantive CSLR coverage not established:** absent, passing mention/list, covered only for another task, or evidence insufficient. A heading, bibliography citation, or short descriptive list alone is not enough for `+`.
- For every `−`, specify one primary reason: `not found after full-text inspection`, `mentioned only`, `covered only for another task`, `ambiguous CSLR attribution`, or other.

In each thematic table cell, give only the **sign (+ or -)**; append `(uncertain)` if uncertain. Put detailed evidence and uncertainty in the report below.

## Required response structure

### Local ID, Title

### 1. Paper identification

Paper type; exact CSLR scope classification with brief rationale.

### 2. Table 1 — CSLR thematic coverage

One Markdown table using the exact Table 1 headers and order above.

### 3. Evidence and concerns report

Provide **one entry for each Table 1 topic, including Corpora**. Cross-reference shared evidence rather than copying it repeatedly. Be consice and write critical report without any fillers.

## Final consistency check

Before responding, ensure: all headers and their order match exactly; ID/title/link agree across tables; reported and independently counted totals are labeled and scope-preserving; included versus explicitly compared prior surveys are distinct; corpus names reconcile to the count; every `+` has substantive CSLR evidence; every `−` has a reason and provisional status where needed; and no ISLR, SLT, or sign-generation findings are silently reclassified as CSLR.
