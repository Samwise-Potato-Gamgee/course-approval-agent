# Course Approval Agent

> A modular, agent-driven system powering student study-plan evaluation, human-in-the-loop workflows, and advisor dashboards.

---

## What Is This Project?

Every semester, university students submit a list of courses they want to take. An academic advisor then has to read through that list and decide: does this plan make sense for this student's major and minor? Are the exam dates dangerously close together? Is the total course load realistic? Doing this manually for hundreds of students is slow and error-prone.

**UAdminAI** (branded as **KursKraft** in the student interface) automates most of this review using AI. A student logs into the KursKraft web app, picks their courses for the upcoming semester, and clicks "Request for Approval." The AI pipeline then reads the plan and evaluates it across three dimensions: scheduling quality, alignment with the student's major/minor, and overall workload. It assigns a colour-coded verdict — **green** (looks good, auto-approve), **red** (clear problems, reject), or **yellow** (borderline — a human advisor should look at this).

Academic advisors get their own admin dashboard where they see all submitted cases, can filter and search them, expand any case to view its details and enrolled courses, and approve or reject with a single click. For yellow cases, the system pauses and waits for the advisor to either confirm the AI's assessment, override the scores, or reject the plan outright. Every human decision is remembered: the next time a very similar plan comes in, the system reuses the prior decision automatically, saving the advisor's time.

---

## System Architecture

![complete](./docs/diagrams/management_diag.png)

The system has five main components that work together:

| Component | Technology | Role |
|---|---|---|
| **KursKraft Student UI** | Streamlit | Students browse courses and submit study plans |
| **Admin Dashboard** | Streamlit | Advisors review, filter, approve, and reject cases |
| **FastAPI Backend** | FastAPI + Uvicorn | HTTP API connecting both UIs to the AI pipeline and database |
| **LangGraph AI Pipeline** | LangGraph + LangChain + Groq | 5-node evaluation graph that scores every submitted plan |
| **SQLite Database** | SQLite | Stores all cases, students, courses, and approval status |
| **Memory System** | JSONL flat file | Caches human decisions to auto-handle similar future plans |

All components run locally. The student UI and admin dashboard communicate with the FastAPI server via HTTP. The FastAPI server builds the AI graph once on startup and reuses it for every evaluation request.

---

## How the AI Pipeline Works

The AI pipeline is a directed graph built with **LangGraph**. When a study plan is submitted for evaluation, it passes through five nodes in sequence:

```
study_plan
    │
    ▼
[1] memory        ← check if a similar plan was already reviewed by a human
    │
    ▼
[2] scheduling    ← AI agent: check lecture times and exam dates for conflicts
    │
    ▼
[3] alignment     ← AI agent: check how well courses match the student's major/minor
    │
    ▼
[4] workload      ← rule-based: score based on total number of courses
    │
    ▼
[5] synthesis     ← AI agent: combine all scores → final report + colour verdict
    │
    ├── GREEN / RED ──► END (auto decision)
    │
    └── YELLOW ──► [human_review] ──► [5] synthesis (re-run with human input) ──► END
```

### Node Details

**1 — Memory Check**
Before running any AI, the system checks `hitl_memory.jsonl` for a previously reviewed plan that is at least 85% similar (using Jaccard token overlap + sequence similarity). If found, the prior human decision is replayed and the human review step is skipped entirely. This is the first node so that similar cases never trigger unnecessary LLM calls.

**2 — Scheduling Evaluation**
An AI agent (LLaMA 3.3 70B via Groq) is given two tools: `exams_tool` and `lectures_tool`. These query the CSV tables of exam dates and lecture day/time slots using pandas query syntax. The agent checks for:
- **Conflicts**: two courses at the same day and time slot → score 0–45
- **Violations**: exams within 3 days of each other, or less than 1 hour between back-to-back lectures → score 46–75
- **Clean schedule**: no conflicts, adequate spacing → score 76–100

