# 🤖 RAG-Based Customer Support Bot with Human-in-the-Loop (HITL)

A professional Retrieval-Augmented Generation (RAG) chatbot that answers customer queries using a knowledge base.  
The system retrieves relevant information from stored documents and generates accurate responses using a local Large Language Model (LLM).

If the system confidence is low, the query is escalated to human support using a Human-in-the-Loop (HITL) mechanism.

---

# 🚀 Project Overview

Customer support systems often rely on static FAQ pages that cannot dynamically understand user queries.  
This project solves that problem using Retrieval-Augmented Generation (RAG) to provide intelligent, context-aware responses.

The system combines:

- Vector Search
- Local LLM Inference
- Confidence Scoring
- Human Escalation Workflow

---

# ✨ Key Features

✅ Retrieval-Augmented Generation (RAG)  
✅ FastAPI Backend API  
✅ Streamlit Interactive UI  
✅ ChromaDB Vector Database  
✅ Ollama Local LLM Integration  
✅ Confidence-Based Response System  
✅ Human-in-the-Loop (HITL) Escalation  
✅ PDF/Text Knowledge Base Support  
✅ REST API Integration  
✅ Real-time Query Processing  

---

# 🏗️ System Architecture

```
User Query
    │
    ▼
Streamlit UI
    │
    ▼
FastAPI Backend
    │
    ▼
Retriever (Vector Search)
    │
    ▼
ChromaDB Vector Store
    │
    ▼
LLM (Ollama - phi3)
    │
    ▼
Generated Response

Low Confidence
        │
        ▼
Human-in-the-Loop Escalation
```

---

# 📂 Project Structure

```
RAG-Based-Customer-Support-Bot/
│
├── app/
│   ├── ingestion/
│   │   ├── loader.py
│   │   ├── chunker.py
│   │   ├── embedder.py
│   │
│   ├── retrieval/
│   │   ├── retriever.py
│   │
│   ├── vectorstore/
│   │   ├── chroma_store.py
│   │
│   ├── llm/
│   │   ├── llm_client.py
│   │
│   ├── workflow/
│   │   ├── graph.py
│   │
│   ├── config.py
│   ├── schemas.py
│   ├── main.py
│
├── ui/
│   ├── app.py
│   ├── hitl_dashboard.py
│
├── chroma/              # Vector database
├── data/                # Knowledge base files
├── requirements.txt
├── README.md
```

---

# ⚙️ Installation Guide

## Step 1 — Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/RAG-Based-Customer-Support-Bot.git

cd RAG-Based-Customer-Support-Bot
```

---

## Step 2 — Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

```bash
venv\Scripts\activate
```

---

## Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 4 — Install Ollama

Download Ollama:

https://ollama.com

---

## Step 5 — Pull LLM Model

```bash
ollama pull phi3
```

---

## Step 6 — Run Data Ingestion

```bash
python bootstrap.py
```

This step creates embeddings and initializes the vector database.

---

# ▶️ Running the Application

## Start Backend

```bash
uvicorn app.main:app --reload
```

---

## Start Frontend UI

```bash
streamlit run ui/app.py
```

---

## Open Browser

```
http://localhost:8501
```

---

# 🧪 Example Queries

Try these sample questions:

```
What is the refund policy?
What services do you provide?
Do you support cryptocurrency payments?
How can I contact customer support?
Do you provide space travel services?
```

---

# 📊 Technologies Used

- Python
- FastAPI
- Streamlit
- LangChain
- ChromaDB
- Ollama
- HuggingFace Embeddings
- REST APIs

---

# 🧠 Core Functional Modules

## 🔍 Retrieval System

Retrieves relevant document chunks from the vector database using semantic similarity search.

---

## 🤖 Response Generation

Uses a local Large Language Model (phi3 via Ollama) to generate context-aware responses.

---

## 📊 Confidence Scoring

Calculates reliability score for each generated response.

---

## 🧑‍💻 Human-in-the-Loop (HITL)

Escalates low-confidence queries to human operators.

---

# 🎯 Use Cases

- Customer Support Automation
- FAQ Chatbots
- Knowledge Base Assistants
- Helpdesk Systems
- Enterprise Support Bots

---

# 📈 Future Enhancements

- Multi-document ingestion
- Chat history memory
- Authentication system
- Cloud deployment
- Multi-language support
- Real-time monitoring dashboard

---

# 🎬 Demo Video

Add your demo video link here:

```
https://drive.google.com/YOUR-DEMO-LINK
```

---

# 📸 Screenshots (Recommended)

Add screenshots of:

- Chatbot UI
- Response Output
- API Documentation
- HITL Dashboard

---

# 👩‍💻 Author

**Neethu Chauhan**

---

# 📜 License

This project is developed for educational and academic purposes.

---

# ⭐ Acknowledgement

This project demonstrates an end-to-end Retrieval-Augmented Generation pipeline combining vector search, local LLM inference, and human-assisted support workflows.
