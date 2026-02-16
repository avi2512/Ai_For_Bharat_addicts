# Codebase Brain – Requirements Document

## 1. Functional Requirements

### 1.1 Repository Management

- System shall accept a GitHub repository URL.
- System shall clone and parse public repositories.
- System shall validate repository accessibility.

---

### 1.2 Code Analysis

- System shall generate Abstract Syntax Tree (AST).
- System shall extract module dependencies.
- System shall calculate code complexity metrics.
- System shall identify high-risk or high-complexity areas.

---

### 1.3 Architecture Visualization

- System shall generate module-level dependency graphs.
- System shall visualize relationships between services.
- System shall allow interactive graph navigation.

---

### 1.4 AI Code Explanation

- System shall explain functions in natural language.
- System shall summarize files and modules.
- System shall generate overall system architecture summary.

---

### 1.5 Conversational Q&A

- System shall allow user queries about the codebase.
- System shall retrieve context from embeddings.
- System shall generate grounded responses using RAG.

---

### 1.6 Onboarding Mode

- System shall generate a recommended learning path.
- System shall suggest reading order of files.
- System shall highlight core entry points.

---

### 1.7 Risk Detection

- System shall identify code smells.
- System shall highlight high complexity functions.
- System shall flag cyclic dependencies.

---

## 2. Non-Functional Requirements

### 2.1 Performance

- System shall parse repositories up to 10k LOC within 2–3 minutes.
- AI response time should be under 5 seconds.

---

### 2.2 Scalability

- System shall support concurrent repository analysis.
- System shall scale horizontally via containerization.

---

### 2.3 Security

- Only public repositories allowed (MVP stage).
- Repository data shall not be permanently stored.
- API keys shall be encrypted.
- OAuth authentication for secure access.

---

### 2.4 Reliability

- System shall handle failed repository clones gracefully.
- AI errors shall return fallback messages.
- Logging shall be implemented for debugging.

---

### 2.5 Usability

- UI shall be intuitive and minimal.
- Visualization shall be interactive.
- Chat interface shall feel conversational.

---

## 3. Technical Requirements

### Backend:
- Python 3.10+
- FastAPI
- Background task processor

### Frontend:
- React / Next.js
- Graph visualization library

### AI Layer:
- LLM API (OpenAI / Bedrock)
- Embedding model
- Vector database

### Infrastructure:
- Docker
- AWS / Cloud deployment

---

## 4. Constraints

- Hackathon MVP scope limits advanced static security scanning.
- Large repositories (>100k LOC) may require batching.
- LLM token limits apply.

---

## 5. Assumptions

- Users provide valid GitHub URLs.
- Repositories are primarily Python/JS (MVP phase).
- Public repositories used for demonstration.

---

## 6. Acceptance Criteria

- Repository analysis completes successfully.
- Architecture graph renders correctly.
- AI responds contextually to queries.
- Risk hotspots are generated.
- Onboarding guide is produced.
