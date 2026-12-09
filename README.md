<!--
  Profile owner: @mezoo191 (Mazen Ahmed)
  Review triggers: new flagship repo pushed (update SigVerify & First-Principles MLP links), internship start/end, graduation
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Mazen Ahmed, CS and AI undergraduate at Zewail City focusing on Applied Deep Learning, Information Retrieval, and On-Device ML" src="./assets/banner-dark.svg" width="100%" />
</picture>

Third-year B.Sc. Computer Science and Artificial Intelligence student (Data Science and AI track) at **Zewail City of Science and Technology**, based in Giza, Egypt. I build and verify applied deep learning, hybrid information retrieval, and on-device mobile ML systems, and I am looking for **AI Engineering** and **Data Science** internships.

**[Email](mailto:mazen.mohammed.ict@gmail.com)** | **[LinkedIn](https://www.linkedin.com/in/mazen-ahmed-eg)** | **[Repositories](https://github.com/mezoo191?tab=repositories)**

## Featured projects

<!-- TODO: Replace plain bold titles with repo links once SigVerify, Deep Learning from First Principles, and AI Prompt Library & Workbench are public -->

| Project | What it does | Verified metrics and stack |
| :--- | :--- | :--- |
| **SigVerify** *(repo link pending)* | Writer-independent 3-shot offline handwritten signature verification system deployed natively on Android. | Dual ink-gated MobileNetV2 embedder (709K params, 1600-D) trained on writer-disjoint CEDAR and BHSig260; FP32 TFLite export (2.66 MB, `8.10e-5` max parity diff) with Python-vs-Android parity tests. `PyTorch` `TFLite` `Kotlin` `Jetpack Compose` |
| **[News Search Engine](https://github.com/mezoo191/Data-Mining-IR)** | From-scratch hybrid lexical and semantic search engine over 209,527 news articles behind one API and web UI. | Hand-built inverted index, BM25 (~6 ms lexical latency), TF-IDF, Rocchio relevance feedback, BERT (`all-MiniLM-L6-v2`) dense search, and Reciprocal Rank Fusion; 39 `pytest` tests. `Python` `FastAPI` `React` `Vite` `Docker` |
| **Deep Learning from First Principles** *(repo link pending)* | Arbitrary-depth `float32`/`float64`-safe vectorized MLP implemented from scratch in NumPy and audited against Keras. | Two-sided finite-difference gradient check (`<= 1.8e-10` max relative error), 1-step SGD/loss parity vs. Keras (`< 1e-7` param diff), 5-seed MNIST match (95.03% ± 0.41% vs. 94.66% ± 0.40%), and 34.6x stronger initial gradient norm for BCE over MSE on Sigmoid. `Python` `NumPy` `TensorFlow/Keras` |
| **AI Prompt Library & Workbench** *(in progress, Dec 2026)* | Full-stack prompt engineering workbench with role-based access control, draft locking, version history, and rule-based review. | Relational schema and backend workflow built for collaborative prompt iteration. `Python` `Flask` `SQLAlchemy` `PostgreSQL` `SQLite` |

## Technical stack

| Area | Tools and technologies |
| :--- | :--- |
| **AI, ML and NLP** | PyTorch, TensorFlow, Keras, TensorFlow Lite, Scikit-learn, NumPy, Pandas, OpenCV, NLTK, BERT / Sentence-Transformers, Matplotlib, Seaborn |
| **Languages and data** | Python, SQL (PostgreSQL, SQL Server, SQLite), Kotlin, C++, C# |
| **Backend, mobile and tooling** | FastAPI, Flask, SQLAlchemy, Jetpack Compose (Android), React, Vite, Docker, Git, GitHub, Linux / WSL2 |

## Leadership and credentials

- Student Project Manager for the **Zewail City Alumni Association (ZCAA)** Alumni Directory and ZC-Network portal.
- **IBM Data Analysis Certification**.

## Contact

Reach out about **AI Engineering** or **Data Science** internships by email at **[mazen.mohammed.ict@gmail.com](mailto:mazen.mohammed.ict@gmail.com)** or on **[LinkedIn](https://www.linkedin.com/in/mazen-ahmed-eg)**.
