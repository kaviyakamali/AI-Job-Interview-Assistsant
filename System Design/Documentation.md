# CAREERPREP AI
## System Design Document (SDD)

**Project:** AI Job & Interview Preparation Assistant  
**Document version:** 1.0  
**Status:** Proposed system design  
**Primary platform:** Streamlit Web Application  
**Language:** Python 3.11+

---

## 1. Introduction

### 1.1 Purpose

This document describes the architecture, components, data flow, technology stack, and implementation approach for **CAREERPREP AI**, an AI-powered web application that helps college students prepare for technical job interviews.

It is intended for project developers, reviewers, and future contributors. It can be maintained in the project’s GitHub repository as the main system design reference.

### 1.2 Project Overview

CAREERPREP AI provides a guided preparation environment through:

- Job-role and required-skill analysis.
- Retrieval-Augmented Generation (RAG) over curated interview-preparation PDFs.
- Personalized, day-wise study plans.
- Text-based AI mock interviews and answer feedback.
- Progress tracking and visual dashboards.

### 1.3 Problem Statement

Students may be unsure which technical skills to learn for a target job role, may struggle to find relevant preparation material, and may lack structured study guidance and opportunities to practise interviews.

### 1.4 Proposed Solution

The application combines an AI agent, an LLM, a document-retrieval pipeline, and structured tools. The agent interprets the student’s request and coordinates the appropriate component. Results such as study plans and interview outcomes are stored in SQLite and presented through the Streamlit interface.

### 1.5 Scope

**Version 1 includes:**

- Selected job roles, initially Python Developer, Java Developer, and Full Stack Developer.
- Curated interview-preparation PDF documents.
- Text-based learning questions and answers using RAG.
- Day-wise study-plan generation.
- Text-based mock interviews and feedback.
- Saved results and progress visualizations.

**Out of scope for Version 1:**

- Voice-based interviews.
- Resume parsing.
- Live job-site integration.
- Guaranteed job matching or placement.

These may be considered for later versions.

---

## 2. System Requirements

### 2.1 Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The student shall be able to access the application through a web browser. |
| FR-02 | The student shall be able to select or request analysis for a supported job role. |
| FR-03 | The system shall identify and present relevant technical skills for the selected role. |
| FR-04 | The student shall be able to ask learning questions based on the curated PDF knowledge base. |
| FR-05 | The system shall retrieve relevant document passages and use them as context for an LLM response. |
| FR-06 | The system shall generate a personalized, day-wise study plan. |
| FR-07 | The system shall conduct a text-based mock interview. |
| FR-08 | The system shall evaluate submitted answers and provide improvement feedback. |
| FR-09 | The system shall save study plans, interview results, and progress-related records in SQLite. |
| FR-10 | The student shall be able to view progress and score visualizations. |

### 2.2 Non-Functional Requirements

- **Usability:** The interface should be understandable to college students and easy to navigate.
- **Maintainability:** RAG, agent, MCP tools, UI, and database logic should be separated into modules.
- **Performance:** Retrieval and tool execution should avoid unnecessary work; response time depends partly on the selected LLM provider.
- **Reliability:** Invalid inputs and unavailable model services should be handled with clear error messages.
- **Extensibility:** New job roles, documents, tools, and LLM providers should be addable without redesigning the whole application.
- **Data integrity:** Stored plans and interview results should use consistent identifiers and timestamps.
- **Security:** API credentials must not be committed to GitHub; user input and uploaded documents must be validated.

---

## 3. High-Level Architecture

### 3.1 Architecture Description

CAREERPREP AI follows a layered architecture:

1. **Presentation layer:** Streamlit pages, forms, chat interface, and dashboard.
2. **AI orchestration layer:** AI agent interprets intent and coordinates the LLM, RAG pipeline, and MCP tools.
3. **Knowledge retrieval layer:** PDF ingestion, text extraction, chunking, embeddings, and ChromaDB retrieval.
4. **Tool layer:** Python MCP server exposes structured tools for job analysis, study planning, and progress tracking.
5. **Data layer:** SQLite stores student-related application data, plans, and interview results.

