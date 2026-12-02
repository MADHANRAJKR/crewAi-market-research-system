# CrewAI Multi-Agent Market Research System

A Python application with three specialised agents:
- **Researcher:** gathers market information and sources.
- **Analyst:** analyses trends, competitors, SWOT, opportunities and risks.
- **Writer:** creates a structured market research report.

## Setup (Windows PowerShell)
```powershell
py -m venv .venv
.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```
Add your LLM API key to `.env`. Optional live web search needs `SERPER_API_KEY`. Never commit `.env`.

## Run
```powershell
python main.py --topic "Electric vehicle market in India"
```
API:
```powershell
uvicorn app:app --reload
```
Open `http://127.0.0.1:8000/docs`. `POST /run-crew` accepts `{"topic":"Electric vehicle market in India"}` and returns a task ID. Poll `GET /tasks/{task_id}`.

## Structure
`agents.py` defines the agents; `tasks.py` defines their tasks; `crew.py` orchestrates them; `main.py` is the CLI; `app.py` provides FastAPI; `tools/` contains optional search; `utils/` saves reports; `docs/` contains architecture, summary, viva and demo notes.

## Workflow
User topic → Researcher → Analyst → Writer → Markdown report in `reports/`. The workflow uses CrewAI sequential orchestration and shares task context.

## Tests
```powershell
pytest -q
```
Tests do not call paid LLM APIs.

## GitHub
```powershell
git init
git add .
git commit -m "feat: build CrewAI market research multi-agent system"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/crewai-market-research.git
git push -u origin main
```
Replace the remote with your real repository URL. Upload the ZIP if you have not pushed to GitHub.

## Important
This is an educational prototype. LLM output may contain errors; verify claims and sources. Search needs a Serper key. In-memory task history clears when the API restarts. Complete `docs/project_summary.md` with real personal details, actual test results, screenshots and demo link before submission.
