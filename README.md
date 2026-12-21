# 🎓 Custom AI Tutor — build a tutor for *any* subject

The learner **enters the details** — subject, who the learner is, their goal, topics, level, language, teaching style, and optionally their own notes — and the app turns the AI into a **specialist tutor for exactly that**. One-click presets cover the examples from the brief (Class 8 Maths, Spoken English, Financial Literacy, Excel, Python Basics, Digital Marketing, Interview Prep, Geography, Banking Exams, Corporate Training). 

> Each tutor stays focused on its one subject (not a general chatbot), and progress is tracked per subject.

## Features
| Requirement (from brief) | Where |
|---|---|
| Chat interface (title, chat window, text box, send, AI response) | `public/index.html`, `app.js` |
| ≥ 3 learning modes | **Learn · Practice · Quiz · Ask a doubt** |
| Personalization (name, level, topic, difficulty) | **Tutor builder form**: subject, learner, goal, topics (or * Suggest topics with AI*), level, language, style, pasted notes — all injected into the system prompt |
| Dynamic question generation (nothing stored manually) | `/api/questions`: the LLM writes **MCQ, numeric and short-answer** questions for any subject (validated server-side); `engine.js` generates algebra offline |
| Answer evaluation: correct/incorrect, explanation, hint, encouragement | `/api/evaluate` — MCQ & numeric graded by code; short answers marked by an AI examiner against a model answer; tutor-voice feedback; solution only from 2nd attempt |
| Strengths & weaknesses tracking | Sidebar "Strong areas / Needs practice" |
| End-of-session recommendation | "End session" → performance + recommended next lesson |
| Deployed online | see *Deploy* below |
| **Advanced extras** | Persistent progress (localStorage), accuracy chart, badges, daily streak, dark mode, mobile layout, hints-before-answers policy |

## Run it
```bash
cd "AI Tutor"
cp .env.example .env        # optional: add OPENAI_API_KEY for full AI
npm start                   # → http://localhost:3000
npm test                    # 25 tests
```

**Using it:** open the app → pick a preset *or* type your own subject/goal/topics → **Build my tutor**. Use **⚙️ Edit tutor** any time to change subject, topics, notes or style.
Requires Node 18+. **No npm install needed** (zero dependencies). On Windows PowerShell, use `Copy-Item .env.example .env` to create the optional environment file. To change the port, edit `PORT` in `.env` or set it in your shell before starting.

- **With an API key:** the LLM writes lessons, holds free conversation (doubt mode), generates fresh questions, and writes personalised feedback.
- **Without a key:** the **Class 8 Maths** preset still works fully offline (built-in lessons, generated questions, grading). Custom subjects need the key — the app tells the learner clearly instead of failing.

### Design decision: AI for teaching, code for grading wherever possible
LLM questions are **schema-validated** (MCQ must have 4 options and a valid letter; numeric answers must parse) and malformed ones are dropped. MCQ/numeric grading is deterministic; the LLM supplies the *voice* (feedback, hints, explanations) and marks open short answers.

## Architecture
```
Student → Web UI (public/) → Node server (server.js)
                               ├─ prompts.js   system prompt + task prompts
                               ├─ llm.js       OpenAI Chat Completions
                               └─ engine.js    question generator · answer checker · lessons (offline)
        ← lesson / question / feedback / summary
```

## Deploy (public URL)
It's a plain Node server, so any Node host works:
- **Render / Railway / Replit:** create a Web Service from this folder, start command `node server.js`, set env var `OPENAI_API_KEY` (optional).
- Replit: import the folder, press Run.


## Project structure
```text
AI Tutor/
├── server.js          HTTP server and API routes
├── engine.js          Offline algebra lessons, questions and grading
├── prompts.js         Tutor and task prompts
├── llm.js             OpenAI client
├── public/
│   ├── index.html     Web interface
│   ├── style.css      Responsive and dark-mode styling
│   ├── app.js         Learning modes and progress tracking
│   └── presets.js     Editable subject presets
├── test/
│   ├── api.test.js    API and custom-subject tests
│   └── engine.test.js Offline engine tests
├── docs/REPORT.md     Capstone project report
├── output/
│   ├── screenshots/   Screenshots of the interface
│   └── video/         Demo recording
├── .env.example       Environment configuration example
└── package.json       Project scripts and Node version
```

## Configuration

Copy `.env.example` to `.env` and edit the values as needed.

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | Empty | Enables AI-powered lessons, questions and chat |
| `OPENAI_MODEL` | `gpt-4o-mini` | Selects the OpenAI model |
| `PORT` | `3000` | Sets the local server port |

Keep your API key in the server environment or local `.env` file. The project’s `.gitignore` excludes `.env`.

## Learning workflow

1. Select a preset or enter your own subject and learning goal.
2. Choose topics, level, language and teaching style. Add notes if useful.
3. Select **Build my tutor** and choose a learning mode.
4. Review feedback during practice or quizzes.
5. Select **End session** to see the summary and recommended next topic.

Progress is stored in your browser’s localStorage. It stays on that browser and device.

## API overview

The server exposes these routes for the web interface.

| Route | Purpose |
|---|---|
| `GET /api/status` | Reports whether AI is configured |
| `POST /api/topics` | Suggests topics for a subject |
| `POST /api/lesson` | Returns a lesson |
| `POST /api/chat` | Handles doubt-mode conversation |
| `POST /api/questions` | Generates practice or quiz questions |
| `POST /api/evaluate` | Evaluates an answer |
| `POST /api/summary` | Returns a session summary and recommendation |

The Class 8 Maths preset provides an offline demonstration. Other subjects and free-form AI conversation require an API key.
