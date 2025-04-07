# Speaker Diarization using pyannote-audio

**pyannote-audio** is an open-source toolkit built on PyTorch for speaker diarization, developed by the Multispeech team at Inria. It provides pre-trained models and pipelines to perform accurate and efficient speaker diarization — answering the key question: *"Who spoke when?"*

---

## 🔍 Framework Overview

The pyannote-audio pipeline typically involves the following components:

### 1. **Voice Activity Detection (VAD)**  
- Identifies segments of the audio that contain human speech  
- Filters out non-speech regions to focus processing only on relevant parts  

### 2. **Speaker Embedding Extraction**  
- Extracts speaker embeddings from the speech segments  
- Each embedding represents a short speech snippet in a speaker-discriminative space  

### 3. **Clustering**  
- Clusters speaker embeddings to assign speaker labels  
- Determines the number of unique speakers automatically or with a specified value  

---

## ⚙️ Functionality

- **Speech Activity Detection**: Pinpoints where speech occurs  
- **Speaker Embedding**: Captures voice characteristics for comparison  
- **Speaker Clustering**: Groups similar embeddings into speaker-specific clusters  
- **Diarization**: Combines all steps to label audio timeline with speaker segments  

---

## ✅ Key Advantages

- **Pre-trained Models**: Easy-to-use models trained on large datasets  
- **Plug-and-Play Pipeline**: Minimal setup for complete diarization  
- **High Accuracy**: Strong performance in multi-speaker scenarios  
- **Customizable**: Can be fine-tuned on your own dataset if needed  

---

