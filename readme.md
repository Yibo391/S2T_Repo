# Speech-to-Text (S2T) Documentation: SOTA Tools, Datasets, Quality Evaluation, and Failure Mode Analysis

This document provides a comprehensive overview of the State-of-the-Art (SOTA) landscape in Automatic Speech Recognition (ASR) and Speech-to-Text (S2T) technology. It outlines available SOTA models, standard datasets, non-intrusive evaluation tools (specifically DNSMOS), and a systematic breakdown of where modern systems fail, with a primary focus on the English language.

---

## 1. State-of-the-Art (SOTA) English S2T Tools

The S2T landscape is split between open-weight/open-source architectures and highly optimized proprietary APIs. Recent architectural trends have shifted heavily toward combining Conformer encoders with Large Language Model (LLM) decoders to leverage semantic-aware transcriptions.

### Open-Source / Open-Weight Models

*   **OpenAI Whisper (and variants):**
    *   **Whisper Large-v3 & Large-v3-Turbo:** The industry standard for zero-shot performance across multiple domains. Turbo uses a simplified decoder structure for accelerated inference.
    *   **Faster-Whisper:** A highly optimized CTranslate2 implementation of Whisper that achieves up to 4x speedups with reduced memory footprint through quantization (INT8/FP16).
    *   **Distil-Whisper:** A distilled, compressed version of Whisper that reduces parameter size and latency while retaining most of the baseline accuracy.
*   **NVIDIA Canary:**
    *   A highly accurate, multi-lingual Conformer-based model (1B parameters). It is highly competitive in general-domain accuracy, frequently outperforming Whisper on standard academic benchmarks like LibriSpeech.
*   **Alibaba Qwen-Audio:**
    *   A multi-task audio-language model based on the Qwen LLM, achieving strong general transcription capabilities through semantic-aware decoding.
*   **Meta SeamlessM4T v2:**
    *   A massive open-weight, multimodal speech model highly optimized for bilingual (English + translation) tasks and robust general transcription.
*   **Moonshine:**
    *   Optimized specifically for resource-constrained edge devices and mobile deployment, delivering fast real-time factors (RTFx) on CPU architecture.

### Proprietary / Commercial APIs

*   **Deepgram Nova-3:** Known for exceptionally low latency and high accuracy, specifically on conversational, fast-paced, or noisy audio. 
*   **Corti Symphony:** A clinical-grade ASR designed specifically for medical terminology and dictation, showing massive WER drops (down to ~1.4% in English) compared to standard models in highly specialized clinical settings.
*   **Gladia & AssemblyAI:** Highly scalable platforms that wrap Whisper-based architectures with production-ready pipelines including speaker diarization, word-level timestamps, and background noise filters.

---

## 2. Industry-Standard English Datasets

To evaluate or fine-tune English S2T models, different datasets are used depending on the complexity of the speech (read vs. spontaneous) and acoustic environment.

### A. Structured / Read Speech
*   **LibriSpeech (1,000 hours):** Derived from public-domain audiobooks (LibriVox project). This is the standard baseline benchmark for quiet, clean, and clearly articulated English.
*   **Multilingual LibriSpeech (MLS - English subset):** A massive extension of LibriSpeech containing over 2,000 hours of English audiobook readings, valuable for large-scale training.

### B. Spontaneous / Conversational Speech
*   **Mozilla Common Voice (v17/v18):** A crowdsourced dataset featuring a massive diversity of ages, genders, and international accents. It serves as an excellent intermediate proxy for real-world speech.
*   **Switchboard-1 / Fisher Corpus:** Hundreds of hours of spontaneous telephone conversations. Highly colloquial, with lower audio quality (8 kHz band-limited telephone speech).
*   **AMI Meeting Corpus (100 hours):** Recordings of business meetings containing natural turn-taking, overlapping talk, and ambient office noise.

### C. Robustness / Noisy Speech
*   **CHiME (CHiME-5 / CHiME-6 / CHiME-7):** Specifically recorded in noisy, real-world household and dinner party environments using array microphones. Highly challenging due to high noise-to-signal ratios (SNR) and overlapping chatter.