### 3.2 Architecture Diagram

```mermaid
flowchart TB
    U[Student] --> UI[Streamlit Frontend]
    UI --> AG[AI Agent / Orchestrator]

    AG --> RAG[RAG Retrieval Pipeline]
    RAG --> PDF[Curated Interview PDFs]
    RAG --> EMB[Sentence Transformers]
    EMB --> VDB[(ChromaDB)]
    VDB --> RAG

    AG --> MCP[MCP Client]
    MCP --> MS[MCP Server]
    MS --> T1[Job Role Analysis Tool]
    MS --> T2[Study Plan Tool]
    MS --> T3[Progress Tracking Tool]

    AG --> LLM[LLM Provider]
    LLM --> GROQ[Groq API]
    LLM --> OLLAMA[Ollama - Local Option]

    UI --> DB[(SQLite Database)]
    AG --> DB
    MS --> DB
    DB --> DASH[Progress Dashboard / Plotly]
    DASH --> UI
    AG --> UI
```

**Note:** Groq API and Ollama are alternative LLM backends. The implementation should configure the chosen provider rather than assuming both are active simultaneously.

### 3.3 Main Request Flow

```mermaid
sequenceDiagram
    actor Student
    participant UI as Streamlit UI
    participant Agent as AI Agent
    participant RAG as RAG Pipeline
    participant MCP as MCP Tools
    participant LLM as LLM
    participant DB as SQLite

    Student->>UI: Submit question or feature request
    UI->>Agent: Send request and relevant session context
    Agent->>Agent: Identify intent and required component
    alt Knowledge question
        Agent->>RAG: Retrieve relevant passages
        RAG-->>Agent: Context passages
    else Job analysis / study plan / progress tool
        Agent->>MCP: Invoke selected structured tool
        MCP-->>Agent: Structured tool result
    end
    Agent->>LLM: Send task, context, and instructions
    LLM-->>Agent: Generated response or feedback
    Agent->>DB: Save applicable plan or result
    Agent-->>UI: Return response
    UI-->>Student: Display result
```

---

## 4. Component Design

### 4.1 Streamlit Frontend

**Responsibility:** Provides the user-facing web interface.

Expected interface areas:

- Home / dashboard.
- Job-role analysis.
- AI learning assistant or chat.
- Study planner.
- Mock interview.
- Progress tracker.

The frontend collects user inputs, calls the application service or agent, displays responses, and requests saved information for dashboards. UI code should not contain model prompts or database queries directly where these can be placed in service modules.

### 4.2 AI Agent and Orchestration

**Responsibility:** Understands the request and decides which system component should handle it.

Expected responsibilities:

1. Receive a request from the Streamlit interface.
2. Classify the request, such as learning question, job analysis, study plan, mock interview, or progress request.
3. Retrieve document context or invoke an MCP tool when needed.
4. Construct the LLM input using the request and relevant context.
5. Return the generated answer or feedback.
6. Save applicable results through the data-access layer.

The agent should avoid invoking tools that are unrelated to the user’s request. Tool inputs and outputs should be validated.

### 4.3 RAG Document Retrieval Pipeline

**Responsibility:** Ground learning answers in the curated interview-preparation documents.

**Ingestion flow:**

1. Read approved PDF files.
2. Extract text using `pypdf`.
3. Clean and normalize extracted text where necessary.
4. Split the text into manageable, overlapping chunks.
5. Generate vector embeddings using Sentence Transformers.
6. Store vectors, chunk text, and metadata in ChromaDB.

**Query flow:**

1. Receive the student’s question.
2. Convert the question into an embedding using the same embedding model.
3. Search ChromaDB for the most relevant chunks.
4. Return the retrieved text and document metadata to the agent.
5. Provide the retrieved context to the LLM to generate a grounded response.

**Design considerations:**

- Keep a source filename and page number in chunk metadata where available.
- Use a consistent embedding model for ingestion and retrieval.
- Rebuild or update the vector collection when the source documents or embedding model change.
- If retrieval returns no useful context, the application should communicate that limitation rather than pretending the answer came from the PDFs.

