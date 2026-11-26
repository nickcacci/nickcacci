# Hi, I'm Nicolò Cacciola 👋

**M.Sc. Computer Science Student** @ **University of Catania (DMI)** *(B.Sc. in Computer Science, UniCT)*.  
I build end-to-end **AI**, **data**, and **software** systems — often turning unconventional ideas (like internet memes and AI party games) into real engineering projects.

---

## 🎓 Thesis Spotlight — [MEMES](https://github.com/nickcacci/MEMES)

> **Multimodal AI · Vision-Language Models · Vector Search** — *B.Sc. Thesis, University of Catania*

Modular platform to ingest, semantically enrich, and explore internet memes across text and image modalities (evolution of `hypermeme`).

- **Vision-LLMs:** Swappable pipeline comparing local **Ollama** VLMs (`Llama 3.2 Vision`, `LLaVA-Phi3`, `Moondream2`, `MiniCPM-V`) and **Gemini 2.0 Flash** with **Pydantic** structured JSON outputs.
- **Vector Retrieval:** Shared **OpenCLIP (`ViT-B-32`)** image/text embeddings indexed in **Elasticsearch** (`dense_vector`), with Reddit/KYM scrapers, **Docker**, **Kibana**, and a **Streamlit** semantic & reverse-image search app.
- **Evaluation:** Benchmarked on **MemeCap** (`n=100`): **`0.62`** mean LLM–human caption cosine similarity; **`0.40`** LLM vs. **`0.35`** human image–text alignment.

---

## 🚀 Projects by Domain

- **🧠 Deep Learning & Computer Vision — [GTSRB Classification](https://github.com/nickcacci/unict-ml-year-25-nickcacciola)** *(M.Sc. ML)*  
  Custom CNN (`MiniAlexNet`) vs. `ResNet-18` feature extraction on GTSRB (43 classes, 50k+ images): **94.69% Test Accuracy** and **99.01% Top-5** (+14.7 pp), with modular **PyTorch**, CLI, **TensorBoard**, and a **Streamlit** demo.

- **⚡ Big Data & Real-Time Streaming — [hypermeme](https://github.com/nickcacci/hypermeme)** *(TAP)*  
  Containerized CPU/GPU streaming pipeline classifying Reddit memes live using **PRAW**, **BLIP**, **EasyOCR**, **Logstash**, **Kafka**, **Spark Streaming & MLlib**, **Elasticsearch**, and **Kibana**.

- **🛠️ Software Quality, Real-Time Web & GenAI — [pixAIt](https://github.com/nickcacci/pixAIt)** `🚧 WIP` *(SQPD, w/ [@ZGr3Y](https://github.com/ZGr3Y))*  
  Dual-screen multiplayer illustrated card game (**GitHub Pages** SPA + Dockerized **Python** WebSocket backend on `ghcr.io`) with AI bots & generative decks — designed around **GitHub Actions CI/CD**, **pytest** (≥90% cov), **Playwright** E2E, PR reviews, and `AGENTS.md`.

---

## 🧰 Stack

`Python` · `PyTorch` · `OpenCLIP` · `Ollama` · `Gemini` · `BLIP` · `EasyOCR` · `Pydantic` · `Kafka` · `Spark` · `Elasticsearch` · `Logstash` · `Kibana` · `Docker` · `GitHub Actions` · `Streamlit` · `pytest` · `Playwright`
