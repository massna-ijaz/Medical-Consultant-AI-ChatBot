# E-Clinix: AI Medical Chatbot Demo

E-Clinix is a demo of an AI medical chatbot, built with FastAPI, Supabase and a language model on Cerebras. It answers general health questions, switches to a stricter mode for urgent symptoms and makes a sample appointment slip as a PDF. It is a student project and not a real clinic.

**Live demo:** https://medical-consultant-ai-chat-bot.vercel.app

![E-Clinix, AI medical chatbot demo. Not a real clinic. In an emergency, call 1122.](og.png)

## Medical disclaimer

E-Clinix gives general health information only. It cannot diagnose or treat you, and it cannot send an ambulance or a doctor. In an emergency in Pakistan call 1122, and elsewhere call your local emergency number.

## Features

- Sign-in with email and password or with Google, through Supabase Auth
- Chat history saved for each user in Supabase
- Precise mode with temperature 0.1 when a message has words such as chest pain, bleeding or dosage
- Temperature slider from 0.1 to 1.0 for general wellness questions
- Answers that appear as the model writes them
- Sample booking that checks the phone number, age, doctor and time slot, then makes a PDF slip
- Emergency card with a call button for 1122
- Input checks against prompt injection, described in the [security report](security_report.md)
- Light and dark themes

The four doctors, their hours and their fees are sample data in the code.

## How it works

```mermaid
graph TD
    User([Site visitor]) -->|Sign in| Auth[Supabase Auth]
    Auth -->|Session| UI[Index.html chat page]
    UI -->|Message and history| API[FastAPI /api/chat]
    API --> Check{Urgent words?}
    Check -->|Yes| Precise[Temperature 0.1]
    Check -->|No| Normal[Slider temperature, up to 1.0]
    Precise --> Model[Cerebras API]
    Normal --> Model
    Model -->|Streamed reply| UI
```

## Tech stack

- Backend: Python, FastAPI, Pydantic, ReportLab
- Frontend: HTML, JavaScript, Tailwind CSS
- Sign-in and chat history: Supabase
- Language model: Cerebras API
- Hosting: Vercel

## Run locally

You need Python 3.10 or newer, a Supabase project and a [Cerebras](https://cloud.cerebras.ai/) API key.

```bash
git clone https://github.com/massna-ijaz/Medical-Consultant-AI-ChatBot.git
cd Medical-Consultant-AI-ChatBot
python -m venv .venv
.venv\Scripts\activate       # Windows
source .venv/bin/activate    # macOS or Linux
pip install -r requirements.txt
```

Create `.env` in the project folder:

```
CEREBRAS_API_KEY=your_cerebras_key
CEREBRAS_MODEL=gpt-oss-120b
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
```

Set `CEREBRAS_MODEL`, because Cerebras retired the default in the code, `llama3.1-8b`, in May 2026.

In Supabase, create the tables `Chat Sessions` and `Messages`. For Google sign-in, turn on the Google provider and add `http://127.0.0.1:8000/login` to the redirect URLs. Then start the server:

```bash
python -m uvicorn main:app --reload --port 8000
```

Open http://127.0.0.1:8000. On Windows, `run_server.bat` does the same with a double-click.

## Files

| File | What is in it |
|---|---|
| `main.py` | FastAPI routes, chat logic, booking flow and PDF slip |
| `schemas.py` | Limits on message length, roles and history |
| `Login.html` | Sign-in page |
| `Index.html` | Chat page |
| `security_report.md` | Prompt injection tests and defences |

## FAQ

### Is E-Clinix a real clinic?

No. It is a student project. A booking makes a PDF slip and does not reserve anything with a doctor.

### Can it diagnose my symptoms?

No. It gives general information, so see a doctor about your own symptoms, tests or medicines.

### Does the emergency form call an ambulance?

No. It can only post a message to a Telegram chat that the developer sets up. Call 1122 yourself.

### Is my chat private?

Chats are saved in the project's Supabase database and sent to the Cerebras API for an answer. Don't type real medical records or personal details into the demo.

### How does it handle prompt injection?

Pydantic limits each message to 4,000 characters and allows only user and bot roles. The server removes fake system tags, blocks known jailbreak phrases and marks user text as untrusted for the model.

## Author

[Massna Ijaz](https://github.com/massna-ijaz), Machine Learning Engineer and Computer Vision Researcher. Portfolio: [massna-ijaz-portfolio.vercel.app](https://massna-ijaz-portfolio.vercel.app)