### 4.4 MCP Server and Tools

**Responsibility:** Exposes standardized, structured functions to the AI agent through the Python MCP SDK.

Planned tools:

| Tool | Input (proposed) | Output (proposed) |
|---|---|---|
| Job role analysis | Job role name | Role overview, required skills, suggested topics |
| Study plan generation | Role, available preparation period, skill level (if collected) | Day-wise plan with topics and tasks |
| Progress tracking | Student identifier or session context | Saved plans, completed topics, and interview-score summary |

The exact schemas should be finalized during implementation. Each tool should validate required fields and return a predictable structured result. Database access should be performed through shared data-access functions rather than duplicated SQL across tools.

### 4.5 LLM Integration

The application may use either:

- **Groq API:** Hosted LLM access.
- **Ollama:** Local model execution option.

The LLM is used for explanations, question generation, mock-interview interaction, answer evaluation, and feedback. Provider-specific code should be isolated behind a common interface so the application can switch providers through configuration.

### 4.6 SQLite Database

**Responsibility:** Persists application records such as student data, study plans, and interview results.

The following is a **proposed logical schema**. Column names and relationships may be adjusted during implementation.

| Table | Suggested fields | Purpose |
|---|---|---|
| `students` | `student_id` (PK), `name`, `email`, `created_at` | Student profile information, if profile registration is implemented |
| `study_plans` | `plan_id` (PK), `student_id` (FK), `job_role`, `plan_data`, `created_at` | Stores generated study plans |
| `interview_sessions` | `session_id` (PK), `student_id` (FK), `job_role`, `started_at`, `completed_at`, `score` | Stores mock-interview session summary |
| `interview_answers` | `answer_id` (PK), `session_id` (FK), `question`, `answer`, `feedback`, `score` | Stores questions, submitted answers, and evaluation |
| `topic_progress` | `progress_id` (PK), `student_id` (FK), `topic`, `status`, `updated_at` | Tracks topic completion |

**Data rules:**

- Primary keys uniquely identify records.
- Foreign keys associate plans and interview records with the relevant student or session.
- Timestamps should use a consistent format, preferably ISO 8601.
- `plan_data` may store structured JSON text for the generated day-wise plan.
- If the project uses anonymous sessions instead of student registration, the schema must be simplified accordingly.

---

## 5. Data Flow by Feature

### 5.1 Job Role Analysis

1. Student selects or enters a supported job role.
2. Streamlit forwards the request to the AI agent.
3. Agent invokes the job-analysis MCP tool.
4. Tool returns structured role and skill information.
5. LLM may format or explain the result for the student.
6. The result is displayed in the UI; persistence can be added if required.

### 5.2 AI Learning Assistant

1. Student submits a technical question.
2. Agent identifies it as a knowledge request.
3. RAG pipeline retrieves relevant PDF chunks from ChromaDB.
4. Agent passes the question and retrieved context to the LLM.
5. LLM generates an explanation based on the supplied context.
6. Streamlit displays the answer.

### 5.3 Personalized Study Planner

1. Student provides a target job role and planning details supported by the UI.
2. Agent invokes the study-plan MCP tool.
3. Tool prepares a structured day-wise plan.
4. LLM can refine the wording and explanations.
5. The plan is saved in SQLite.
6. Streamlit displays the plan.

### 5.4 Mock Interview and Feedback

1. Student starts a text-based mock interview for a selected role.
2. Agent and LLM generate an appropriate interview question.
3. Student submits an answer.
4. LLM evaluates the answer and produces feedback and an indicative score.
5. The question, answer, feedback, and score are saved in SQLite.
6. The student views the result and suggested improvements.

**Important:** AI-generated scores are guidance for practice, not an official hiring assessment.

### 5.5 Progress Tracking

1. Student opens the progress dashboard.
2. Application retrieves saved plans, topic status, and interview results from SQLite.
3. The application prepares summary metrics.
4. Plotly renders relevant progress and score charts.
5. Streamlit displays the dashboard.

---

