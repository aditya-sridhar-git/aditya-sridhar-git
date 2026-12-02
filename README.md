<div align="center">

# Hi, I'm Aditya

## Computer Science Undergraduate · RV College of Engineering, Bangalore

**Projects & Research Head, ACM RVCE**

<a href="https://www.linkedin.com/in/aditya-sridhar-b96531303"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:aditya.sridhar.126@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/aditya-sridhar-git"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</div>

---

## About Me

I work across the full machine learning development cycle, from data preprocessing and model training to evaluation and deployment, using both traditional algorithms and deep learning architectures. My work spans automating large scale data reconciliation workflows, building SIEM style security platforms that detect patterns in real time, and designing systems with fault tolerance safeguards for reliability under load. I have also built voice and speech processing pipelines, multi agent automation frameworks, and computer vision based recognition systems.

I care about writing code that is reliable and scalable, not just functional. I'm currently seeking machine learning or data science opportunities where I can grow as an engineer.

---

## Selected Work

### [VoiceBridge](https://github.com/aditya-sridhar-git/voice-bridge)
**🥇 1st Place, Honeywell Designathon 2026**

A 5-stage emotion-preserving accent-conversion pipeline that translates Indian-accented speech into American or British English without losing the speaker's tone. Built on faster-whisper, Wav2Vec2 speech-emotion recognition, ECAPA-TDNN speaker embeddings, and OpenVoice v2 with MeloTTS, plus a humanization stage for pitch, energy and duration. A FastAPI backend streams live logs to a React dashboard over SSE.

**Tech:** Python · FastAPI · React · OpenVoice v2 · librosa · Pedalboard

### Secureintelli: AI-Driven SOC Platform

A dual-mode correlation engine that processes alerts across 3 parallel detection paths and identifies MITRE ATT&CK patterns with confidence up to 0.95, cutting incident-creation time to under 5 seconds. Fault-tolerance safeguards (circuit breakers, Redis-backed dead-letter queue) keep it reliable under load, and correlated alerts are grouped into incidents by weighted confidence score.

**Tech:** Python · Redis · MITRE ATT&CK

### [Sentinel: Real-Time Cloud Security Analyzer](https://github.com/aditya-sridhar-git/springboot-security-analyzer)

A streaming detection pipeline for cloud audit logs. Events arrive on Kafka, a 10-rule engine scores them against Redis-backed sliding windows, findings are stored in PostgreSQL, and a live dashboard receives them over WebSocket, with Prometheus and Datadog metrics.

**Tech:** Java · Spring Boot · Kafka · Redis · PostgreSQL · Docker

### [Kubernetes Deployment & Auto-Scaling Platform](https://github.com/aditya-sridhar-git/k8s-adaptive-autoscaling)

Give it a Git repo and it builds the image with AWS CodeBuild, pushes to ECR, and deploys it on a K3s cluster on EC2 with an Ingress and HPA. It supports rolling updates with automatic rollback, and a recommender tunes resource limits and pre-scaling from observed metrics. Infrastructure is provisioned with Terraform.

**Tech:** Python · FastAPI · Kubernetes · AWS · Terraform · React · TypeScript

### [Cloud Agentic AI](https://github.com/aditya-sridhar-git/aws-multi-agent-cloudops)

An autonomous cloud operations agent that observes AWS infrastructure, reasons with an LLM, and acts on it: stopping idle servers, right-sizing VMs, auditing security groups and S3, and correlating CloudTrail, cost and security events to diagnose root causes.

**Tech:** Python · AWS (boto3) · OpenAI API · FastAPI

### [Taproot](https://github.com/aditya-sridhar-git/Craft-N-Code-Karnataka)
**🥈 2nd Place, Craft-N-Code Karnataka 2026**

A five-minute maths and science check-up that traces where a student is stuck back through the tree of earlier skills to find the root gap, then helps them fix it and climb back up.

**Tech:** Next.js · TypeScript · Tailwind CSS · Groq · Playwright

### [Multi-Agent Shopify Workflow Automation](https://github.com/aditya-sridhar-git/Multi-Agent-Framework-for-Shopify-Workflow-Automation-Langchain-n8n)

A tri-agent LangChain system that evaluates SKU profitability and runs ML-driven stockout risk assessments, closing the loop with an n8n workflow that triggers automated repricing through the Shopify Admin API.

**Tech:** LangChain · n8n · FastAPI · Shopify Admin API

---

## Tech Stack

| | |
|---|---|
| **Languages** | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white" /> <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" /> <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" /> |
| **ML & AI** | <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" /> <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white" /> <img src="https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge&logo=elevenlabs&logoColor=white" /> |
| **Data & Visualization** | <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" /> <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" /> <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" /> <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" /> <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" /> <img src="https://img.shields.io/badge/D3.js-F9A03C?style=for-the-badge&logo=d3dotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" /> <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black" /> |
| **Backend** | <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" /> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" /> <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" /> <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" /> |
| **Frontend** | <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /> <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" /> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" /> |
| **Databases** | <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" /> |
| **Cloud & DevOps** | <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" /> <img src="https://img.shields.io/badge/SageMaker-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" /> <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" /> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" /> <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" /> |
| **IoT** | <img src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white" /> <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" /> <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" /> |
| **Tools** | <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /> <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" /> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" /> <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" /> <img src="https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" /> <img src="https://img.shields.io/badge/Eclipse-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white" /> |

**Concepts:** Object-Oriented Programming · Data Preprocessing & Feature Engineering · Model Evaluation & Deployment · Real-time Systems · Fault-Tolerant Architecture

---

## Courses & Certifications

- **Coursera:** Machine Learning Specialization, Deep Learning Specialization, Mathematics for Machine Learning and Data Science Specialization, AWS Cloud Technical Essentials
- **NPTEL:** Data Science for Engineers

## Achievements

- 🥇 **1st Place, Honeywell Designathon 2026** (₹75,000 Cash Prize)
- 🥇 **NPTEL Data Science for Engineers:** Top Scorer, All India Rank 1
- 🥈 **2nd Place, Craft-N-Code Karnataka 2026**

## Leadership

**Projects and Research Head, ACM RVCE**; Junior Core Team Member, Accelerate RVCE (CS Club of RVCE)

---

<div align="center">

### Open to machine learning and data science opportunities. Let's connect!

</div>
