<h1 align="center">Hey <img src="https://raw.githubusercontent.com/SP-XD/SP-XD/refs/heads/main/images/Developer.gif" height="30px" width="30px" alt="Developer"> I'm Mazen Ahmed</h1>

<img src="https://i.pinimg.com/originals/42/b4/22/42b4229a9ec3145edaa895b2415dd720.gif" alt="Mazen Ahmed profile banner" width="100%" />

## 📌 About Me

- 🎓 Third-year B.Sc. **Computer Science & Artificial Intelligence** student (**Data Science & AI** track) at **Zewail City of Science and Technology** (Giza, Egypt).
- 🎯 Targeting **AI Engineering** and **Data Science** internships: building, evaluating, and deploying deep learning, NLP / IR & grounded RAG, and full-stack AI systems.
- 🏆 Student Project Manager for the **Zewail City Alumni Association (ZCAA)** Alumni Directory & ZC-Network portal | **IBM Data Analysis Certification**.

## 🚀 Featured Projects

| Project | Overview | Verified Metrics & Stack |
| :--- | :--- | :--- |
| **[SigVerify](https://github.com/mezoo191/SigVerify)**<br><sub>Offline Handwritten Signature Verification</sub> | Writer-independent 3-shot `MobileNetV2` embedder (709K params, dual ink-gated spatial heads, 1600-D embedding) trained on writer-disjoint CEDAR & BHSig260 (315 writers) and deployed in a native Android app with Python-vs-Android parity tests. | **2.66 MB FP32 TFLite** (`8.10e-5` max parity diff); **9.08% EER / 0.9680 ROC-AUC / 91.19% accuracy** combined (**10.88% skilled EER**, **7.17% Hindi EER**) across 48 unseen real-paper writers.<br>`TensorFlow` `TFLite` `Kotlin` `Jetpack Compose` |
| **[News Search Engine](https://github.com/mezoo191/Data-Mining-IR)**<br><sub>Hybrid IR & Grounded RAG System</sub> | Hybrid lexical and semantic retrieval engine over **209,527 news articles** (inverted index, BM25, TF-IDF, Rocchio feedback, dense BERT `all-MiniLM-L6-v2`, RRF) extended with a tool-calling **grounded RAG (`POST /api/ask`)** layer featuring pre-LLM score gating, fail-closed citation verification, and citation cards. | Single-digit ms lexical search; **40-case RAG eval** (`gemini-2.5-flash`: **92.5% refusal acc**, **100% Recall@5**, **100% post-gate citation validity**, lifting fault-injection validity from **52.4% → 100%**); **61 `pytest` tests**.<br>`Python` `FastAPI` `RAG` `React` `Vite` `Docker` |
| **[Deep Learning from First Principles](https://github.com/mezoo191/Neural-Network-From-Scratch)**<br><sub>Vectorized MLP in NumPy vs. Keras</sub> | Arbitrary-depth `float32`/`float64`-safe MLP built from scratch in pure NumPy and audited numerically against Keras. | Two-sided finite-difference gradient check (`<= 1.8e-10` error), 1-step SGD/loss parity vs. Keras (`< 1e-7` param diff), 5-seed Iris & 10-class MNIST match (**95.03% ± 0.41%** vs. **94.66% ± 0.40%**), and **34.6×** stronger initial gradient norm for BCE over MSE on Sigmoid.<br>`Python` `NumPy` `TensorFlow` `Keras` |
| **[AI Prompt Library & Workbench](https://github.com/ebrahim-rabie/AI-Prompt-Library-Workbench)** *(In Progress)*<br><sub>Full-Stack Prompt Engineering Workbench</sub> | Collaborative prompt management platform featuring RBAC, draft locking, version history, and rule-based prompt review. | Relational schema and backend workflow for iterative prompt engineering.<br>`Python` `Flask` `SQLAlchemy` `PostgreSQL` `SQLite` |

## 🛠️ Languages & Tools

> ## Programming Languages
<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="C++" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/csharp/csharp-original.svg" alt="C#" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/kotlin/kotlin-original.svg" alt="Kotlin" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azuresqldatabase/azuresqldatabase-original.svg" alt="SQL" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="48" height="48" style="margin: 4px;" />
</p>

> ## AI, Deep Learning & Data Science
<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" alt="PyTorch" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/keras/keras-original.svg" alt="Keras" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" alt="Scikit-learn" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" alt="NumPy" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" alt="Pandas" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/opencv/opencv-original.svg" alt="OpenCV" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/matplotlib/matplotlib-original.svg" alt="Matplotlib" width="48" height="48" style="margin: 4px;" />
</p>

> ## Backend, Web & Mobile
<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="FastAPI" width="48" height="48" style="margin: 4px;" />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/flask/ffffff" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/devicons/devicon/master/icons/flask/flask-original.svg" />
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flask/flask-original.svg" alt="Flask" width="48" height="48" style="margin: 4px;" />
  </picture>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" alt="React" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vitejs/vitejs-original.svg" alt="Vite" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/android/android-original.svg" alt="Android" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jetpackcompose/jetpackcompose-original.svg" alt="Jetpack Compose" width="48" height="48" style="margin: 4px;" />
</p>

> ## Databases
<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/microsoftsqlserver/microsoftsqlserver-original.svg" alt="Microsoft SQL Server" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sqlite/sqlite-original.svg" alt="SQLite" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original.svg" alt="MongoDB" width="48" height="48" style="margin: 4px;" />
</p>

> ## DevOps & Tools
<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" alt="Docker" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="Git" width="48" height="48" style="margin: 4px;" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vscode/vscode-original.svg" alt="VS Code" width="48" height="48" style="margin: 4px;" />
</p>

## 🔗 Connect with Me

<p align="center">
  <a href="https://www.linkedin.com/in/mazen-ahmed-eg" target="_blank"><img src="https://raw.githubusercontent.com/gauravghongde/social-icons/9d939e1c5b7ea4a24ac39c3e4631970c0aa1b920/SVG/Color/LinkedIN.svg" alt="LinkedIn" width="40" height="40" style="margin: 0 8px;" /></a>
  <a href="mailto:mazen.mohammed.ict@gmail.com"><img src="https://raw.githubusercontent.com/gauravghongde/social-icons/9d939e1c5b7ea4a24ac39c3e4631970c0aa1b920/SVG/Color/Gmail.svg" alt="Email" width="40" height="40" style="margin: 0 8px;" /></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.gitskins.com/api/section/heatmap?username=mezoo191&theme=github-dark&mode=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/heatmap?username=mezoo191&theme=github-light&mode=light" />
    <img src="https://www.gitskins.com/api/section/heatmap?username=mezoo191&theme=github-dark&mode=dark" alt="Mazen Ahmed's GitHub Activity Heatmap" width="100%" />
  </picture>
</p>

<p align="center"><sub>Mazen Ahmed · Giza, Egypt</sub></p>