### D. Domain-Specific Speech
*   **Earnings-21 / Earnings-22:** Composed of earnings calls, featuring financial terminology, corporate jargon, and diverse global accents speaking in professional settings.

---

## 3. Evaluation & Quality Estimation Tools

Traditionally, S2T models are evaluated after transcription using lexical comparative metrics like **Word Error Rate (WER)** or **Character Error Rate (CER)**. However, analyzing why a model failed requires evaluating the *input acoustic quality* before transcription. 

### DNSMOS (Deep Noise Suppression Mean Opinion Score)

DNSMOS is a non-intrusive (no reference clean audio required) perceptual objective speech quality metric developed by Microsoft. It is widely used in S2T preprocessing pipelines to assess how acoustic degradation will impact downstream transcription quality.

DNSMOS utilizes a deep neural network trained on massive crowdsourced subjective human ratings (aligned with ITU-T P.808 / P.835). It outputs three key scores (from 1 to 5, where 5 is excellent):

1.  **SIG (Speech Quality):** Measures the naturalness, clarity, and level of distortion of the target speaker’s voice.
2.  **BAK (Background Noise):** Measures the conspicuousness of background noise. A high BAK score indicates background noise is effectively suppressed or absent.
3.  **OVL (Overall Quality):** An aggregate score reflecting the overall perceptual quality of the audio.

**Relevance to S2T Pipelines:**
By filtering incoming audio files through DNSMOS, systems can flag files with an OVL score $< 3.0$ or a SIG score $< 2.5$. Audio scoring below these thresholds is highly correlated with a dramatic spike in S2T Word Error Rates, allowing system architectures to route low-quality files to speech-enhancement front-ends or highlight them for manual review.

### Other Quality Metrics
*   **NISQA (Non-Intrusive Speech Quality Assessment):** Similar to DNSMOS but models multidimensional acoustic quality dimensions (e.g., predicting specific issues like network packet loss, clock drift, coloration, and codecs).
*   **PESQ / POLQA (Intrusive Metrics):** These require a reference "clean" audio signal to compare against the degraded version, making them less practical for evaluating unlabelled real-world speech inputs.

---

## 4. Failure Analysis: Where Modern S2T Systems Fail

While modern S2T models represent a major leap forward, empirical research identifies critical, predictable failure modes.

```
+-----------------------------------------------------------------------------------+
|                            COMMON S2T FAILURE MODES                               |
+--------------------------+----------------------------+---------------------------+
|      ACCENT BIAS         |       HALLUCINATIONS       |        DIARIZATION        |
|  Accents (e.g., Welsh,   |  Quiet zones, sighs, and   | Overlapping talk, dynamic |
|  Indian) spike error     | non-speech cause repetitive| conversational turns,     |
|     rates by 30%+.       |  meta-text loops in LLMs.  |  and dropouts in audio.   |
+--------------------------+----------------------------+---------------------------+
```

### 1. Accent & Dialect Bias
Modern models (particularly Whisper) exhibit significant performance disparities across English accents.
*   **The Issue:** Whisper is highly accurate for General American (GA) and Canadian accents. However, systematic studies (e.g., Graham & Roll, JASA) show that WER increases up to 30% for British regional accents (Welsh, Scottish, Northern English) and Australian English.
*   **L2 English Speakers:** The error rate scales significantly when dealing with non-native (L2) English speakers (e.g., Vietnamese, Thai, Indian accents). This happens because the acoustic models fail to align accented phonemes to standard token representations.

### 2. Hallucinations and Repetitions
LLM-based decoders (like those in Whisper and Qwen3-ASR) are prone to hallucinating text during non-speech segments.
*   **The Issue:** When encountering long silences, heavy background noise, or non-speech human sounds (breathing, gasping, coughing, laughing), Whisper's autoregressive decoder often falls into recursive loops. It may repeatedly hallucinate phrases like *"Thank you for watching,"* *"ubscrib-"*, or randomly generate text that mimics YouTube video metadata.
*   **Why it happens:** The model is trained to generate the most probable next token based on text context, occasionally overriding acoustic silence with semantic predictions.

