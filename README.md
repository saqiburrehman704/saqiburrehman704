<img src="https://capsule-render.vercel.app/api?type=soft&color=0:1E1B4B,60:4C1D95,100:C2410C&height=150&text=Saqib%20Ur%20Rehman&fontSize=46&fontColor=ffffff&fontAlignY=42&desc=AI%2FML%20Software%20Engineer%20in%20Turku%2C%20Finland&descSize=18&descAlignY=70" width="100%" alt="Saqib Ur Rehman, AI/ML Software Engineer in Turku, Finland" />

I build machine learning systems and get them into production. Most of my recent work is with LLMs: RAG pipelines, fine-tuning open-source models, and the APIs and infrastructure around them. Before that I worked on computer vision and NLP. I'm comfortable across the stack, from training models in PyTorch to building full web applications with MongoDB, Express, React and Node.js.

I'm also studying for a Master's in Computer Engineering at Åbo Akademi University.

**Reach me:** [LinkedIn](https://www.linkedin.com/in/saqib-ur-rehman-4236311b7/) or [saqiburrehmanwork@gmail.com](mailto:saqiburrehmanwork@gmail.com)

## Projects

### Health Intelligence Copilot (HICP)

*Resilient Technologies Ltd*

A healthcare copilot that analyses Electronic Medical Records (EMRs) and validates CPT/ICD codes, the standard codes used for medical procedures and diagnoses. A wrong code causes a billing error, so the system checks codes before anything is submitted.

```mermaid
flowchart LR
    A[EMR data] --> B[Extract clinical details]
    B --> D[LLM validation]
    C[(CPT/ICD knowledge base)] -->|RAG retrieval| D
    D --> E[Billing errors caught before submission]
```

- **The problem:** the earlier version relied on the LLM's own reasoning to judge codes.
- **What I built:** a RAG-based medical coding knowledge base, so the model checks each code against reference data. I also fine-tuned Qwen3-32B with LoRA on medical data, and wrote the FastAPI services and Azure integrations for secure processing of client records.
- **Result:** validation accuracy improved by roughly 45% over the LLM-only version.

`Qwen3-32B` `LoRA` `RAG` `FastAPI` `Azure API Management`

### Variance

*Resilient Technologies Ltd*

An MVP of a platform that verifies the originality and provenance of digital artwork: whether a piece is original, and who owns it.

- **Checking originality:** each artwork is turned into a DINOv3 image embedding, a numerical fingerprint of how it looks. MongoDB similarity search compares it with existing pieces to flag duplicates and derivative work.
- **Proving ownership:** ownership is recorded on-chain with Polygon NFTs, and the artwork is stored on IPFS through Pinata, so storage is decentralized.

`DINOv3` `MongoDB` `Polygon` `IPFS` `Pinata`

### Perception Intelligence Elicitator (PIE)

*MobiPixels, project lead*

A customer perception analysis platform. It reads user reviews and uses LLMs, NLP and sentiment analysis to pull out insights about how customers see a product or service.

- **Leading the project:** I ran the project as well as building it.
- **AI work:** I designed the AI models, tuned the data pipelines and connected the AI components to the backend.
- **Engineering work:** I worked on the MERN stack code, Dockerized deployments and the Bitbucket CI/CD setup.

`LLMs` `NLP` `Sentiment analysis` `MERN` `Docker` `Bitbucket Pipelines`

### AI-Based Automated Interview Process

*Dice Analytics*

A video interview platform that automates first-round candidate screening for HR teams. It analyses both how a candidate comes across on video and what they say.

- **Video:** I trained YOLOv5 models to detect facial expressions and emotions. Tuning and smoothing the results across frames cut false detections by 15%.
- **Answers:** Whisper turns speech into text, then semantic similarity scoring compares each answer with the expected one.
- **Result:** automated content scores that considerably cut manual evaluation time.

`YOLOv5` `Whisper` `GPT models` `OpenCV` `TensorFlow`

### Contextly-AI

*Self-project*

A full-stack conversational assistant for your own documents. You upload a PDF or add a URL, then ask questions about it in a chat.

- **How it works:** the content is stored in a ChromaDB vector store. When you ask something, a RAG pipeline finds the relevant parts and the assistant answers from them.
- **Where it runs:** the app is built with React and LangChain, and deployed on Vercel.

`React` `LangChain` `RAG` `ChromaDB` `Vercel`

## Experience

| When | Role | Company |
| --- | --- | --- |
| Dec 2025 – Nov 2026 | AI/ML Software Engineer | Resilient Technologies Ltd |
| Jul 2023 – Dec 2025 | Artificial Intelligence Engineer | MobiPixels |
| Sept 2022 – May 2023 | AI/ML Engineer | Dice Analytics |

## Tools

| Area | Tools |
| --- | --- |
| **Languages** | <img src="https://img.shields.io/badge/Python-1E1B4B?style=flat-square&logo=python&logoColor=3776AB" alt="Python" /> <img src="https://img.shields.io/badge/TypeScript-1E1B4B?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" /> <img src="https://img.shields.io/badge/JavaScript-1E1B4B?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript" /> <img src="https://img.shields.io/badge/SQL-1E1B4B?style=flat-square" alt="SQL" /> |
| **AI and ML** | <img src="https://img.shields.io/badge/PyTorch-1E1B4B?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" /> <img src="https://img.shields.io/badge/TensorFlow-1E1B4B?style=flat-square&logo=tensorflow&logoColor=FF6F00" alt="TensorFlow" /> <img src="https://img.shields.io/badge/scikit--learn-1E1B4B?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" /> <img src="https://img.shields.io/badge/OpenCV-1E1B4B?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" /> <img src="https://img.shields.io/badge/LangChain-1E1B4B?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" /> <img src="https://img.shields.io/badge/LangGraph-1E1B4B?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" /> <img src="https://img.shields.io/badge/OpenAI%20API-1E1B4B?style=flat-square" alt="OpenAI API" /> |
| **Backend and web** | <img src="https://img.shields.io/badge/FastAPI-1E1B4B?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" /> <img src="https://img.shields.io/badge/Node.js-1E1B4B?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js" /> <img src="https://img.shields.io/badge/Express-1E1B4B?style=flat-square&logo=express&logoColor=white" alt="Express" /> <img src="https://img.shields.io/badge/React-1E1B4B?style=flat-square&logo=react&logoColor=61DAFB" alt="React" /> |
| **Data** | <img src="https://img.shields.io/badge/MongoDB-1E1B4B?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB" /> <img src="https://img.shields.io/badge/MySQL-1E1B4B?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/Redis-1E1B4B?style=flat-square&logo=redis&logoColor=FF4438" alt="Redis" /> <img src="https://img.shields.io/badge/Pinecone-1E1B4B?style=flat-square" alt="Pinecone" /> <img src="https://img.shields.io/badge/ChromaDB-1E1B4B?style=flat-square" alt="ChromaDB" /> <img src="https://img.shields.io/badge/RabbitMQ-1E1B4B?style=flat-square&logo=rabbitmq&logoColor=FF6600" alt="RabbitMQ" /> <img src="https://img.shields.io/badge/Celery-1E1B4B?style=flat-square&logo=celery&logoColor=A9CC54" alt="Celery" /> |
| **Cloud and DevOps** | <img src="https://img.shields.io/badge/Azure-1E1B4B?style=flat-square" alt="Azure" /> <img src="https://img.shields.io/badge/AWS-1E1B4B?style=flat-square" alt="AWS" /> <img src="https://img.shields.io/badge/Docker-1E1B4B?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" /> <img src="https://img.shields.io/badge/GitHub%20Actions-1E1B4B?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/Bitbucket%20Pipelines-1E1B4B?style=flat-square&logo=bitbucket&logoColor=2684FF" alt="Bitbucket Pipelines" /> |
