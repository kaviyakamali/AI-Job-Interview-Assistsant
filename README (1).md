# CareerPrep AI — AI Job & Interview Preparation Assistant

An AI-powered web application designed to help college students prepare for technical job interviews through intelligent skill analysis, personalized learning, document-based question answering, mock interviews, and progress tracking.

## Overview

Students often lack clarity about which skills to learn, struggle to find relevant preparation materials, and have limited access to structured mock interview practice. **CareerPrep AI** brings these preparation activities together in one platform.

The application combines a Streamlit interface, an AI agent, Retrieval-Augmented Generation (RAG), Model Context Protocol (MCP) tools, an LLM, and persistent storage.

## Features

- **Job Role Analysis** — Identify technical skills required for roles such as Python Developer, Java Developer, and Full Stack Developer.
- **AI Learning Assistant** — Ask questions about uploaded interview-preparation PDFs and receive context-aware explanations using RAG.
- **Personalized Study Planner** — Generate day-wise study plans based on a selected job role and preparation needs.
- **AI Mock Interviews** — Practice text-based technical interviews.
- **Answer Feedback** — Receive AI-generated evaluation and suggestions for improving interview answers.
- **Progress Tracker** — Track completed topics, scores, and saved interview results through a dashboard with Plotly charts.
- **Persistent Data Storage** — Store student data, plans, and results using SQLite.

## System Architecture

1. The student submits a request through the Streamlit frontend.
2. The AI agent interprets the request and determines the required component.
3. The RAG pipeline retrieves relevant passages from uploaded PDFs whose embeddings are stored in ChromaDB.
4. The MCP server executes structured tools for job analysis, study planning, and progress tracking.
5. The LLM (Groq API or Ollama) generates explanations, questions, or feedback.
6. Results are saved in SQLite and displayed to the student.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Programming Language | Python 3.11+ | Core application and AI integration |
| Frontend | Streamlit | Web UI, chat, and dashboard |
| AI / LLM | Groq API or Ollama | Explanations, questions, and feedback |
| RAG | LangChain / Python | Document loading and retrieval |
| Embeddings | Sentence Transformers | Text-to-vector conversion |
| Vector Database | ChromaDB | Stores and retrieves embeddings |
| MCP | Python MCP SDK | MCP server and tool connections |
| Database | SQLite | Student data, plans, and results |
| PDF Processing | pypdf | Extracts text from documents |
| Visualization | Plotly | Progress charts and scores |
| Version Control | Git & GitHub | Collaboration and source control |

## Core AI Concepts

- **Retrieval-Augmented Generation (RAG):** Extracts text from PDFs, splits it into chunks, creates vector embeddings, and retrieves relevant passages to provide document context to the LLM.
- **Agentic AI:** Interprets user intent, selects tools or retrieval paths, and orchestrates the response workflow.
- **Model Context Protocol (MCP):** Provides standardized tools for job analysis, study planning, and progress tracking.
- **Large Language Model (LLM):** Generates technical explanations and interview questions, evaluates answers, and provides feedback.

## Requirements

### Software

- Python 3.11 or later
- Git
- VS Code or another Python IDE
- Web browser
- Groq API account if using the Groq hosted model
- Internet connection for API calls

### Hardware

- Laptop or desktop computer
- 8 GB RAM recommended
- Approximately 5 GB free storage
- No dedicated GPU required when using an API-based model

## Installation

> The exact commands and configuration depend on the repository's implementation. Adjust the module names and setup steps to match your source code.

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/<your-repository>.git
   cd <your-repository>
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv .venv
   ```

3. **Activate the environment**

   Windows:

   ```bash
   .venv\Scripts\activate
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

4. **Install dependencies**

   If your repository includes a `requirements.txt` file:

   ```bash
   pip install -r requirements.txt
   ```

5. **Configure environment variables**

   If using Groq, create a `.env` file and configure your API key according to your application's code. For example:

   ```env
   GROQ_API_KEY=your_groq_api_key
   ```

   Keep API keys private. Do not commit `.env` or credentials to GitHub. If using Ollama, install and configure it according to your project's setup.

6. **Run the application**

   If the Streamlit entry point is `app.py`:

   ```bash
   streamlit run app.py
   ```

   Replace `app.py` with the actual entry-point filename if different.

## Usage

1. Launch the Streamlit application.
2. Select a job role for skill analysis.
3. Upload or use the available interview-preparation PDF materials.
4. Ask questions through the AI learning assistant.
5. Generate a personalized study plan.
6. Practice with text-based mock interviews and review AI feedback.
7. Track your preparation progress and interview scores on the dashboard.

## Team Roles

| Role | Responsibilities |
|---|---|
| RAG Developer | Prepare PDFs, extract and chunk text, create embeddings, and manage ChromaDB retrieval |
| MCP Developer | Build the MCP server and tools for job analysis, study plans, and progress tracking |
| UI & Database Developer | Build Streamlit pages, SQLite storage, and Plotly dashboards |
| AI Agent & Integration Developer | Integrate the LLM, agent workflow, RAG pipeline, MCP client, and end-to-end testing |

Team members also contribute to testing, GitHub commits, documentation, and integration.

## Project Scope

Version 1 focuses on selected job roles, curated interview-preparation PDFs, and text-based mock interviews.

## Future Enhancements

- Voice-based mock interviews
- Resume parsing and analysis
- Live job-site integration
- Additional job roles and preparation resources

## Expected Deliverables

- Integrated Streamlit web application
- RAG pipeline for document retrieval
- MCP server and tools
- AI agent and LLM integration
- SQLite database and progress dashboard
- GitHub documentation and project demo

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch to your fork.
5. Open a pull request.

## License

Add a license to this repository before distributing or reusing the project. For example, you may choose the MIT License if it fits your project.

---

**CareerPrep AI** — Making technical interview preparation more structured, personalized, and accessible.
