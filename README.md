# 🗣️ A Silent Voice — Lipreading with Deep Learning

## 📘 Overview

**A Silent Voice** is a deep learning-based research project aimed at enhancing communication accessibility for the deaf and hearing-impaired community through **automated lipreading**.
Unlike traditional lipreading systems trained on clean and structured datasets, this study moves toward **real-world, live video scenarios**, addressing the challenges of noisy, imperfect conditions.

## 🔬 Methodology

### 🧩 Dataset

The study employs the **GRID Corpus** — a large-scale, sentence-level audiovisual dataset containing:

* **34,000 sentences** (≈ 28 hours of data)
* **34 speakers**, each with 1,000 sentences
* **Resolution:** 360×288 pixels @ 25 fps
* **Grammar structure:** Command → Colour → Preposition → Alphabet → Digit → Adverb

Example sentences:

> “bin green at B nine now”
> “place white by Q seven now”

Only **Speaker 1’s data (1,000 samples)** was used for model development.

---

### ⚙️ Preprocessing

Each video was processed into sequences of frames (75 frames/video).
Key steps:

1. **Frame Extraction:** Using OpenCV and FFmpeg at 25 fps.
2. **Face Detection & Cropping:** Isolate the mouth region.
3. **Grayscale Conversion & Normalization:** Rescale to 46×140×1 and standardize pixel values.
4. **Frame Sequencing:** Frames stored as GIFs at 10 fps.
5. **Text Alignment:** Convert target sentences to integer sequences for CTC-based training.

Train/Test Split: **450 videos for training**, remainder for testing.

---

### 🧩 Model Architecture

The system integrates **Spatiotemporal CNN (STCNN)** and **Bidirectional LSTM (Bi-LSTM)** for end-to-end sentence-level lipreading.

#### 🔸 Spatiotemporal CNN (STCNN)

* Extracts spatial (lip shape) and temporal (motion) features.
* 3 convolutional layers with 3×3×3 kernels and ReLU activations.
* 3D MaxPooling applied after each convolution.
* Output flattened via **TimeDistributed** layers to preserve sequence information.

#### 🔸 Bi-Directional LSTM

* Captures temporal dependencies in both forward and backward directions.
* Two stacked Bi-LSTM layers used.
* Orthogonal weight initialization prevents gradient instability.
* Final **Dense + Softmax** layer outputs per-frame character probabilities.

#### 🔸 Connectionist Temporal Classification (CTC) Loss

* Enables end-to-end training without frame-level alignment.
* Dynamically aligns predicted and target sequences.
* Ideal for variable-length video-to-text mapping.

---

## 📊 Results

| Method                          | Word Error Rate (WER %) |
| ------------------------------- | ----------------------- |
| Hearing-Impaired Person (avg)   | 47.7                    |
| Baseline 2D Model               | 26.7                    |
| LipNet                          | **11.4**                |
| **A Silent Voice (This Study)** | **14.4**                |

Additional Metrics:

* **Mean Sentence Error Rate (SER):** 6.06%
* Demonstrated improved accuracy over human lipreaders and stable generalization across speakers.

---

## 💡 Key Findings

* Integration of **CTC loss** and **STCNN + Bi-LSTM** architecture enables accurate end-to-end lipreading.
* The model generalizes well on structured datasets and outperforms average human lipreaders.
* Limitations include the absence of real-time inference and reduced performance in noisy, unconstrained environments.

---

## 🚧 Limitations & Future Work

Challenges and planned improvements include:

* ⏱️ Real-time deployment and reduced inference latency.
* 🌍 Training on more diverse and noisy real-world datasets.
* 🧩 Speaker adaptation for personalized lipreading.
* 🔊 Exploring **multimodal fusion** (visual + audio cues).
* 💡 Extending beyond sentence-level structured speech to natural conversation.

---

## 🧰 Tools & Libraries

* **Python**, **TensorFlow/Keras**
* **OpenCV**, **FFmpeg**, **ImageIO**
* **NumPy**, **Matplotlib**, **Scikit-learn**

---

## 🧑‍💻 Authors

**Bennett University, School of CSET (SCSET)**

* **Anika Sharma** – [e22cseu0191@bennett.edu.in](mailto:e22cseu0191@bennett.edu.in)
* **Mannat Aggarwal** – [e22cseu0188@bennett.edu.in](mailto:e22cseu0188@bennett.edu.in)
* **Satyam** – [e22cseu0192@bennett.edu.in](mailto:e22cseu0192@bennett.edu.in)

---

## 📚 References

Key sources include:

* LipNet: End-to-End Sentence-Level Lipreading — *Assael et al., 2016*
* Deep Lip Reading: *Afouras et al., 2018*
* DenseNet + resBiLSTM — *Chen et al., 2020*
* Efficient-GhostNet + GRU — *Zhang & Lu, 2021*
* Lip Reading Sentences in the Wild — *Chung et al., 2017*

---

If you use or reference this work, please cite:

> Aggarwal, M., Sharma, A., & Satyam. *A Silent Voice: A Deep Learning Approach for Real-Time Lipreading*. Bennett University, 2025.

---

Would you like me to tailor this README for **GitHub (with Markdown badges, installation guide, and usage instructions)** or for a **research repository / university submission** style (clean academic formatting)?
