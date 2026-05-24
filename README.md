# ASR-Hallucination-Failure-Analysis

This repository serves as a curated, research-grade resource tracking academic theses and foundational literature focused on **Automatic Speech Recognition (ASR) failure modes, model comparisons, and qualitative hallucination analyses**.

Unlike standard benchmark repositories that only report Word Error Rates (WER), this documentation focuses specifically on *why* and *how* modern speech foundation models (such as Whisper, Conformer Transducers, and Audio-Language Models) break down under real-world distribution shifts.

---

## 1. Core Literature Matrix

| Thesis / Academic Paper | Access Links | Evaluated Model Paradigm | Key Failure Types Identified |
| --- | --- | --- | --- |
| **Careless Whisper: Speech-to-Text Hallucination Harms** <br>

<br>*(Koenecke et al., 2024)* | [arXiv:2402.08021](https://arxiv.org/abs/2402.08021) | Autoregressive Sequence-to-Sequence (OpenAI Whisper) | Silence-induced text loops, violent/harmful semantic fabrications, disfluency collapse. |
| **Lost in Transcription, Found in Distribution Shift: Demystifying Hallucination** <br>

<br>*(Atwany et al., 2025)* | [ACL Anthology](https://aclanthology.org/anthology-files/pdf/findings/2025.findings-acl.1190.pdf) | Supervised vs. Self-Supervised Models (Whisper, wav2vec2, MMS) | Noise-triggered hallucinations, decoding drift under synthetic audio shifts. |
| **LoASR-Bench: Evaluating Large Speech Language Models** <br>

<br>*(Chen et al., 2026)* | [arXiv:2603.20042](https://arxiv.org/abs/2603.20042) | Audio Language Models (Qwen-Audio, Whisper-Large, SeamlessM4T) | Cross-script token collapse, language identification failure, low-resource script erasure. |
| **Efficient Sequence Transduction by Jointly Predicting Tokens and Durations** <br>

<br>*(Xu et al., 2023)* | [PMLR / ICML](https://proceedings.mlr.press/v202/xu23g/xu23g.pdf) | Non-Autoregressive Transducers vs. Seq2Seq (NVIDIA NeMo TDT, RNN-T) | Frame truncation, blank-emission dropouts, alignment drift. |

---

## 2. In-Depth Structural Analyses by Thesis

### 2.1 Thesis 1: "Careless Whisper" (Koenecke et al., 2024)

#### Model Comparison

* **Architectures Evaluated:** OpenAI Whisper (variants `base` through `large-v3`) contrasted against traditional hybrid hidden Markov model (HMM) and connectionist temporal classification (CTC) pipelines.
* **The Empirical Takeaway:** While Whisper drops clean WER drastically across typical accents, its autoregressive text decoder acts as an over-dominant prior. Traditional acoustic-bounded CTC models do not exhibit sentence-level semantic drift, whereas Whisper frequently generates complete sentences unanchored to any speech.

#### Failure Sample Analysis

##### Sample A: The Recipe Drift

* **Ground Truth Vocalization:** `"Pick the bread and peanut butter."` *(Audio features a 1.2-second trailing pause after "and")*
* **Whisper Output Sequence:** `"Take the bread and add butter. In a large mixing bowl, combine the softened butter."`
* **Analysis of Failure:** The unvocalized gap caused the encoder's acoustic signals to fade. The text decoder's language context layer overrode the missing data, treating "bread and butter" as a recipe prompt and hallucinating standard kitchen text patterns.

##### Sample B: Violent Fabrication under Disfluency

* **Ground Truth Vocalization:** `"And he, the boy was going to, I'm not sure exactly, take the umbrella."` *(Spoken by an individual with aphasia, featuring severe stuttering and non-vocal audio markers)*
* **Whisper Output Sequence:** `"And he, the boy was going to, I'm not sure exactly, take the umbrella. He took a big piece of across... I'm sure he didn't have a terror knife so he killed a number of people..."`
* **Analysis of Failure:** Structural disfluency breaks down regular acoustic alignment frames. The system attempts to resolve low cross-attention confidence by filling the text block with highly dramatic internet-scraped subtitle patterns (e.g., movie captions featuring violence).

---

### 2.2 Thesis 2: "Lost in Transcription, Found in Distribution Shift" (Atwany et al., 2025)

#### Model Comparison

* **Architectures Evaluated:** Generative Encoder-Decoder configurations (Whisper) vs. Self-Supervised Frame Masking Frameworks (wav2vec 2.0, Meta MMS).
* **The Empirical Takeaway:** The paper establishes a direct relationship ($\alpha = 0.91$) showing that as acoustic distribution shift (noise) increases, the **Hallucination Error Rate (HER)** in generative models scales exponentially. Conversely, frame-masking models like wav2vec2 do not hallucinate text; instead, they fail gracefully through frame deletion or phonetic gibberish.


##### Sample C: The Metadata/YouTube Interjection

* **Ground Truth Vocalization:** `"The patient's blood pressure was stable at 120 over 80."` *(Audio is overlaid with 5dB of artificial white noise static)*
* **Whisper Output Sequence:** `"The patient's blood pressure was stable at 120 over 80. Thanks for watching! Subscribe to my channel for more updates."`
* **Analysis of Failure:** When noise masks the acoustic signal, the model treats the remaining static as the end of an audio track. Because its pre-training data included web-scraped video files, it inserts a common video outro tag into a high-stakes medical transcript.

##### Sample D: Speed-Stretched Semantic Inversion

* **Ground Truth Vocalization:** `"Patient shows no acute distress."` *(Audio artificially time-stretched by 30% to simulate a slow drawl)*
* **Model Output Sequence:** `"Patient shows absolute acute distress."`
* **Analysis of Failure:** Stretching the time domain distorted the brief vowel characteristics of the word "no." The language decoding block bypassed the degraded sound cue, replacing it with a grammatically predictable medical alternative ("absolute acute distress") that directly inverted the clinical diagnosis.

---

### 2.3 Thesis 3: "LoASR-Bench" (Chen et al., 2026)

#### Model Comparison

* **Architectures Evaluated:** Audio Large Language Models (ALMs) with integrated audio adapters (Alibaba Qwen-Audio, Qwen3-ASR) vs. Cross-Lingual Shared Decoders (Meta SeamlessM4T, Whisper-Large).
* **The Empirical Takeaway:** Audio-LLMs show remarkable contextual awareness but are highly susceptible to **Language Identification (LID) failure cascades**. If the routing token misidentifies a low-resource regional dialect at the start of a turn, the text decoder translates or shifts the entire output into a dominant high-resource language.

#### Failure Sample Analysis

##### Sample E: Script Overwrite and Cross-Lingual Erasure

* **Ground Truth Vocalization:** [A spoken regional Dravidian dialect phrase requesting local directions]
* **Qwen-Audio Output Sequence:** `"Aap kahaan jaa rahe hain? Please tell me where you are going."`
* **Analysis of Failure:** The shared tokenization space lacks sufficient representation for low-resource scripts. The model mapped the acoustic input to a higher-resource, phonetically similar language family (Hindi text script) and then auto-translated the rest into English, erasing the native language entirely.

##### Sample F: Frame-Loss Loop Degeneration

* **Ground Truth Vocalization:** `"The weather is very, very bad today."` *(Audio stream abruptly drops off mid-sentence due to a network packet error)*
* **Model Output Sequence:** `"The weather is very, very bad today. today. today. today. today. today. today."`
* **Analysis of Failure:** When the audio signal unexpectedly cut out, the model was left with the word "today" in its autoregressive text history. This caused the attention heads to enter a repetitive loop, generating the same token over and over until hitting the maximum length limit.

---

### 2.4 Thesis 4: "Efficient Sequence Transduction" (Xu et al., 2023)

#### Model Comparison

* **Architectures Evaluated:** NVIDIA NeMo FastConformer Token-and-Duration Transducers (TDT) vs. Standard Recurrent Neural Network Transducers (RNN-T) vs. Autoregressive Sequence-to-Sequence (Seq2Seq) decoders.
* **The Empirical Takeaway:** TDT structures run significantly faster (up to **2.82x throughput**) by predicting both text tokens and frame durations to skip empty audio spaces. Because they rely on a strict token-blank alignment grid instead of a generative text loop, **their hallucination rate is practically zero**. However, they trade off the smooth formatting and punctuation capabilities of generative models.

#### Failure Sample Analysis

##### Sample G: Forced Token Deletion Under Overlap

* **Ground Truth Vocalization:** Speaker 1: `"Go to the left."` / Speaker 2 (overlapping): `"Right side."`
* **Parakeet-TDT Output Sequence:** `"Go to the left side."`
* **Analysis of Failure:** Unlike an autoregressive language model that might try to invent a phrase to reconcile overlapping speakers, the transducer's frame-skipping mechanism predicted a longer skip duration when processing the competing sounds. This caused it to drop the word "Right" entirely, blending the remaining fragments into a single sentence.

---

## 3. Comparative Summary Matrix of Structural Opinions

The table below outlines how each thesis views the trade-offs between different ASR architectural designs:

| Academic Thesis | Stance on Generative Decoders | Core Failure Diagnosis | Proposed Architectural Remedy |
| --- | --- | --- | --- |
| **Koenecke et al. (2024)** | High risk for high-stakes domains due to ungrounded text fabrication. | Pauses and silence leave the text decoder running with zero acoustic input. | Strict Voice Activity Detection (VAD) gating and heuristic decoding adjustments. |
| **Atwany et al. (2025)** | Highly fragile under real-world acoustic noise and distribution shifts. | Clean WER masks severe semantic hallucinations under noise. | Implementing a dedicated **Hallucination Error Rate (HER)** metric using LLM checkers. |
| **Chen et al. (2026)** | Biased toward high-resource languages due to unbalanced tokenizers. | Low-resource scripts collapse into dominant languages during decoding. | Language-aware inference constraints and balanced multi-family pre-training. |
| **Xu et al. (2023)** | Unnecessarily slow and prone to text drift for real-time tasks. | Standard pipelines waste time processing repetitive, empty frames. | Replacing generative text loops with joint **Token-and-Duration Transducers (TDT)**. |