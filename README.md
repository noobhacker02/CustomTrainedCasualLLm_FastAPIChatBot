# Causal LLM Chat App (FastAPI + React)

A FastAPI backend that serves a custom fine-tuned Hugging Face causal language model, plus a React chat interface that talks to it.

<img width="1918" height="963" alt="Chat interface" src="https://github.com/user-attachments/assets/8e87f2aa-d6c1-4a2b-9dc4-1d5a98c7a5d8" />
<img width="1911" height="968" alt="Chat interface, conversation" src="https://github.com/user-attachments/assets/2e4349ee-0b75-45b7-80d6-392e3e65ed80" />

## What it does

- `Back/main.py` loads a Hugging Face causal LM once at startup (default model: `Noobhacker69/Causal_LLM_model-customfinetune_wiki`, overridable with the `HF_MODEL_ID` environment variable) and uses a CUDA GPU if available, otherwise the CPU.
- `GET /` returns a status message with the model ID and device.
- `POST /generate` takes a prompt and returns the generated continuation. Request fields: `prompt` (required), `max_new_tokens` (default 100), `temperature` (0.8), `top_p` (0.95), `do_sample` (true). The prompt is truncated to 512 tokens. The response contains `generated_text`, `model_id` and `device`.
- `Front/` is a React chat UI styled with Tailwind CSS that sends each message to `http://localhost:8000/generate` (with `max_new_tokens` 150 and `temperature` 0.2) and shows the reply.

## Tech stack

- Backend: Python, FastAPI, Uvicorn, Hugging Face Transformers, PyTorch, Accelerate
- Frontend: React, Vite-style entry files (`main.jsx`), Tailwind CSS
- Optional: Docker

## Project structure

| Path | Description |
| --- | --- |
| `Back/main.py` | FastAPI app (model loading, `/` and `/generate`) |
| `Back/requirements.txt` | Pinned Python dependencies (PyTorch CUDA 11.8 build) |
| `Back/Dockerfile.txt` | Dockerfile for the backend (rename to `Dockerfile` to use it) |
| `Front/App.jsx`, `main.jsx` | React chat component and entry point |
| `Front/App.css`, `index.css` | Styles (`index.css` imports Tailwind) |

## Setup and run

### Backend

```bash
cd Back
python -m venv venv
# Windows: venv\Scripts\activate    |  macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The first start downloads the model from Hugging Face. Interactive API docs are at `http://localhost:8000/docs`.

To use another model: set `HF_MODEL_ID` before starting (for example `HF_MODEL_ID=gpt2`).

Docker (CPU, no GPU passthrough as written):

```bash
cd Back
cp Dockerfile.txt Dockerfile
docker build -t causal-llm-api .
docker run -p 8000:8000 causal-llm-api
```

### Frontend

The repo only contains the source files (`Front/`), not a `package.json` or Vite config. Create a Vite React project, add Tailwind CSS, then copy these files into its `src/` folder (`main.jsx` imports `/src/App.jsx` and `/src/index.css`):

```bash
npm create vite@latest chat-ui -- --template react
cd chat-ui
npm install
npm install tailwindcss @tailwindcss/vite   # index.css uses: @import "tailwindcss";
# copy App.jsx, App.css, index.css, main.jsx from Front/ into src/ and enable the Tailwind Vite plugin
npm run dev
```

Open the Vite URL (usually `http://localhost:5173`). The backend must be running on port 8000, since the API URL is hard-coded in `App.jsx`.

## Notes and limitations

- The backend has no authentication and CORS allows all origins; it is meant for local development.
- Each request is independent: the model receives only the current prompt, not the earlier chat messages.
- `requirements.txt` pins `torch==2.1.2+cu118`; on a machine without CUDA 11.8, install a matching CPU build of PyTorch instead.
