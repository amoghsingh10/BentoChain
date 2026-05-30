# 🍱🔗 BentoChain: Voice-Enabled LangChain Agent with BentoML

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/BentoML-1.0.18-green?style=for-the-badge&logo=bentoml&logoColor=white" alt="BentoML">
  <img src="https://img.shields.io/badge/LangChain-🦜%EF%B8%8F🔗-orange?style=for-the-badge" alt="LangChain">
  <img src="https://img.shields.io/badge/Gradio-3.27.0-coral?style=for-the-badge" alt="Gradio">
  <img src="https://img.shields.io/badge/HuggingFace-Transformers-yellow?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face">
</div>

<br />

BentoChain is a state-of-the-art, voice-powered AI agent. It combines the reasoning capabilities of **LangChain** agents with high-performance model serving from **BentoML**. This project serves as a complete blueprint for deploying multi-modal AI chatbots locally or in a production-ready cloud environment.

---

## 🌟 Key Features

* 🎙️ **Multi-Modal Interaction**: Communicates with you through both text messages and speech voice input/output.
* 🤖 **Smart Reasoning**: Utilizes a LangChain Conversational Agent with built-in memory and dynamic tool execution (e.g. Wikipedia search).
* ⚡ **High-Performance Serving**: Models are containerized and scaled dynamically as microservices using BentoML runners.
* 🎨 **Elegant Interface**: Powered by an intuitive and beautiful Gradio UI.

---

## 🏗️ Architecture Design

```mermaid
graph TD
    User([User Client]) <-->|Text / Audio| UI[Gradio Frontend App]
    UI <-->|HTTP / JSON| Svc[BentoML Service Gateway]
    Svc <-->|Audio Tensor| S2T[Speech-to-Text Runner <br/> OpenAI Whisper-Tiny]
    Svc <-->|Text| Agent[LangChain Agent <br/> LLM + Memory + Tools]
    Svc <-->|Audio Tensor| T2S[Text-to-Speech Runner <br/> SpeechT5 + HiFi-GAN]
```

---

## 🚀 Quick Start (Local Setup)

The environment has been fully pre-configured in a local Python virtual environment `.venv`. Follow the steps below to boot the system:

### 1. Clone & Set Up Environment
Ensure you are in the project root directory:
```bash
# Verify virtual environment exists
source .venv/bin/activate
```

### 2. Download and Register Models
Downloads and registers the pretrained Speech-to-Text (`whisper-tiny`) and Text-to-Speech (`speecht5_tts` & `speecht5_hifigan`) models into the local BentoML model registry:
```bash
python train.py
```

### 3. Run the BentoML Server
Start the development server:
```bash
bentoml serve service.py:svc --reload
```

---

## 🌐 Endpoints

Once the server is booted, the following local endpoints will be active:

| Endpoint | Protocol | Description | URL |
| :--- | :--- | :--- | :--- |
| **Gradio Chatbot UI** | HTTP/HTML | The interactive user UI chatbot | [http://localhost:3000/chatbot](http://localhost:3000/chatbot) |
| **OpenAPI Docs** | HTTP/JSON | The Swagger documentation for APIs | [http://localhost:3000](http://localhost:3000) |
| **Metrics** | Prometheus | Realtime service metrics | [http://localhost:3000/metrics](http://localhost:3000/metrics) |

---

## 🛡️ Production Deployment

BentoML makes containerization and production deployment incredibly straightforward:

### Build Bento Artifact
```bash
bentoml build
```

### Containerize with Docker
```bash
bentoml containerize voicegpt:latest
```

### Push to BentoCloud
```bash
bentoml push voicegpt:latest
```

---
<div align="center">
  <sub>Built with ❤️ by BentoML & LangChain communities</sub>
</div>
