# AI Tutor — Custom Personalized Learning Assistant

AI Tutor is a personalized learning web application that adapts lessons, practice questions, quizzes, and feedback to a learner’s subject, goals, level, language, and preferred teaching style.

## Features

- **Tutor builder** — Customize the subject, topics, learning goal, level, language, teaching style, and notes. Choose from ready-made presets.
- **Learn** — Receive focused lessons tailored to the learner’s profile.
- **Practice** — Answer generated questions one at a time with hints and feedback.
- **Quiz** — Complete a scored set of questions.
- **Ask a Doubt** — Ask follow-up questions in a conversational mode.
- **Progress tracking** — Review topic accuracy, strengths, weaknesses, badges, and daily streaks.
- **Recommendations** — Get a suggested next topic based on performance.
- **Offline Maths** — Use the Class 8 Maths preset without an API key.
- **Responsive interface** — Switch between light and dark modes on desktop or mobile.

## Technology

| Component | Technology |
| --- | --- |
| Backend | Node.js 18+ with built-in HTTP server |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| AI | OpenAI Chat Completions API, configurable model |
| Storage | Browser localStorage |
| Testing | Node.js built-in test runner |

## Getting started

1. Clone the repository and open its directory.
2. Install Node.js 18 or later.
3. For AI-powered subjects, configure an OpenAI API key in the server environment according to the project’s configuration.
4. Start the app using the start command provided in the repository’s package.json.
5. Open the local address printed by the server in your browser.

The Class 8 Maths preset works offline without an API key. Other subjects require an API key.

## Testing

Run the automated tests with:

```bash
npm test
```

The project report describes tests for API routes, the question engine, and custom subjects using a stubbed AI response.

## How it works

The tutor uses the learner’s profile to assemble a focused prompt. The offline Maths engine generates questions and checks answers deterministically. AI responses are validated before questions are presented. Feedback and hints support repeated attempts, while topic accuracy informs the next-lesson recommendation.

Progress is stored locally in the browser.

## Future enhancements

- Voice input and output
- Teacher and parent dashboards
- Cloud accounts and cross-device progress sync
- Spaced-repetition revision schedules
- Textbook PDF uploads for syllabus-based tutoring

## Repository

GitHub repository link to be added.
