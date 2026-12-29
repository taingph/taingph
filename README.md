<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Tai Nguyen Phu, AI Engineer: RAG systems, AI agents and local-first tools">
</picture>

<!-- TODO: replace the four YOUR_... placeholders below with your own links. -->
<p align="center">
  <a href="https://tainguyenphu-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0b7f78?style=for-the-badge" alt="Portfolio"></a>
  <a href="YOUR_CV_URL"><img src="https://img.shields.io/badge/CV-b86200?style=for-the-badge" alt="CV"></a>
  <a href="https://www.linkedin.com/in/taingph2502/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:tainguyenphu2502@gmail.com"><img src="https://img.shields.io/badge/Email-33495f?style=for-the-badge" alt="Email"></a>
</p>

Hi, I'm **Tai Nguyen Phu** 👋

I'm an AI Engineer who turns machine learning research into practical, usable products. Backed by a strong foundation in machine learning and hands-on research experience, I focus on **LLM applications**, **RAG systems**, **AI agents** and **retrieval optimization**.

My work also reaches into document understanding, speech and computer vision, along with the engineering that brings it all together: data pipelines, model fine-tuning, evaluation, APIs and user interfaces.

🎓 MSc in Computer Science, University of Information Technology (VNU-HCM)<br>
📍 Ho Chi Minh City, Vietnam<br>
💼 Looking for an AI Engineer role

## Experience

<table>
  <tr>
    <th width="28%" align="left">Role</th>
    <th align="left">Highlights</th>
  </tr>
  <tr>
    <td valign="top"><b>Junior AI Engineer</b><br>724SOFTWARE<br><sub>Mar 2026 – Jun 2026</sub></td>
    <td valign="top">
      <ul>
        <li>Built core parts of an agentic RAG system for education with <b>LangGraph</b>, using <b>Langfuse</b> traces to diagnose failures.</li>
        <li>Developed OCR and layout pipelines for 70,000+ document images, from <b>VLM fine-tuning</b> to <b>vLLM</b> serving.</li>
        <li>Designed a polygon-aware fusion algorithm for multi-model text detection, improving F1 by 5–10% on complex layouts.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>AI Engineer Intern</b><br>CoverGo<br><sub>Sep 2025 – Feb 2026</sub></td>
    <td valign="top">
      <ul>
        <li>Reduced hallucinations in an internal RAG system with structured prompts and citation-grounded <b>Gemini</b> workflows.</li>
        <li>Built a <b>DSPy</b> prompt optimization pipeline that cut manual tuning for the engineering team.</li>
      </ul>
    </td>
  </tr>
</table>

## Research

<table>
  <tr>
    <th width="28%" align="left">Status</th>
    <th align="left">Topic</th>
  </tr>
  <tr>
    <td valign="top">🔬 <b>In progress</b><br><sub>Time series forecasting</sub></td>
    <td valign="top"><b>Decomposing and Reducing the Compounding Error of Kolmogorov–Arnold Networks in Recursive Multi-step Forecasting of Multivariate Time Series:</b> An Empirical Study on Raw Water Quality Data from the Saigon River</td>
  </tr>
</table>

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📄 <a href="https://github.com/taingph2502/PDFCraft">PDFCraft</a></h3>
      <p>A tool that lets AI agents translate English PDFs, scans included, into Vietnamese. It keeps the layout, equations and tables, and rejects drafts that drop an equation or citation.</p>
      <p><br><code>Python</code> <code>PyMuPDF</code> <code>RapidOCR</code> <code>ONNX&nbsp;Runtime</code> <code>NumPy</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🏠 <a href="https://github.com/taingph2502/Vietnam-GeoEstate-RAG">Vietnam GeoEstate RAG</a></h3>
      <p>Describe the home you want in Ho Chi Minh City in plain Vietnamese. It combines full-text, vector and graph search, then explains why each listing matched.</p>
      <p><br><code>Next.js</code> <code>TypeScript</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Neo4j</code> <code>Ollama</code> <code>Docker</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ <a href="https://github.com/taingph2502/Lightweight-Voice-Agent">Lightweight Voice Agent</a></h3>
      <p>A Vietnamese voice assistant that answers from your documents. Speech recognition, retrieval, LLM and speech synthesis all run locally on a 4 GB GPU.</p>
      <p><br><code>Qwen3</code> <code>Ollama</code> <code>BGE-M3</code> <code>VietNote&nbsp;ASR</code> <code>NghiTTS</code> <code>ONNX&nbsp;Runtime</code> <code>FastAPI</code> <code>Docker</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>💬 <a href="https://github.com/taingph2502/Manga-Scanlation-Workspace">Manga Scanlation Workspace</a></h3>
      <p>A local workspace for translating Japanese manga into Vietnamese or English. AI drafts every step from OCR to typesetting, and a person approves the result.</p>
      <p><br><code>PaddleOCR-VL</code> <code>Qwen3</code> <code>Ollama</code> <code>PyTorch</code> <code>ONNX&nbsp;Runtime</code> <code>FastAPI</code> <code>React</code> <code>TypeScript</code></p>
    </td>
  </tr>
</table>

### More to explore

| Project | What it does |
| :-- | :-- |
| ⚖️ [Vietnamese Legal RAG](https://github.com/taingph2502/Vietnamese-Legal-RAG-System) | Answers Vietnamese legal questions with a fine-tuned retriever, reranker and Gemma 4 · [demo](https://huggingface.co/spaces/YuITC/Vietnamese-Legal-Doc-Retrieval) |
| 🧠 [Meta-Agentic RAG](https://github.com/taingph2502/Meta-Agentic-RAG) | Diagnoses weak answers to multi-hop questions, then retrieves again or rewrites |
| 🩺 [Carotid Plaque Detection](https://github.com/taingph2502/carotid-artery-atherosclerosis-detection) | Combines ultrasound images with clinical data, using Grad-CAM to show what the model saw |
| 📚 [Novel Verse AI](https://github.com/taingph2502/Novel-Verse-AI) | Translates Chinese web novels and lets you chat with the characters · [demo](https://novel-verse-ai.vercel.app) |
| 🎓 [TutorDesk](https://github.com/taingph2502/TutorDesk) | Turns approved study material into lessons with citations |

## Tools I use

**Models and retrieval**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langgraph&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

**Apps and data**<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=taingph2502&theme=github_dark">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=taingph2502&theme=github" width="100%" alt="Contribution activity over the past year">
</picture>
