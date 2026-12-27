## Hi, I'm Sagar Lal

**AI & Machine Learning Engineer** in Verona, Italy. I build machine-learning systems that can explain their decisions, and the Python services that run them in production.

- 🎓 **MSc in Artificial Intelligence, University of Verona** (October 2026)
- 🔬 Focus: **causal AI, explainable AI and anomaly detection on time series**
- 💼 4 years of professional experience at Codesy, most recently leading the delivery of Python AI-automation tools and FastAPI services
- 📫 **Open to AI / ML engineering roles** in Italy, remote or with relocation

---

### ⭐ Featured: my MSc thesis

**[Causal Anomaly Detection from Multivariate Time Series](https://github.com/sagar-ai-dev/Causal-Anomaly-Detection-from-Multivariate-Time-Series)**, supervised by Prof. Daniele Meli; opponent reviewer (controrelatore) Prof. Alessandro Farinelli

Some faults hide inside normal ranges: every sensor looks fine, but the relationship between sensors has changed. I learned causal graphs from healthy data, tracked the regression coefficients along those links with recursive least squares, and raised an alarm when they drifted.

- **27 configurations** under one fair pipeline: 3 causal discovery algorithms (PCMCI, GES, CAM-UV) × 3 regression models × 3 real domains: a SoftBank Pepper robot (244 sensors), 12-lead ECG (PTB-XL) and the Tennessee Eastman chemical process
- **0.81 vs 0.71 AUC-ROC on ECG**: causal detection beat the best tuned neural network (LSTM, TCN, Transformer autoencoders)
- **Explanations that name the cause**: on a robot attack, 9 of 9 configurations named the documented sensor, which had moved only 78th most
- **The honest answer is "when", not "whether"**: where a simple baseline already catches the faults, structure adds little. Where it fails, causal structure helps most

---

### 🧠 Selected projects

| Project | What it does | Stack |
|---|---|---|
| [Pump Watch](https://github.com/sagar-ai-dev/pump-watch) ([live demo](https://sagar-ai-dev.github.io/pump-watch/)) | Finds faults in real pump sensor data and names the sensors that changed; caught 15 of 20 faults in held-out recordings. AI assistants can investigate through MCP | FastAPI, MCP, Docker, CI/CD |
| [Doc QA](https://github.com/sagar-ai-dev/doc-qa) | Answers questions in Italian or English from your documents and shows the source passage | RAG, FastAPI, Docker |
| [Continual learning for medical imaging](https://github.com/sagar-ai-dev/Medical-Imaging-Continual-Learning-Pipeline) | A MobileNetV3 student learns chest X-rays without forgetting retinal OCT, via knowledge distillation | PyTorch |
| [Time-series foundation models](https://github.com/sagar-ai-dev/DL_Project_Time-series_Foundation_Models) | MOMENT vs Informer vs PatchTST for anomaly detection (ECL, ETTh1, Weather) | Transformers |
| [2D-to-3D human pose estimation](https://github.com/sagar-ai-dev/2D-3D_CV_DL_Projject) | 15 keypoints per frame from video, lifted to 3D and visualised | OpenCV DNN |
| [AI trading strategy](https://github.com/sagar-ai-dev/AI_Finance_Project) | Intraday strategy for the IVV ETF combining deep and reinforcement learning (team project) | TensorFlow, RL |
| [Cybersecurity ontology](https://github.com/sagar-ai-dev/-Knowledge_Representation_Project) | OWL ontology for incident detection, response and risk management | OWL, RDF |
| [Robotic palletizing arm](https://youtu.be/BaPC5Kac7JU) | BSc final-year project, as team lead: 3-DoF arm and conveyor that palletize bottles ([demo video](https://youtu.be/BaPC5Kac7JU)) | Arduino, C++ |

---

### 🛠️ Tech stack

- **Machine learning:** Python · PyTorch · TensorFlow / Keras · scikit-learn · SHAP · causal discovery (PCMCI, GES, CAM-UV)
- **Data:** NumPy · pandas · Matplotlib · statistical testing
- **Engineering:** FastAPI · Flask · REST APIs · PostgreSQL · Docker · GitHub Actions · MCP · Git · Linux
- **Web:** JavaScript · React · WordPress / PHP

---

### 🌐 Find me

[Portfolio](https://sagar-ai-dev.github.io/) · [LinkedIn](https://www.linkedin.com/in/sagar-lal007) · [CV (PDF)](https://sagar-ai-dev.github.io/Sagar_Lal.pdf) · sagarrangwani1@gmail.com