**3 — Alignment Evaluation**
A separate AI agent is given `course_description_tool` and `course_masterlist_tool`. It checks whether the courses in the plan match the student's stated major and minor. A Physics major who fills their schedule with marketing and HR courses scores very low here.

**4 — Workload Evaluation**
A rule-based scoring tool (no AI reasoning needed): counts the total number of courses and maps it to a score.

| Courses selected | Workload score |
|---|---|
| 6 or fewer | 80 (light — well-balanced) |
| 7 to 10 | 60 (moderate — manageable) |
| More than 10 | 30 (heavy — potentially overwhelming) |

**5 — Synthesis**
A final AI agent calls `weighted_score_tool` to compute the weighted average, then writes a full evaluation report.

### Scoring Formula

```
weighted_avg = (0.25 × scheduling_score) + (0.25 × alignment_score) + (0.50 × workload_score)
```

Workload is weighted at 50% because total course load is considered the strongest predictor of student success.

### Traffic Light Thresholds

| Score range | Colour | Outcome |
|---|---|---|
| 76 – 100 | 🟢 GREEN | Plan looks good — no human review needed |
| 46 – 75 | 🟡 YELLOW | Borderline — advisor review required |
| 0 – 45 | 🔴 RED | Significant problems — plan flagged for rejection |

### Human-In-The-Loop (HITL) for Yellow Cases

When the synthesis node produces a yellow verdict, the LangGraph pipeline **pauses** using LangGraph's `interrupt()` mechanism. The entire graph state is saved to an in-memory checkpointer. The API returns a `status: "interrupt"` response containing the full evaluation summary.

The advisor then submits one of three decisions:

- **approve** — Accept the AI's assessment and approve the plan as-is.
- **reject** — Override the AI and reject the plan.
- **edit** — Provide corrected scores for any of the three dimensions; the synthesis node re-runs with those new values.

The pipeline resumes via `Command(resume=human_response)` and produces the final report, explicitly noting whether a human reviewed this case or whether the decision came from memory. The decision is then appended to `hitl_memory.jsonl` so future similar plans can be handled automatically.

---

## Project Structure

```
study-plan-approval-agent/
│
├── apps/
│   ├── api/
│   │   ├── main.py                  # FastAPI server — all HTTP endpoints
│   │   └── router/
│   │       ├── catalog.py           # Placeholder router (not yet implemented)
│   │       └── planner.py           # Placeholder router (not yet implemented)
│   └── ui/
│       ├── app_student.py           # KursKraft student course-selection UI
│       └── app_advisor.py           # Admin/advisor case management dashboard
│
├── configs/
│   ├── base.yaml                    # Placeholder base config
│   └── dev.yaml                     # Placeholder dev config
│
├── data/
│   ├── dev_template.db              # Pre-seeded SQLite database
│   ├── load_data.py                 # Script to initialise and seed the database
│   └── context_tables/              # Copy of CSV reference data
│       ├── course_masterlist.csv
│       ├── course_description.csv
│       ├── exams.csv
│       └── lectures.csv
│
├── docs/
│   └── diagrams/                    # Architecture diagrams and UI screenshots
│
├── src/
│   ├── main.py                      # Graph factory used by FastAPI (init_graph)
│   ├── main_graph.py                # CLI entry point for running evaluations
│   ├── graph.py                     # LangGraph pipeline assembly
│   ├── nodes.py                     # All AI node logic (memory, agents, HITL)
│   ├── state.py                     # Shared state TypedDict + Pydantic models
│   ├── tools.py                     # AI tools: CSV queries + scoring math
│   ├── object_models.py             # Pydantic output models for structured AI responses
│   ├── env_setup.py                 # LangSmith toggle and API key setup helper
│   │
│   ├── context_tables/              # CSV reference tables used by AI agents
│   │   ├── course_masterlist.csv    # All 27 courses with department and level
│   │   ├── course_description.csv   # Full names and descriptions per course
│   │   ├── exams.csv                # Exam dates and time slots
│   │   └── lectures.csv             # Lecture day and time slot per course
│   │
│   ├── db/
│   │   ├── schema.sql               # SQLite table definitions
│   │   └── queries.py               # All database read/write functions
│   │
│   ├── hitl/
│   │   └── eval_interrupt_api.py    # hitl_start() and hitl_resume() helpers
│   │
│   ├── logging/                     # Saved sample evaluation outputs (JSON)
│   │   ├── green_out.json
│   │   ├── red_out.json
│   │   ├── yellow_out.json
│   │   └── ...
│   │
│   └── prompts/
│       ├── prompt.py                # Loads templates and builds ChatPromptTemplate objects
│       └── templates/
│           ├── schedule_prompt.txt  # Scheduling agent instructions
│           ├── alignment_prompt.txt # Alignment agent instructions
│           ├── vanilla_main.txt     # Main agent prompt (non-HITL)
│           ├── interrupt_main.txt   # Main agent prompt (HITL mode)
│           ├── green_case.txt       # Sample green study plan (for testing)
│           ├── yellow_structured.txt# Sample yellow study plan (for testing)
│           ├── red_structured.txt   # Sample red study plan (for testing)
│           └── payload.txt          # Example API payloads for Swagger UI testing
│
├── tests/
│   └── unit/
│       ├── test_settings.py         # Placeholder unit tests
│       └── test_workflow_build.py   # Placeholder unit tests
│
├── requirements.txt                 # All Python dependencies (pinned versions)
├── PROJECT_EXPLAINED.md             # Deep-dive explanation of every file
└── README.md                        # This file
```

