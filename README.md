# AgentCompanion - Multi-Agent AI Travel Planner

AgentCompanion is a Python travel-planning application that uses LangGraph, Groq, Tavily, Aviationstack, PostgreSQL, and FastAPI.

The application can:

- Search live flights through Aviationstack.
- Search hotel information through Tavily.
- Create a travel itinerary with Groq.
- Save conversation/checkpoint state in PostgreSQL.
- Run from a command-line test script or a FastAPI web interface.

## Requirements

- Python 3.11 or newer
- Git
- A Groq API key
- A Tavily API key
- An Aviationstack API key
- A reachable PostgreSQL database
- Internet access

The project currently uses `openai/gpt-oss-120b` in `backend.py`. Groq model availability can vary by account. If your account cannot use that model, replace it with another chat model shown by your Groq account's model list.

## 1. Clone the project

```bash
git clone https://github.com/AkilaRaju/AgentCompanion-A-Multi-Agent-AI-Travel-Planning-System.git
cd AgentCompanion-A-Multi-Agent-AI-Travel-Planning-System
```

## 2. Create a virtual environment

### Windows PowerShell

```powershell
py -3.11 -m venv venv
```

If Python 3.11 is not available through `py`, use:

```powershell
python -m venv venv
```

### macOS/Linux

```bash
python3 -m venv venv
```

## 3. Activate the virtual environment

### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

### Windows Command Prompt

```cmd
venv\Scripts\activate.bat
```

### macOS/Linux

```bash
source venv/bin/activate
```

After activation, the terminal prompt normally begins with `(venv)`.

## 4. Install dependencies

Run this from the project root:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows, if `python` is not pointing to the virtual environment, use:

```powershell
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 5. Create the `.env` file

Create a file named `.env` in the project root.

Add:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=postgresql://username:password@host:5432/database
DEFAULT_ORIGIN_IATA=DAC
```

Notes:

- `GROQ_API_KEY` is required by `backend.py`.
- `TAVILY_API_KEY` is required when hotel search is executed.
- `AVIATIONSTACK_API_KEY` is required for live flight requests.
- `DATABASE_URL` is required because `backend.py` creates the LangGraph PostgreSQL checkpointer at import time.
- `DEFAULT_ORIGIN_IATA` is optional. It defaults to `DAC`.
- Never commit `.env`. It is ignored by `.gitignore`.
- Never share real API keys or database passwords.

### API key providers

- Groq: https://console.groq.com/
- Tavily: https://tavily.com/
- Aviationstack: https://aviationstack.com/

### PostgreSQL URL examples

Hosted PostgreSQL with SSL:

```env
DATABASE_URL=postgresql://username:password@host:5432/database?sslmode=require
```

