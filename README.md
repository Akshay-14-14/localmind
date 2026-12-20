# LocalMind AI

A private AI assistant that runs entirely on your own computer. It uses a language model served by
[Ollama](https://ollama.com). There are no cloud APIs, no API keys and no telemetry.

## Features

| Feature | What it does |
|---|---|
| Chat | Streaming replies, stop button, saved sessions, model picker, context trimming |
| Documents (RAG) | Import PDF, TXT, MD, DOCX, CSV; ask questions; answers cite the source passage; says "not found" instead of guessing |
| Long-term memory | Remembers facts you approve; search, edit and delete them; secrets and ID numbers are never stored |
| Voice | Speech to text (faster-whisper) and text to speech (Piper), both offline |
| Local tools | Create notes, read and search files in a workspace folder, open allowed apps, system info. Risky actions ask for your confirmation |
| Reminders | "Remind me to study tomorrow 5pm"; alerts while the app is open |
| Auto mode | The orchestrator decides per message whether to use plain chat, documents, memory or tools |
| Offline check | Status panel shows whether this app tried any non-local connection |

## Requirements

- Windows 11 (developed for Ryzen 5 7000, 16 GB RAM, RTX 3050 6 GB)
- Python 3.11 to 3.13 (tick "Add python.exe to PATH" when installing)
- Node.js 18 or newer
- [Ollama](https://ollama.com) with at least one model:
  ```powershell
  ollama pull qwen2.5-coder:3b     # about 1.9 GB, comfortable on 6 GB VRAM
  ollama pull qwen2.5-coder:7b     # about 4.7 GB, better quality, may not fit fully on the GPU
  ```

## Setup (one time, needs internet)

Open PowerShell in the project folder:

```powershell
cd path\to\LocalMind-AI
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass     # needed once per PowerShell window
.\scripts\setup.ps1
```

`setup.ps1` creates a virtual environment, installs the Python and npm packages and creates `.env`. It asks
before installing the larger optional packages:

- **Document search** (ChromaDB, PyTorch CPU, PyMuPDF; several hundred MB). Afterwards run
  `.\scripts\download_embedding_model.ps1` once.
- **Voice** (faster-whisper, Piper). Afterwards run `.\scripts\download_voice_models.ps1` once.

Both download scripts ask before downloading anything. The setup never downloads an AI chat model.

Then open `.env` and set the model you have:

```
LOCALMIND_DEFAULT_MODEL=qwen2.5-coder:3b
```

## Run

Make sure Ollama is running (`ollama serve` or the Ollama app), then use two PowerShell windows. In each, run the
`cd` and `Set-ExecutionPolicy` lines above, then:

```powershell
.\scripts\run_backend.ps1      # window 1 -> http://127.0.0.1:8000
.\scripts\run_frontend.ps1     # window 2 -> open http://127.0.0.1:5173
```

Open **http://127.0.0.1:5173** (or `localhost`). Voice needs that address or `localhost` because browsers only
allow the microphone on secure origins. The status panel should show Ollama running and your model present.

## Using it

- **Auto** chip (composer): on by default. LocalMind picks documents, memory or tools per message and shows
  "Routed: ..." under the reply. Switch it off to use only the chips you select.
- **Documents**: open the Documents page, import files, wait for "ready", then ask questions.
- **Memory**: say "Remember that I am preparing for a data analyst internship" and approve the card.
- **Tools**: turn on "Use tools" or use Auto. Files are limited to the `workspace\` folder. Opening an app and
  overwriting files always asks first.
- **Reminders**: "Remind me in 30 minutes to stretch". Keep the tab open to be alerted; allow browser notifications for popups.
- **Voice**: on the Voice page, allow the microphone and record; use "Read aloud" on any reply.

A 15-minute check of every feature is in `docs/DEMO_WORKFLOW.md`.

## Configuration

Settings live in `.env` (see `.env.example` for every option). The most useful:

| Variable | Default | Meaning |
|---|---|---|
| `LOCALMIND_DEFAULT_MODEL` | `qwen2.5-coder:7b` | Ollama model used for chat |
| `LOCALMIND_NUM_CTX` | `4096` | Context size; lower it (2048) if VRAM is tight |
| `LOCALMIND_KEEP_ALIVE` | `5m` | How long Ollama keeps the model loaded |
| `LOCALMIND_ORCHESTRATOR_LLM` | `1` | Let the local model classify unclear requests in Auto mode |
| `LOCALMIND_BLOCK_EXTERNAL` | `0` | `1` = refuse any non-local connection from the app |
| `LOCALMIND_WORKSPACE_DIRS` | `./workspace` | Folders the file tools may touch |

## Tests and checks

```powershell
.\.venv\Scripts\python.exe -m pytest        # backend tests (uses fake models; needs no GPU)
.\scripts\verify_offline.ps1                # offline configuration and source audit
.\scripts\run_evaluation.ps1                # real speed / accuracy / VRAM numbers on your PC
```

## Privacy and offline use

The backend listens on `127.0.0.1` only. Your chat history, documents, memories and reminders are stored in
`data\` on your computer. After setup and the model downloads, no internet is needed. LocalMind can verify its own
network behaviour, but it cannot prove that Ollama, your browser or Windows are silent. See
`docs/OFFLINE_VERIFICATION.md` for an independent check.

## Troubleshooting

| Problem | Fix |
|---|---|
| "running scripts is disabled" | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that window |
| Model missing / "model not found" | Set `LOCALMIND_DEFAULT_MODEL` in `.env` to a model shown by `ollama list`, restart the backend |
| Status says Ollama not running | Start Ollama (`ollama serve`) |
| Documents page disabled | Install the document packages (rerun setup, answer `y`) and run `download_embedding_model.ps1` |
| Voice page says model not found | Run `download_voice_models.ps1`, restart the backend |
| Microphone does nothing | Use `http://127.0.0.1:5173`, allow the mic in the address bar, check Windows microphone privacy settings |
| Slow replies or high VRAM | Use the 3B model, lower `LOCALMIND_NUM_CTX`, see `docs/HARDWARE_GUIDE.md` |
| `npm audit` warnings | These are development tools only; do not run `npm audit fix --force` |

## Documentation

| File | Contents |
|---|---|
| `docs/ARCHITECTURE.md` | Components, message flow, orchestrator, data model, security |
| `docs/HARDWARE_GUIDE.md` | Tuning for 16 GB RAM and a 6 GB GPU |
| `docs/OFFLINE_VERIFICATION.md` | What the offline claim covers and how to verify it |
| `docs/EVALUATION_REPORT.md` | What has been measured, and what still needs your PC |
| `docs/DEMO_WORKFLOW.md` | Step-by-step feature check |
| `docs/MODULE_NOTES.md` | Per-module details and API tables |
| `docs/PROGRESS.md` | Development log |

## Project layout

```
backend/    FastAPI app: api, core (chat, Ollama client), rag, memory, tools, voice, reminders, orchestrator, offline, eval
frontend/   React + Vite + TypeScript + Tailwind UI
scripts/    setup, run, model download and verification PowerShell scripts
docs/       documentation
data/ models/ logs/ workspace/    created at runtime, not committed
```

## Licences

Third-party packages keep their own licences. Note that PyMuPDF is AGPL and Piper is GPL; check they suit how
you plan to distribute the project. This project has no licence file yet; choose one before sharing it.

## Known limitations

- Answer quality, speed and VRAM use depend on your model and hardware and have not been benchmarked here;
  run `scripts\run_evaluation.ps1`.
- Reminder alerts work only while the app is open in a browser tab.
- A small 3B model can make mistakes with tools and documents; always check important answers.
