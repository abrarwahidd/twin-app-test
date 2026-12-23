# AI Digital Twin

Chat app that represents Abrar Wahid using a FastAPI backend, OpenAI, and a Next.js frontend.

## Project layout

```text
backend/   FastAPI API, persona data, and AWS Lambda deployment script
frontend/  Next.js chat interface
memory/    Local conversation history as JSON files
```

## Requirements

- Python 3.12+
- Node.js and npm
- OpenAI API key
- Docker, only to build the AWS Lambda package

## Run locally

### Backend

```bash
cd backend
uv sync
```

Create `backend/.env`:

```env
OPENAI_API_KEY=your_openai_api_key
CORS_ORIGINS=http://localhost:3000
USE_S3=false
MEMORY_DIR=../memory
```

Start the API from `backend/` so persona data paths resolve:

```bash
uvicorn server:app --reload
```

API runs at `http://localhost:8000`. Check `http://localhost:8000/health` for status.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`. The chat currently sends requests to a hard-coded API Gateway URL in `frontend/components/twin.tsx`; change that URL to `http://localhost:8000/chat` for local use.

## API

- `GET /` — API and storage status
- `GET /health` — health status
- `POST /chat` — send a message and receive a reply
- `GET /conversation/{session_id}` — retrieve saved conversation

Example request:

```json
{
  "message": "Tell me about your AI experience",
  "session_id": null
}
```

Response includes `response` and `session_id`. Send the returned session ID on later requests to continue that conversation.

## Conversation storage

By default, each conversation is saved to `memory/<session_id>.json`. To use S3, set `USE_S3=true` and `S3_BUCKET` in `backend/.env`, then configure AWS credentials and permissions in the runtime environment.

## AWS Lambda package

From `backend/`, run:

```bash
uv run deploy.py
```

This uses Docker to build `lambda-deployment.zip` for Python 3.12 on x86_64. Configure Lambda handler as `lambda_handler.handler` and set required environment variables, including `OPENAI_API_KEY` and storage settings.

## Persona data

Edit `backend/data/facts.json`, `summary.txt`, `style.txt`, or `linkedin.pdf` to update the information used to build the digital-twin prompt. Do not commit API keys or other secrets.
