<h1 align="center">Abdur Rehman Shafqat</h1>
<h3 align="center">AI Engineer — production computer vision, edge deployment, and applied LLM systems</h3>

<p align="center">
  <a href="https://linkedin.com/in/abdurehmanshafqat"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

---

I build computer vision systems that run on factory floors, not in notebooks. Currently an AI Engineer at
**ThingTrax**, where I ship real-time detection, tracking, and OCR pipelines to manufacturing clients in food
& beverage, packaging, and plastics — running on GigE cameras and NVIDIA Jetson edge hardware.

**What that looks like in practice:**

- Cut end-to-end decision latency **57% (30 ms → 13 ms)** on a detection + OCR + reject pipeline
- Raised positioning accuracy **75% → 95%** by moving from axis-aligned boxes to OBB + instance segmentation
- Tuned and debugged multi-object trackers in production — ByteTrack, SORT, and centroid-based
- Built zero-downtime GPU model hot-swapping across live camera processes
- Deployed and optimized models on Jetson AGX Xavier / Orin with CUDA and TensorRT

Lately I've been working outward from vision into applied LLM systems — RAG architecture, vector search,
agentic workflows, and the evaluation tooling that keeps them honest.

---

### 🔧 What I work with

**Vision** — YOLO (v8/v11/YOLOE) · OBB · Instance segmentation · OpenCV · PaddleOCR / RapidOCR
**Tracking** — ByteTrack · SORT · Centroid tracking · Multi-object tracking & line-crossing counting
**Edge & Deploy** — NVIDIA Jetson (AGX Xavier, Orin) · TensorRT · CUDA · ONNX · Docker · Linux · systemd
**ML** — PyTorch · TensorFlow · scikit-learn · NumPy · Pandas
**LLM & RAG** — LLM APIs · Retrieval-Augmented Generation · Vector databases · Agentic workflows · Evals
**Backend & Data** — Python · FastAPI · Flask · REST · MongoDB · SQL · AWS S3 · Azure IoT Hub
**Hardware** — Arduino · Industrial PLCs in C (Crouzet, Arduino Opta) · MQTT / EMQX · GigE cameras

---

### 📌 Selected work

| Project | What it does |
|---|---|
| **Zero-Shot Detection & Counting** | YOLOE visual-prompt detection + ByteTrack line-crossing counting — draw one box, count in real time, no training run |
| **Label Validation + ERP** | Detection + OCR pipeline validating labels on the line, driving automatic rejection, bidirectionally synced with an ERP |
| **ERP Anomaly Detection (RAG)** | Production data embedded into a vector DB and queried in natural language to surface manufacturing variance |
| **DocSense** *(in progress)* | RAG over industrial technical documentation — chunking strategy, retrieval tuning, and an evaluation harness |
| **Market Briefing Agent** | Daily pre-market analysis agent (LLM API + Telegram) running at ~$2–3/month |

---

### 🌱 Currently

- Digging into model optimization, tracking algorithms, and edge inference performance
- Building out RAG evaluation tooling — measuring grounding, not vibes
- Open to collaborating on **computer vision** and **edge AI** projects

**Ask me about:** PaddleOCR quirks, tracker tuning, or why your Jetson pipeline is slower than your laptop.

---

<p align="center">
  <a href="mailto:abdurrehmanshafqat311@gmail.com">abdurrehmanshafqat311@gmail.com</a>
</p>