---

## Prerequisites

Before running the project, make sure you have the following:

- **Python 3.10 or later** (built and tested with Python 3.11.6)
- **A Groq API key** — free at [https://console.groq.com](https://console.groq.com). Groq hosts the LLaMA 3.3 70B model used by the AI agents.
- *(Optional)* An **OpenAI API key** if you want to use GPT models instead.
- *(Optional)* A **LangSmith API key** for tracing and debugging AI runs at [https://smith.langchain.com](https://smith.langchain.com). Tracing is disabled by default.

---

## Local Setup — Step by Step

Run every command below from the **project root directory**.

### 1. Clone the repository

```bash
git clone https://github.com/anbilly19/Study-Plan-Approval-Agent.git
cd Study-Plan-Approval-Agent
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows (Command Prompt)
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create the `.env` file

Create a file named `.env` in the project root with the following contents. Replace the placeholder values with your real keys.

```env
# Required — get a free key at https://console.groq.com
GROQ_API_KEY=your_groq_api_key_here

# Required by the Student UI to know where the backend lives
API_BASE_URL=http://localhost:8000

# Optional — needed only if you use OpenAI-based models
OPENAI_API_KEY=your_openai_api_key_here

# Optional — needed only if you enable LangSmith tracing
# Set ENABLE_LANGSMITH = True in src/env_setup.py to activate
LANGSMITH_API_KEY=your_langsmith_key_here
LANGSMITH_PROJECT=hitl_test
```

> **Tip:** If you skip creating the `.env` file, `src/env_setup.py` will prompt you interactively for missing keys the first time the server starts, and save them to `.env` automatically.

### 5. Initialise the database

This creates `data/dev_template.db` and seeds it with 27 courses, lecture schedules, exam dates, 4 demo students, and 4 sample cases in various statuses.

```bash
python data/load_data.py
```

> The repository already includes a pre-built `data/dev_template.db`, so this step is only strictly necessary if you want to reset to a clean state.

### 6. Start the FastAPI backend

```bash
uvicorn apps.api.main:app --reload
```

The server starts at **http://localhost:8000**. The `--reload` flag restarts the server automatically whenever you edit source files.

### 7. Start the Student UI

Open a **new terminal** (with the virtual environment activated):

```bash
streamlit run apps/ui/app_student.py
```

Opens at **http://localhost:8501**

### 8. Start the Admin Dashboard

Open another **new terminal** (with the virtual environment activated):

```bash
streamlit run apps/ui/app_advisor.py
```

Opens at **http://localhost:8502**

### Demo credentials

Both the Student UI and the Admin Dashboard use the same demo login:

| Field | Value |
|---|---|
| Username | `1` |
| Password | `1` |

### 9. (Optional) Run the AI pipeline from the CLI

To run a full evaluation directly in the terminal without starting the server:

```bash
python -m src.main_graph
```

This evaluates the built-in yellow-case example plan (Leo, Economics major) with HITL enabled. The terminal will print the three scores and prompt you to type `approve`, `reject`, or `edit` to simulate the advisor decision.

---

## How to Use It

### Student flow

1. Open the KursKraft Student UI at `http://localhost:8501` and log in.
2. Select your **major** and **minor** from the dropdowns.
3. Browse courses by department. Click **➕ Add** on any course you want. Your live schedule appears at the top as you build it.
4. Use **🎲 Random Select** to pick a random set of N courses from a department, or browse and add manually.
5. Review the **My Course Schedule** table — it shows course code, name, time, professor, and credits.
6. Click **Request for Approval**. Your selection is sent to the backend and saved with status `Pending`.

![UI_shots](./docs/diagrams/UI_2.jpeg)

![UI_shots](./docs/diagrams/UI_3.jpeg)

### Advisor flow

1. Open the Admin Dashboard at `http://localhost:8502` and log in.
2. The dashboard shows summary statistics across all cases (total, pending, under review, approved, rejected).
3. Use the **Status**, **Semester**, and **Search** filters to find cases.
4. Click **View Details** on any case to expand it and see the full course list, metadata, and action buttons.
5. Click **✅ Approve** or **❌ Reject** to update the case status in the database immediately.

![UI_shots](./docs/diagrams/UI_4.jpeg)

![UI_shots](./docs/diagrams/UI_5.jpeg)

### AI evaluation flow (via API)

The full AI evaluation is accessible through the FastAPI backend. Use the Swagger UI to try it interactively:

```
http://localhost:8000/docs
```

**Step 1 — Start an evaluation:**

```
POST /admin/agent/evaluate/hitl/start
```

```json
{
  "study_plan": "Student Name: Leo\nMinor: International Business\nMajor: Economics\nCourse Selected:\nECO-101: Principles of Microeconomics\nECO-220: Intermediate Macroeconomics\nIB-400: International Business Strategy\nMKT-300: Consumer Behavior\nFIN-210: Corporate Finance\nBUS-310: Operations Management\nHRM-200: Human Resource Management"
}
```

For green or red plans, the response contains `"status": "complete"` and the full evaluation. For yellow plans, it returns `"status": "interrupt"` with the evaluation summary and a `thread_id`.

**Step 2 — Submit a human decision (yellow cases only):**

```
POST /admin/agent/evaluate/hitl/decision
```

```json
{
  "thread_id": "the-thread-id-from-the-interrupt-response",
  "decision": "approve"
}
```

Or to override scores:

```json
{
  "thread_id": "the-thread-id-from-the-interrupt-response",
  "decision": "edit",
  "edited_scores": {
    "scheduling_score": 85,
    "alignment_score": 70,
    "workload_score": 60
  }
}
```

---

## API Reference

The FastAPI backend exposes the following endpoints. Full interactive documentation (with request/response schemas and a "Try it out" button) is available at **http://localhost:8000/docs**.

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check — returns `{"status": "ok"}` |
| `GET` | `/courses` | Returns all available courses grouped by department |
| `POST` | `/approval` | Saves a student's course selection to the database (sets status to `Pending`) |
| `GET` | `/admin/cases` | Returns all course enrollment cases (used by the admin dashboard) |
| `PATCH` | `/admin/cases/{case_id}/status` | Updates a case status to `Approved`, `Rejected`, or `Under Review` |
| `POST` | `/admin/agent/evaluate/hitl/start` | Starts an AI evaluation; returns `complete` or `interrupt` |
| `POST` | `/admin/agent/evaluate/hitl/decision` | Submits a human decision (`approve`, `reject`, or `edit`) to resume an interrupted evaluation |

### Example: start a green-case evaluation

```bash
curl -X POST http://localhost:8000/admin/agent/evaluate/hitl/start \
  -H "Content-Type: application/json" \
  -d '{
    "study_plan": "Name: Maria\nMajor: Computer Science\nMinor: Business Administration\nCourses Selected:\nCSC-101: Introduction to Programming\nCSC-250: Data Structures and Algorithms\nCSC-310: Database Systems\nBUS-101: Introduction to Business Administration\nBUS-310: Operations Management\nHRM-200: Human Resource Management"
  }'
```

---

## Tech Stack

| Library | Version (pinned) | Purpose |
|---|---|---|
| **LangGraph** | 1.0.4 | Stateful AI pipeline with pause-and-resume (HITL) |
| **LangChain** | 1.1.0 | Agent creation, prompt templates, tool binding |
| **langchain-groq** | 1.0.0 | Groq-hosted LLaMA 3.3 70B language model client |
| **FastAPI** | 0.121.1 | HTTP API server |
| **Uvicorn** | 0.38.0 | ASGI server for FastAPI |
| **Streamlit** | 1.51.0 | Student UI and admin dashboard |
| **Pydantic** | 2.11.7 | Strict data validation for all AI inputs/outputs |
| **Pandas** | 2.3.0 | CSV-backed course data tables queried by AI agents |
| **SQLite** | stdlib | Case storage (no installation required) |
| **python-dotenv** | 1.2.1 | `.env` file loading |

The default AI model is **LLaMA 3.3 70B Versatile** (`llama-3.3-70b-versatile`), run via Groq. Temperature is set to `0.0` for deterministic, reproducible evaluations. A faster alternative, **LLaMA 3.1 8B Instant** (`llama-3.1-8b-instant`), is also defined as a constant in `src/main.py` and can be passed as the `model_name` parameter.

---

## Known Limitations and Future Improvements

The project is a working prototype. The following gaps are visible from the code and are worth addressing before any production use:

- **Demo-only authentication**: Both UIs hardcode credentials as `{"1": "1"}`. There is no real user management, session tokens, or role-based access control.
- **SQLite is not production-scale**: SQLite is file-based and does not support concurrent writes well. A production deployment would need PostgreSQL or another multi-client database.
- **Placeholder config files**: `configs/base.yaml` and `configs/dev.yaml` are empty stubs. Environment-specific configuration is currently handled through environment variables only.
- **Placeholder API routers**: `apps/api/router/catalog.py` and `apps/api/router/planner.py` are empty. All endpoints currently live in `apps/api/main.py`.
- **No tests written**: `tests/unit/test_settings.py` and `tests/unit/test_workflow_build.py` exist but contain no test code.
- **Memory system is a flat file**: `hitl_memory.jsonl` grows unboundedly and is capped at the last 2,000 entries in memory. A vector database (e.g., ChromaDB, pgvector) would enable more accurate semantic similarity search at scale.
- **"AI Evaluate" button in admin dashboard**: The admin UI's "🤖 AI Evaluate" button currently calls the `/health` endpoint rather than the HITL evaluation pipeline. Wiring this to `/admin/agent/evaluate/hitl/start` is the natural next step.
- **CORS allows all origins**: `allow_origins=["*"]` is convenient for local development but must be restricted before production deployment.
- **CSV context tables are static**: The course catalogue (courses, exam dates, lecture slots) lives in CSV files. A production system would manage this through the database and an admin CRUD interface.

---

## Python Version

Built and tested with **Python 3.11.6**.

Minimum requirement: **Python 3.10+**
