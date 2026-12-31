# ✈️ AgentCompanion – Multi-Agent AI Travel Planner

An AI-powered travel planning application built using **Python, LangGraph, Groq, Tavily, Aviationstack, PostgreSQL, and FastAPI**.

AgentCompanion integrates multiple AI-powered capabilities to help users search for flights, discover accommodation options, and generate personalized travel itineraries through an intelligent multi-agent workflow.

<p align="center">
  <a href="https://agentcompanion-a-multi-agent-ai-travel.onrender.com">
    <img src="https://img.shields.io/badge/Live%20Demo-Visit%20Application-brightgreen?style=for-the-badge" alt="Live Demo"/>
  </a>
  <img src="https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/LangGraph-Multi--Agent-orange?style=for-the-badge" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/Deployment-Render-purple?style=for-the-badge" alt="Render"/>
</p>

---

## 🌍 Live Demo

**Explore the deployed application:**

https://agentcompanion-a-multi-agent-ai-travel.onrender.com

> **Note:** The application is hosted on Render's free tier. After inactivity, the service may spin down, and the first request can take approximately 50 seconds or more to respond.

---

## ✨ Features

- **Live Flight Search:** Retrieves flight information using the Aviationstack API.
- **Hotel Information Search:** Uses Tavily to discover relevant hotel and accommodation information.
- **AI-Powered Itinerary Generation:** Generates personalized travel itineraries using Groq-powered language models.
- **Multi-Agent Workflow:** Uses LangGraph to coordinate travel-planning tasks.
- **Persistent Conversation State:** Stores conversation and checkpoint information using PostgreSQL.
- **Interactive Web Interface:** Provides a FastAPI-powered interface for submitting travel requests.
- **Command-Line Testing:** Supports testing through a Python command-line script.

---

## 🧠 Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python 3.11+ |
| AI Orchestration | LangGraph |
| Large Language Model | Groq |
| Web Search | Tavily |
| Flight Information | Aviationstack |
| Backend Framework | FastAPI |
| Database | PostgreSQL |
| Checkpoint Management | LangGraph PostgreSQL Checkpointer |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Docker, Render |
| Version Control | Git, GitHub |

---

## 🏗️ How It Works

AgentCompanion combines AI orchestration, external APIs, and persistent storage to process travel-planning requests.

### Workflow

1. The user submits a travel request through the web interface.
2. FastAPI receives and processes the request.
3. LangGraph coordinates the travel-planning workflow.
4. Groq generates AI-powered travel responses and itineraries.
5. Tavily searches for hotel and accommodation information.
6. Aviationstack retrieves flight information.
7. PostgreSQL stores conversation and checkpoint state.
8. The generated travel response is returned to the user.

---

## 📸 Application Screenshots

Add your actual application screenshots here.

Create a `screenshots` folder in the project root and add your screenshots.

Example:

```markdown
![AgentCompanion Homepage](screenshots/homepage.png)
```

You can add more screenshots:

```markdown
![Travel Planning Results](screenshots/travel-results.png)
```

---

## 📁 Project Structure

```text
AgentCompanion-A-Multi-Agent-AI-Travel-Planning-System/
│
├── app.py                 # FastAPI web application
├── backend.py             # LangGraph workflow and AI integration
├── test.py                # Command-line test runner
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (not committed)
│
├── .vscode/
│   └── settings.json      # VS Code configuration
│
├── tools/
│   ├── flight_tool.py     # Aviationstack flight search
│   └── tavily_tool.py     # Tavily search integration
│
├── static/
│   ├── style.css          # Frontend styling
│   └── script.js          # Frontend JavaScript
│
└── template/
    └── index.html         # FastAPI frontend template
```

---

# ⚙️ Installation and Setup

Follow these steps to run AgentCompanion locally.

## Prerequisites

Make sure you have the following installed:

- Python 3.11 or newer
- Git
- A Groq API key
- A Tavily API key
- An Aviationstack API key
- A reachable PostgreSQL database
- Internet connection

## 1. Clone the Repository

```bash
git clone https://github.com/AkilaRaju/AgentCompanion-A-Multi-Agent-AI-Travel-Planning-System.git

cd AgentCompanion-A-Multi-Agent-AI-Travel-Planning-System
```

## 2. Create a Virtual Environment

**Windows:**

```powershell
python -m venv venv
```

**macOS/Linux:**

```bash
python3 -m venv venv
```

## 3. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

.\venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```cmd
venv\Scripts\activate.bat
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

After activation, your terminal should display `(venv)`.

## 4. Install Dependencies

Upgrade pip and install the project dependencies:

```bash
python -m pip install --upgrade pip

python -m pip install -r requirements.txt
```

**Note:** Run these commands after activating your virtual environment.

## 5. Configure Environment Variables

Create a file named `.env` in the project root directory.

Add the following configuration:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=postgresql://username:password@host:5432/database
DEFAULT_ORIGIN_IATA=DAC
```

### API Key Providers

| Service | Purpose | API Key |
|---|---|---|
| Groq | AI itinerary generation | https://console.groq.com/ |
| Tavily | Hotel and web search | https://tavily.com/ |
| Aviationstack | Flight information | https://aviationstack.com/ |

### Environment Variable Details

- `GROQ_API_KEY`: Required for Groq model integration.
- `TAVILY_API_KEY`: Required when hotel search is executed.
- `AVIATIONSTACK_API_KEY`: Required for flight search requests.
- `DATABASE_URL`: Required for PostgreSQL connectivity and LangGraph checkpoint storage.
- `DEFAULT_ORIGIN_IATA`: Optional default airport code. Defaults to `DAC`.