Local PostgreSQL without SSL:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/database?sslmode=disable
```

The application automatically adds `?sslmode=require` or `&sslmode=require` if `sslmode=` is not present. Therefore, use `sslmode=disable` explicitly for a local PostgreSQL server that does not support SSL.

## 6. Select the Python interpreter in VS Code

The project contains:

```text
.vscode/settings.json
```

It sets the default interpreter path to:

```text
venv\Scripts\python.exe
```

In VS Code:

1. Open the project root folder, not only the `tools` folder.
2. Press `Ctrl + Shift + P`.
3. Run `Python: Select Interpreter`.
4. Select:

```text
venv\Scripts\python.exe
```

If the interpreter is not listed, choose `Enter interpreter path` and browse to the project `venv\Scripts\python.exe`.

After changing the interpreter, reload VS Code:

1. Press `Ctrl + Shift + P`.
2. Run `Developer: Reload Window`.

The interpreter must be the project virtual environment. Otherwise, VS Code/Pylance may report unresolved imports even when the terminal Python has the packages installed.

## 7. Verify imports and dependencies

From the project root:

```powershell
.\venv\Scripts\python.exe -c "import certifi, airportsdata, pycountry, requests, dotenv, tavily, langchain_groq, langchain_core, langgraph, psycopg, fastapi, uvicorn, pydantic, jinja2; from langgraph.checkpoint.postgres import PostgresSaver; from tools.tavily_tool import tavily_search; from tools.flight_tool import search_flights; from backend import run_travel_agent; print('All imports OK')"
```

Check dependency consistency:

```powershell
.\venv\Scripts\python.exe -m pip check
```

Expected result:

```text
No broken requirements found.
```

## 8. Run the command-line test

Run:

```powershell
.\venv\Scripts\python.exe test.py
```

Enter a request such as:

```text
plan from India to Mumbai
```

The test script:

- Imports the travel agent.
- Asks for a travel request.
- Runs `run_travel_agent`.
- Prints the final answer.

The database must be reachable because `backend.py` connects to PostgreSQL during import.

## 9. Run the FastAPI web application

### Option A: Run `app.py`

```powershell
.\venv\Scripts\python.exe app.py
```

### Option B: Run Uvicorn directly

```powershell
.\venv\Scripts\python.exe -m uvicorn app:app --reload
```

Open:

```text
http://127.0.0.1:8000/
```

Health check:

```text
http://127.0.0.1:8000/health
```

API endpoint:

```text
POST http://127.0.0.1:8000/api/travel
```

Example JSON body:

```json
{
  "message": "Plan a 7-day trip from Bangladesh to Japan",
  "thread_id": "user_001"
}
```

## Project structure

```text
AgentCompanion-A-Multi-Agent-AI-Travel-Planning-System/
├── app.py                 FastAPI web application
├── backend.py             LangGraph agents, Groq LLM, PostgreSQL checkpointer
├── test.py                Command-line test runner
├── requirements.txt       Python dependencies
├── .env                   Local secrets; not committed
├── .vscode/
│   └── settings.json      VS Code project interpreter setting
├── tools/
│   ├── flight_tool.py     Flight parsing and Aviationstack search
│   └── tavily_tool.py     Tavily hotel/search client
├── static/
│   ├── style.css
│   └── script.js
└── template/
    └── index.html         FastAPI frontend HTML
```

## Troubleshooting

### `ModuleNotFoundError`

Example:

```text
ModuleNotFoundError: No module named 'tavily'
```

Install dependencies into the project virtual environment:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Do not use a global `pip` when the project virtual environment is intended.

### `Import "tools.tavily_tool" could not be resolved`

Check:

1. VS Code opened the project root folder.
2. `Python: Select Interpreter` selected `venv\Scripts\python.exe`.
3. The terminal working directory is the project root.
4. VS Code was reloaded after changing the interpreter.

The local import:

```python
from tools.tavily_tool import tavily_search
```

requires the project root to be on Python's import path.

### `GROQ_API_KEY is missing`

Create `.env` in the project root and add:

```env
GROQ_API_KEY=your_groq_api_key
```

The `.env` file must be in the project root because `load_dotenv()` searches from the current environment and project startup location.

### `model_not_found` or no access to the model

The current model in `backend.py` is:

```python
model="openai/gpt-oss-120b"
```

Groq model availability varies by account and can change.

If your account does not have this model:

1. Check the models available to your Groq account.
2. Replace the model string in `backend.py` with an available chat model.
3. Run `test.py` again.

### PostgreSQL connection errors

Check:

- `DATABASE_URL` exists in `.env`.
- The database host is reachable.
- The username/password/database name are correct.
- The database server accepts the configured SSL mode.
- Hosted PostgreSQL URLs usually use `sslmode=require`.
- Local PostgreSQL URLs should use `sslmode=disable` if SSL is unavailable.

### `TAVILY_API_KEY is not set`

Add:

```env
TAVILY_API_KEY=your_tavily_api_key
```

The Tavily client is created lazily, so importing `tools.tavily_tool` does not require the key. The key is required when `tavily_search()` is called.

### FastAPI template error

The template folder is named:

```text
template/
```

`app.py` uses:

```python
directory=str(BASE_DIR / "template")
```

Do not rename the folder to `templates` unless you also update `app.py`.

### `pip check` reports conflicts

Run:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

If conflicts remain, recreate the virtual environment:

```powershell
Remove-Item -Recurse -Force .\venv
py -3.11 -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Only remove the `venv` folder when you are sure it is the project virtual environment.

## Security

- Never commit `.env`.
- Never commit API keys or database passwords.
- Rotate any key that was shared publicly or committed to Git history.
- Use a separate database/user for development where possible.
