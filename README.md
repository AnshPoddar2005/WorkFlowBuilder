# Workflow Builder

![React](https://img.shields.io/badge/Frontend-React.js%20%7C%20React%20Flow-61DAFB?style=flat-square&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![ChromaDB](https://img.shields.io/badge/Vector%20Store-ChromaDB-orange?style=flat-square)
![Docker](https://img.shields.io/badge/Deployment-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

A no-code / low-code web application for visually designing, validating, and executing custom AI workflows. Drag and drop modular nodes (**User Query**, **Knowledge Base**, **LLM Engine**, **Output**) onto an interactive canvas, connect them, and chat with the resulting pipeline in real time.

---

## Features

- **Visual Workflow Canvas:** Drag-and-drop node editor powered by **React Flow** to wire custom AI pipelines.
- **RAG Knowledge Base:** Upload PDFs → extract text via **PyMuPDF** → generate embeddings → store & retrieve context from **ChromaDB**.
- **Flexible LLM Engine:** Integrates with **OpenAI GPT** and **Google Gemini**, with optional real-time web search (**SerpAPI** / **Brave Search**).
- **Interactive Chat Interface:** Validate workflows with **Build Stack** and query them immediately via **Chat with Stack**.
- **Persistent Storage:** **PostgreSQL** stores workflows, document metadata, and chat logs.
- **Containerized Setup:** One-command multi-service deployment using **Docker Compose**.

---

## Architecture

```text
┌─────────────┐     ┌───────────────────────┐     ┌──────────────────┐     ┌────────┐
│ User Query  │ ──▶ │ Knowledge Base (opt.) │ ──▶ │    LLM Engine    │ ──▶ │ Output │
└─────────────┘     │  (PDF → ChromaDB RAG) │     │ (GPT/Gemini+Web) │     └────────┘
                    └───────────────────────┘     └──────────────────┘


---

## Tech Stack

**Frontend**: React.js, React Flow
**Backend**: FastAPI (Python)
**Database**: PostgreSQL
**Vector Store**: ChromaDB
**LLM**: OpenAI GPT, Gemini
**Text Extraction**: PyMuPDF
**Deployment**: Docker

---

## Project Structure

```
workflow-builder/
│
├── frontend/              # React app (workflow UI + chat)
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/               # FastAPI app (API + orchestration)
│   ├── app/
│   │   ├── main.py        # FastAPI entry point
│   │   ├── routes/        # API routes
│   │   ├── services/      # PDF, embeddings, LLM logic
│   │   └── db/            # Postgres models/config
│   └── requirements.txt
│
├── docker-compose.yml     # (Optional) Multi-service deployment
├── .gitignore
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone [https://github.com/AnshPoddar2005/WorkFlowBuilder.git](https://github.com/AnshPoddar2005/WorkFlowBuilder.git)
cd WorkFlowBuilder

```

---

### 2. Setup the Backend (FastAPI)

#### Create & activate a virtual environment

```bash
cd backend
python -m venv .venv
# On Windows
.venv\Scripts\activate
# On Mac/Linux
source .venv/bin/activate
```

#### Install dependencies

```bash
pip install -r requirements.txt
```

#### Run FastAPI server

```bash
uvicorn app.main:app --reload
```

Backend runs at: [http://localhost:8000](http://localhost:8000)

---

### 3. Setup the Frontend (React)

```bash
cd frontend
npm install
npm start
```

Frontend runs at: [http://localhost:3000](http://localhost:3000)

---

### 4. Setup Database (PostgreSQL)

* Install PostgreSQL (if not already installed).
* Create a database:

  ```sql
  CREATE DATABASE workflow_db;
  ```
* Update DB connection string in backend config (e.g., `.env` file).

---

### 5. Environment Variables

Create a `.env` file in `backend/` with:

```
OPENAI_API_KEY=your_openai_api_key
DATABASE_URL=postgresql://username:password@localhost:5432/workflow_db
```

*(Optional)*: Add keys for SerpAPI or Brave search.

---

### 6. Run with Docker (optional)

If you prefer containers:

```bash
docker-compose up --build
```

This will spin up:

* `frontend` (React)
* `backend` (FastAPI)
* `postgres` (database)

---

## Usage

1. Drag & drop components on the canvas (React Flow).
2. Connect them:
   **User Query → KnowledgeBase (optional) → LLM Engine → Output**
3. Click **Build Stack** to validate workflow.
4. Use **Chat with Stack** to ask questions.
5. Responses will flow through your defined workflow.

---

## Roadmap

* [ ] User authentication
* [ ] Workflow saving/loading
* [ ] Chat history persistence
* [ ] Execution logs
* [ ] Kubernetes deployment

---

## Author

* Ansh Poddar

