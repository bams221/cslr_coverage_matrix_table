### 36(extra) — Artificial Intelligence Technologies for Sign Language

### 1. Paper identification

**Paper type:** Survey with a PRISMA-guided systematic literature search.  
**CSLR scope:** `Broader survey with substantive CSLR coverage`. **Include it in the matrix.** The survey covers capture, recognition, translation, and sign representation. Within that broader scope, §3.2.1 describes continuous-sign corpora, §4.1 analyzes methods for predicting ordered gloss sequences, and Table 2 compares their test-set word error rates (WER). [PDF p. 1, abstract] [PDF p. 3, §2] [PDF p. 6, §3.2.1] [PDF pp. 7–10, §4.1, Table 2]

The authors report **106 included records across all topics**. Their introduction separately groups earlier reviews by topic in references [3–11]. The 106 is neither a CSLR-study count nor a count of surveys compared. [PDF p. 2, §1] [PDF pp. 3–4, §2, Fig. 2]

I inspected all 25 PDF pages, including Figures 1–3, Tables 1–5, and the references. No embedded supplementary files were present. 36(extra)\_Artificial Intelligence Technologies for Sign Language.pdf

### 2. Table 1 — CSLR thematic coverage

| ID        | Title and DOI                                                                                                             | Publication year | Publication venue              | Languages corpora                                                                                               | Data acquisition methods | CSLR challenges | Manual and non-manual cues | Visual feature models | Temporal approaches | Alignment approaches | Learning strategies | Data augmentation | Language models | Generative models | Taxonomy | Applications | Ethical risks |
| --------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------- | ------------------------ | --------------- | -------------------------- | --------------------- | ------------------- | -------------------- | ------------------- | ----------------- | --------------- | ----------------- | -------- | ------------ | ------------- |
| 36(extra) | Artificial Intelligence Technologies for Sign Language. [10.3390/s21175843](https://doi.org/10.3390/s21175843) [PDF p. 1] | 2021 [PDF p. 1]  | _Sensors_, 21, 5843 [PDF p. 1] | Phoenix-2014, Phoenix-2014-T, BSL-1K, CSL, GRSL, GSL, CSL-500 (CSLR pretraining only) [PDF p. 6, §§3.2.1–3.2.2] | +                        | +               | +                          | +                     | +                   | +                    | −                   | + (uncertain)     | + (uncertain)   | +                 | −        | −            | −             |

### 3. Evidence and concerns report

**Identification fields.** `36(extra)` comes from the attached filename. The first-page title and citation block establish the title, DOI, year, and venue. [PDF p. 1, title and citation block]

**Languages corpora.** My count is **six corpora described as continuous-sign datasets, plus one isolated-sign corpus explicitly used to train CSLR models**. The seventh qualifies under the instruction to include corpora substantively described _in relation to CSLR_. Its role is marked in the matrix so it cannot be mistaken for a seventh continuous benchmark.

- **Phoenix-2014** — German Sign Language weather forecasts. The survey describes the signers, recording rate, and train/validation/test partitions, then compares CSLR methods on its test set. [PDF p. 6, §3.2.1] [PDF p. 10, Table 2]
- **Phoenix-2014-T** — An updated release with spoken-language translations. The authors explicitly identify it as suitable for both CSLR and SLT and give it a separate dataset row. Its dedicated results table reports translation scores. [PDF p. 6, §3.2.1] [PDF p. 7, Table 1] [PDF p. 14, Table 4]
- **BSL-1K** — British broadcast recordings with annotations derived from subtitles. The authors describe its segmentation use and explicitly classify it as CSLR. It qualifies through the dataset discussion even though it has no WER comparison in Table 2. [PDF p. 6, §3.2.1] [PDF p. 7, Table 1] [PDF p. 10, Table 2]
- **CSL** — Chinese Sign Language sentence recordings made under controlled conditions. **CSL Split 1** and **CSL Split 2** are evaluation splits of this corpus and count once. [PDF p. 6, §3.2.1] [PDF p. 10, Table 2]
- **GRSL** — Greek Sign Language recordings for home-care scenarios, with RGB, depth, and skeletal joints. The survey identifies the source as study [15]. [PDF p. 6, §3.2.1] [PDF p. 7, Table 1]
- **GSL** — A separate Greek Sign Language corpus from study [17], recorded with a RealSense D435 in public-service scenarios. It contains continuous and isolated recordings. **GSL SI** and **GSL SD** count as evaluations on the same corpus. [PDF p. 6, §3.2.1] [PDF p. 7, Table 1] [PDF p. 10, Table 2]
- **CSL-500** — The survey labels it ISLR and explains its specific role in CSLR: models learn visual features on its isolated glosses before fine-tuning on continuous **CSL**. No other isolated corpus in §3.2.2 receives an equally explicit CSLR training role. [PDF p. 6, §3.2.2] [PDF p. 7, Table 1]

**Data acquisition methods — +.** The authors describe a Kinect setup capturing RGB, depth, and skeleton data with hand and facial annotations for continuous and isolated recordings. They also identify the RealSense D435 used for GSL’s RGB-depth recordings and explain how sensor distance constrains capture. [PDF pp. 4–5, §3.1] [PDF p. 6, §3.2.1]

**CSLR challenges — +.** The survey explains why missing gloss start/end annotations make continuous recognition difficult. It traces one consequence through training: poor early alignments hinder feature-extractor fine-tuning and require further iterations. It also identifies large vocabularies and unseen test words as persistent difficulties. [PDF pp. 7–8, §4.1] [PDF p. 18, §7]

**Manual and non-manual cues — +.** The survey connects both cue types to continuous-data capture. Study [15] annotates hand and facial features in recordings that include continuous signing. The dataset discussion explains why resolution matters for small finger movements and facial expressions, and why signer variation matters for posture and expression. This supports coverage at the **capture and dataset level**. The survey does not establish a separate CSLR performance gain from facial cues. [PDF pp. 4–5, §3.1] [PDF p. 7, §3.2.3]

**Visual feature models — +.** The authors explain how two 2D-CNN streams extract spatial features from cropped hands and full frames before self-attention combines their information for CSLR. They also discuss the computational and pretraining demands of 3D-CNN feature extractors. [PDF p. 8, §4.1, study 47] [PDF p. 9, §4.1]

**Temporal approaches — +.** In study [39], temporal convolutions extract features over neighboring frames and a BLSTM models context across the entire sequence. In study [57], a hierarchy of temporal convolutions uses different receptive-field sizes to capture short- and long-term correlations. [PDF p. 8, §4.1, study 39] [PDF p. 9, §4.1, study 57]

**Alignment approaches — +.** Study [51] uses reinforcement learning to estimate gloss timestamps. Studies [58–59] use CTC alignments to assign clip-level pseudo-labels and compare decoding choices for filtering incorrect labels. These examples directly address how portions of a video are assigned to a gloss. [PDF pp. 8–9, §4.1, studies 51, 58–59]

**Learning strategies — −.** _Primary reason: other — dedicated subsection criterion unmet._ There is substantial material on iterative training, reinforcement learning, and pseudo-labelling, including convergence problems. It appears within the general **§4.1 Continuous Sign Language Recognition**. No section or subsection is devoted specifically to how CSLR models are trained. [PDF pp. 7–10, §§4.1–4.2]

**Data augmentation — + (uncertain).** Study [43] randomly drops frames from the input video, a concrete temporal transformation. The review reports improved recognition for a set of three stochastic mechanisms and warns that their randomness must be tuned. The uncertainty concerns the **benefit attributable to frame dropping alone**: the discussion also covers gradient stopping and hidden-state gloss modelling, without isolating the contribution of frame dropping. [PDF p. 8, §4.1, study 43]

**Language models — + (uncertain).** Study [54] models individual words and n-grams with two classifiers so that a sign can be recognized both individually and in linguistic context. Study [52] also uses an LSTM text encoder to model gloss dependencies and aligns its representations with video features. These are concrete uses of linguistic context in recognition. The uncertainty concerns terminology: the review describes a contextual classifier and a text encoder without explicitly identifying either as a standalone language model for decoding. [PDF p. 9, §4.1, studies 52, 54]

**Generative models — +.** **SLRGAN** is direct evidence. The review explains that its generative adversarial network evaluates the video encoder’s predictions and incorporates conversational context. Table 2 evaluates the method using **CSLR WER**, including on GSL SI and GSL SD. The separate video-synthesis GANs in §5.2 are unnecessary for this decision. [PDF p. 9, §4.1, study 53] [PDF p. 10, Table 2]

**Taxonomy — −.** _Primary reason: other — no table or figure classifies CSLR methods into approach families._ Table 2 groups results by **evaluation dataset**. Figure 1 maps sign-language technologies, and Figure 3 compares technologies and tasks. Although §4.1 discusses several architectural families in prose, the required CSLR classification table or figure is absent. [PDF p. 2, Fig. 1] [PDF pp. 8–10, §4.1, Table 2] [PDF p. 19, Fig. 3]

**Applications — −.** _Primary reason: not found after full-text inspection._ A production system explicitly performing continuous gloss-sequence recognition is **Not reported**. Table 5 lists implementations and operating systems, but the Hong Kong platform is limited to word-level translation, SL-ReDu uses isolated recognition, and the authors explicitly say the learner-feedback system [121] cannot perform continuous SLR. Sign-Speaker runs on a smartwatch, but the review does not establish production use of a CSLR stage. [PDF p. 5, §3.1, study 24] [PDF pp. 16–17, §6, Table 5]

**Ethical risks — −.** _Primary reason: not found after full-text inspection._ The authors discuss signer diversity in terms of recognition performance and describe publicly available datasets. Ethical analysis of restricted corpus access, participant consent, or signer-video privacy is **Not reported**. The informed-consent statement on p. 20 applies to the review itself. [PDF pp. 6–7, §3.2, Table 1] [PDF p. 20, Informed Consent Statement]
