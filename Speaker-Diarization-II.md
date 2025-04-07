 # SLIDAR: Sliding-Window Diarization-Augmented Recognition

**SLIDAR** (Sliding-Window Diarization-Augmented Recognition) is a modern framework designed to jointly perform **speaker diarization (SD)** and **automatic speech recognition (ASR)**. It efficiently addresses the core problem of determining *“who spoke what, when”* in multi-speaker audio, supporting variable-length recordings and any number of speakers.

---

## 🔍 Framework Overview

SLIDAR works in two key stages:

### 1. Local Processing with Sliding Windows  
- The audio is split into overlapping segments using a sliding window technique.  
- Each segment is processed by an **end-to-end diarization-augmented speech transcription (E2E DAST)** model.  
- The model outputs:
  - Transcriptions  
  - Speaker diarization information  
  - Speaker embeddings  

### 2. Global Aggregation  
- Outputs from all windows are combined by clustering speaker embeddings.  
- This process assigns **global speaker identities**, resulting in a unified transcription with speaker labels.

---

## 🧠 Model Architecture

- Built on an **encoder-decoder** architecture  
- Incorporates:
  - **Serialized output training**: Jointly learns transcription and speaker labeling  
  - **Whisper-style prompting**: Provides contextual cues to improve accuracy  

---

## ⚙️ Functionality

- **Speaker Diarization (SD):** Identifies speaker boundaries and attributes speech segments to individual speakers  
- **Automatic Speech Recognition (ASR):** Transcribes spoken language into text  

---

## ✅ Key Advantages

- **Scalability:** Handles variable-length audio and any number of speakers  
- **Unified Workflow:** Combines SD and ASR into a single framework  
- **Enhanced Accuracy:** Advanced training methods boost diarization and transcription precision  
- **Simplified Pipeline:** No need for separate SD and ASR modules  

---

---

## 🔄 Summary

SLIDAR, through the E2E DAST approach, offers a robust and scalable solution for transcribing multi-speaker audio with speaker attribution. It simplifies the speech processing pipeline and improves overall accuracy—making it a significant step forward in real-world ASR systems.

---

## 🧾 SLIDAR Algorithm (Pseudocode)

```python
Input: Audio recording A
Output: Transcription T with speaker labels

1. Divide audio A into overlapping segments {W1, W2, ..., Wn} using a sliding window

2. For each segment Wi:
   a. Use E2E DAST model to generate:
      - Transcript ti
      - Speaker labels si
      - Speaker embeddings ei

3. Aggregate outputs from all windows:
   a. Cluster embeddings {e1, e2, ..., en} to assign global speaker identities
   b. Merge transcriptions {t1, t2, ..., tn} with speaker identities

4. Return final transcription T with global speaker attributions