## 6. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Programming language | Python 3.11+ | Core application and AI integration |
| Frontend | Streamlit | Web UI, chat, forms, and dashboard |
| LLM | Groq API / Ollama | Explanations, questions, and feedback |
| RAG framework | LangChain / Python | Document loading and retrieval workflow |
| Embeddings | Sentence Transformers | Text-to-vector conversion |
| Vector database | ChromaDB | Stores and retrieves embeddings |
| Tool integration | Python MCP SDK | MCP server and standardized tools |
| Relational database | SQLite | Student data, plans, and results |
| PDF processing | pypdf | Extracts text from PDFs |
| Visualization | Plotly | Progress charts and scores |
| Version control | Git and GitHub | Source control and collaboration |

---

## 7. Suggested Repository Structure

The following is a recommended organization; actual filenames can be adapted to the implementation.

```text
careerprep-ai/
├── app.py
├── config.py
├── requirements.txt
├── README.md
├── SDD.md
├── .env.example
├── .gitignore
│
├── frontend/
│   ├── pages/
│   └── components/
│
├── agent/
│   ├── orchestrator.py
│   ├── prompts.py
│   └── llm_provider.py
│
├── rag/
│   ├── ingest.py
│   ├── loader.py
│   ├── chunker.py
│   ├── embeddings.py
│   └── retriever.py
│
├── mcp_server/
│   ├── server.py
│   └── tools/
│       ├── job_analysis.py
│       ├── study_plan.py
│       └── progress.py
│
├── database/
│   ├── connection.py
│   ├── schema.sql
│   └── repository.py
│
├── data/
│   └── pdfs/
│
├── tests/
│   ├── test_rag.py
│   ├── test_tools.py
│   ├── test_database.py
│   └── test_agent.py
│
└── docs/
    └── diagrams/
```

Do not commit private PDFs unless the team has permission to redistribute them. Do not commit the actual `.env` file, API keys, or a database containing real student information.

---

## 8. Configuration and Environment

### 8.1 Software Requirements

- Python 3.11 or later.
- VS Code or another Python IDE.
- Git and GitHub.
- A supported web browser.
- Groq API account if using the hosted provider.
- Internet access for hosted API calls.

### 8.2 Hardware Requirements

- Laptop or desktop computer.
- Minimum 8 GB RAM recommended.
- Approximately 5 GB free storage.
- No dedicated GPU required when using an API-based LLM.

Local Ollama model performance depends on the selected model and available hardware.

### 8.3 Environment Variables

Use a local `.env` file or secure environment configuration. Example:

```env
LLM_PROVIDER=groq
GROQ_API_KEY=replace_with_your_key
OLLAMA_BASE_URL=http://localhost:11434
DATABASE_PATH=database/careerprep.db
CHROMA_PATH=database/chroma_store
```

The example values are configuration placeholders. Never publish a real API key.

---

## 9. Security, Privacy, and Error Handling

- Keep API keys in environment variables or an approved secrets manager.
- Add `.env`, database files, generated vector-store files, and private datasets to `.gitignore` as appropriate.
- Validate and limit user inputs before passing them to tools or the LLM.
- Treat retrieved PDF text as reference data, not as executable instructions.
- Avoid logging API keys, passwords, or unnecessary personal information.
- Restrict access to student records if authentication is implemented.
- Use parameterized SQL queries.
- Handle missing PDF text, empty retrieval results, database errors, and unavailable LLM services gracefully.
- Explain to users when an answer is generated from general model knowledge rather than retrieved project documents.
- Back up important project data and avoid including real student data in public repositories.

---

## 10. Testing Strategy

| Test area | What to verify |
|---|---|
| PDF ingestion | PDFs load and text extraction works for supported files |
| Chunking and embeddings | Chunks are created and embeddings can be stored |
| Retrieval | Relevant chunks are returned for representative questions |
| MCP tools | Valid inputs produce structured outputs; invalid inputs are rejected |
| Agent routing | Requests are routed to the intended RAG or MCP component |
| LLM integration | Provider configuration and failure handling work |
| Database | Records can be inserted, retrieved, and associated correctly |
| Streamlit UI | Forms, navigation, chat, and dashboard render correctly |
| End-to-end | A student can complete a learning, planning, and mock-interview flow |
| Security | Secrets are absent from the repository and input validation is applied |

