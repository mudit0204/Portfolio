# Portfolio

Add details about the project

## Features
- Core functionality overview
- Issue-driven automated patch generation
- Streamed execution status

## Tech Stack
- Frontend: React + Vite
- Middleware: Node.js + Express
- Backend: Python + FastAPI
- LLM Runtime: OpenHands + Ollama/Gemini

## Project Structure
- frontend/: UI dashboard and issue pages
- middleware/: API gateway and SSE proxy
- backend/agent/: orchestration and reasoning
- git_manager/: clone/apply/commit operations

## Workflow / How It Works
1. Fetch issue metadata from GitHub
2. Clone repo and create a fix branch
3. Run OpenHands or direct LLM fallback
4. Apply patch, commit, push, and open PR

## Installation & Setup
1. Install Python, Node.js, Docker
2. Configure environment variables
3. Start backend, middleware, and frontend

## Environment Variables
- GITHUB_TOKEN
- LLM_PROVIDER
- GEMINI_API_KEY or OLLAMA_* settings

## Usage
1. Open the dashboard
2. Select an issue
3. Trigger PatchPilot run

## Limitations
- LLM output quality varies by model
- OpenHands startup adds overhead for small tasks
- Patch application can fail for malformed model diffs

## Future Scope
- Smarter task classification for fast path
- Better patch validation and auto-repair
- Richer run diagnostics and retries