**Security:** Never commit your `.env` file or expose your API keys and database credentials publicly. The file should be ignored by `.gitignore`.

### PostgreSQL Configuration

For hosted PostgreSQL:

```env
DATABASE_URL=postgresql://username:password@host:5432/database?sslmode=require
```

For local PostgreSQL:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/database?sslmode=disable
```

The application automatically adds `sslmode=require` when an SSL mode is not specified. Use `sslmode=disable` for a local PostgreSQL server that does not support SSL.

---

## 6. Configure Python Interpreter in VS Code

1. Open the project root directory in VS Code.
2. Press `Ctrl + Shift + P`.
3. Select `Python: Select Interpreter`.
4. Choose the Python interpreter from your project's virtual environment.
5. Reload VS Code if necessary.

Make sure VS Code uses the same virtual environment where the dependencies were installed.

---

## 7. Verify Dependencies

Check whether all installed packages have compatible dependencies:

```bash
python -m pip check
```

Expected output:

```text
No broken requirements found.
```

You can also verify the project imports:

```bash
python -c "import certifi, airportsdata, pycountry, requests, dotenv, tavily, langchain_groq, langchain_core, langgraph, psycopg, fastapi, uvicorn, pydantic, jinja2; from langgraph.checkpoint.postgres import PostgresSaver; from tools.tavily_tool import tavily_search; from tools.flight_tool import search_flights; from backend import run_travel_agent; print('All imports OK')"
```

**Note:** This import verification also initializes the backend, so the PostgreSQL database and required environment configuration must be available.

---

# ▶️ Running the Application

## 8. Run the Command-Line Application

Execute:

```bash
python test.py
```

Example travel request:

```text
Plan a trip from India to Mumbai.
```

The command-line script:

1. Imports the travel agent.
2. Accepts a travel request.
3. Executes the LangGraph workflow.
4. Displays the generated travel response.

**Note:** PostgreSQL must be reachable because the backend initializes its PostgreSQL checkpointer during import.

## 9. Run the FastAPI Web Application

### Option A: Run using app.py

```bash
python app.py
```

### Option B: Run using Uvicorn

```bash
python -m uvicorn app:app --reload
```

Open your browser:

```text
http://127.0.0.1:8000/
```

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application homepage |
| GET | `/health` | Application health check |
| POST | `/api/travel` | Submit a travel-planning request |

### Example API Request

**Endpoint:**

```text
POST http://127.0.0.1:8000/api/travel
```

**JSON Request Body:**

```json
{
  "message": "Plan a 7-day trip from Bangladesh to Japan",
  "thread_id": "user_001"
}
```

---

# 🔧 Troubleshooting

## 1. ModuleNotFoundError

Example:

```text
ModuleNotFoundError: No module named 'tavily'
```

**Solution:**

Make sure the virtual environment is activated and install the dependencies again:

```bash
python -m pip install -r requirements.txt
```

## 2. GROQ_API_KEY is Missing

**Solution:**

Verify that your `.env` file exists in the project root and contains a valid Groq API key.

```env
GROQ_API_KEY=your_groq_api_key
```

## 3. Groq Model Not Found

The project currently uses the following model in `backend.py`:

```python
model="openai/gpt-oss-120b"
```

Groq model availability can vary by account.

If the model is unavailable:

1. Check the models available in your Groq account.
2. Replace the model name in `backend.py`.
3. Run the application again.

## 4. PostgreSQL Connection Errors

Check the following:

- Database credentials are correct.
- PostgreSQL server is running and reachable.
- Database name and port are correct.
- SSL configuration matches your database provider.
- `DATABASE_URL` is correctly configured in `.env`.

## 5. Tavily API Key Errors

Ensure the following variable is present in `.env`:

```env
TAVILY_API_KEY=your_tavily_api_key
```

The Tavily client is created lazily, so the key is required when the search function is executed.

## 6. FastAPI Template Error

The project uses a directory named:

```text
template/
```

The application references it through:

```python
directory=str(BASE_DIR / "template")
```

Keep the directory name consistent with the application configuration.

## 7. Python Import Errors in VS Code

Check the following:

1. Open the project root directory.
2. Select the correct Python interpreter.
3. Activate the project virtual environment.
4. Install the required dependencies.
5. Reload VS Code if necessary.

---

# ☁️ Deployment

AgentCompanion is deployed using **Docker on Render**.

**Live Deployment URL:**

https://agentcompanion-a-multi-agent-ai-travel.onrender.com

The Render service is connected to the GitHub repository and deploys from the `main` branch.

---

# 🔐 Security

- Never commit `.env` files.
- Never expose API keys or database passwords.
- Store sensitive configuration in environment variables.
- Rotate API keys if they are accidentally exposed.
- Use secure database connections and appropriate database permissions.

---

## 👩‍💻 Author

**Akila Raju**

GitHub: [@AkilaRaju](https://github.com/AkilaRaju)

Project Repository:

[AgentCompanion – Multi-Agent AI Travel Planner](https://github.com/AkilaRaju/AgentCompanion-A-Multi-Agent-AI-Travel-Planning-System)

Live Application:

[Explore AgentCompanion](https://agentcompanion-a-multi-agent-ai-travel.onrender.com)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>

<p align="center">
  <b>Built with Python, AI, and a passion for intelligent travel planning. ✈️</b>
</p>