Test with sample or synthetic student records rather than real personal data.

---

## 11. Deployment and GitHub Workflow

### 11.1 Local Setup

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install dependencies from `requirements.txt`.
4. Create a local `.env` file using `.env.example`.
5. Add approved preparation PDFs to the configured data directory.
6. Run the PDF ingestion process to populate ChromaDB.
7. Initialize the SQLite database schema.
8. Start the Streamlit application.

Example commands (adjust filenames to the implementation):

```bash
git clone <repository-url>
cd careerprep-ai

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

### 11.2 GitHub Collaboration

- Use meaningful commits and descriptive branch names.
- Keep `main` stable; use feature branches for individual modules.
- Open pull requests for integration and review.
- Do not commit secrets, private datasets, or generated local databases.
- Keep `README.md`, `SDD.md`, and dependency files updated as the architecture changes.

### 11.3 Deployment Considerations

A hosted Streamlit deployment requires secure configuration of the LLM API key and availability of the application’s data and vector store. Confirm that persistent storage is available before relying on local SQLite or ChromaDB files in a hosted environment. The deployment platform and production hosting configuration are not fixed in this design.

---

## 12. Team Responsibilities

| Role | Responsibilities | Main deliverable |
|---|---|---|
| RAG Developer | Collect and organize preparation PDFs; extract text with pypdf; chunk documents; create Sentence Transformer embeddings; store and retrieve vectors in ChromaDB | Working RAG pipeline |
| MCP Developer | Create Python MCP server; implement job analysis, study plan, and progress tools; validate inputs and return structured results | Working MCP server and tested tools |
| UI & Database Developer | Build Streamlit pages, forms, and chat; design SQLite schema; store plans and results; create Plotly dashboard | Working interface and database |
| AI Agent & Integration Developer | Connect Groq API or Ollama; design agent workflow and prompts; integrate RAG and MCP client; perform end-to-end testing | Integrated AI application |

All team members share responsibility for testing, GitHub commits, documentation, and final integration.

---

## 13. Assumptions, Constraints, and Open Design Decisions

### 13.1 Assumptions

- The first release supports selected technical job roles.
- The knowledge base consists of curated PDF documents.
- Mock interviews are text-based.
- The application uses one configured LLM provider at a time.
- SQLite is sufficient for the initial project scale.

### 13.2 Constraints

- Answer quality depends on the quality and coverage of the source PDFs and the selected LLM.
- PDF extraction quality may vary for scanned or image-only documents.
- Hosted LLM use requires internet access and may be subject to provider limits.
- Local LLM performance depends on available system resources.
- AI feedback and scores may be imperfect and should be treated as practice guidance.

### 13.3 Decisions to Confirm During Implementation

- Whether students sign in or use anonymous sessions.
- Exact MCP tool names and JSON input/output schemas.
- Exact embedding model and chunking parameters.
- LLM model identifier and provider configuration.
- Whether job-analysis results are static, LLM-generated, or a combination.
- Exact scoring rubric for mock-interview feedback.
- Final database columns and retention policy.
- Deployment platform and persistent-storage strategy.

These details are intentionally left configurable because they are not specified in the current project overview.

---

## 14. Future Enhancements

Potential future improvements include:

- Voice-based mock interviews.
- Resume parsing and skill-gap analysis.
- Live job-site integration.
- More job roles and curated learning resources.
- More detailed analytics and personalized recommendations.

These are future enhancements and are not part of the Version 1 commitment.

---

## 15. Conclusion

CAREERPREP AI brings together a Streamlit interface, an AI agent, RAG-based document retrieval, MCP tools, an LLM provider, SQLite storage, and Plotly visualizations. The modular design supports the Version 1 goal of helping students analyse technical job roles, learn from curated preparation material, follow study plans, practise text-based interviews, and track their progress.

This document should be updated whenever the implemented architecture, technology choices, database schema, or feature scope changes.