### 3. Diarization, Overlapping Speech, and Dropped Words
*   **Overlapping Talk:** Standard ASR architectures process single-channel audio linearly. In multi-speaker, spontaneous environments (like the AMI corpus), when speakers talk simultaneously, the model will either entirely drop one speaker or merge both voices into a nonsensical sentence.
*   **Grammar Over-Correction:** Whisper's strong internal language model often tries to make transcribed speech sound grammatically perfect. In conversational English, it frequently deletes natural "filler words" (e.g., *um, uh, like*) and drops short, highly context-dependent utterances, reducing its acoustic fidelity.

### 4. Domain Jargon and Formatting
*   **Terminology:** General-purpose S2T systems struggle to transcribe specialized terminology accurately (e.g., medical diagnoses, legal citations, or code syntax).
*   **Numerical Formatting:** In clinical and financial settings, formatting discrepancies cause critical failures. E.g., a baseline Whisper model might transcribe a spoken medical dosage of "fifty-five milligrams" to "fifty five milligrams" or "55 mg" inconsistently, or mistranscribe "15,000" as "fifty thousand" under noisy conditions. Specialized models like Symphony solve this through conditioned token formatting, but general open-source models still fail.

---

## 5. Automated Evaluation Pipeline & Metrics (Implementation Overview)

To practically assess these failure modes and evaluate model performance, this project includes a robust local benchmarking pipeline (built in the provided Jupyter Notebook). The code downloads 300 test samples from five distinct English datasets (LibriSpeech, VoxPopuli, People's Speech, TEDLIUM, and FLEURS) and evaluates transcription accuracy against a baseline model (`openai/whisper-small`).

### Pipeline Execution Steps
1. **Dataset Preprocessing:** Automatically fetches the audio segments and aligns them to a standardized 16kHz mono format via formatting libraries like `soundfile` and `librosa`.
2. **ASR Inference:** Transcribes the audio locally using Hugging Face's explicit processor and generation APIs (`AutoModelForSpeechSeq2Seq`), ensuring tight control over the exact tensor inputs without relying on abstracted pipelines.
3. **Local Metric Calculation:** Computes multiple evaluation layers locally for each sample before grouping the results into a structured JSON (`evaluation_results.json`), breaking down the "best" and "worst" samples for easy failure-mode analysis.

### Executed Metrics Explained

#### 1. Lexical Accuracy Metrics
*   **WER (Word Error Rate):** The primary industry standard to track raw transcription correctness. Computed via the `evaluate/jiwer` library, it calculates the minimum word-level deletions, insertions, and substitutions required to match the ground truth.
*   **CER (Character Error Rate):** Operates under the same logic as WER but at the character level. This metric is extremely useful for identifying minor spelling mistakes, capitalization, or formatting errors common in clinical/numerical data.

#### 2. Semantic Metrics
*   **Semantic Similarity (SentenceTransformers):** Powered by the pre-trained `all-MiniLM-L6-v2` model, this leverages text embeddings to calculate the cosine similarity between the reference sentence and the hypothesis. Unlike WER, Semantic Similarity measures *meaning preservation*, making it an excellent modern proxy for LLM-based ASR engines that might harmlessly drop filler words or paraphrase but mathematically preserve the conversational intent.

#### 3. Acoustic Estimation Metrics
*   **SNR (Signal-to-Noise Ratio):** Calculated mathematically via Numpy analyzing the intrinsic signal power relative to variance.
*   **PESQ (Perceptual Evaluation of Speech Quality) & STOI (Short-Time Objective Intelligibility):** Implemented via `pesq` and `pystoi` libraries to estimate human auditory perception and intelligibility traits of the signal. *(Note: These are natively "intrusive" metrics that typically require a clean reference signal, unlike DNSMOS which is reference-free.)*