# Beyond the Classroom: AI Career Mentor (100% free setup)

Asks a student about their education, then uses the Google Gemini API (free tier) to build a
personal roadmap of skills and courses to learn outside academia, plus a follow-up mentor chat.

    Browser (public/index.html)  ->  Node/Express server (server.js)  ->  Gemini API

See **SETUP-CHECKLIST.md** for the step-by-step list with a tick box for every component.

## Quick start
    npm install
    cp .env.example .env        (Windows: copy .env.example .env)
    # open .env, paste your free key after GEMINI_API_KEY=
    npm start
Open http://localhost:3000  (and http://localhost:3000/api/health to check the key is loaded)

## One support chat for every kind of input
Students can send text, PDF/Word/text documents, photos or images, and voice messages (recorded in the
browser) in one message. Up to 4 items per message, 4 MB each. Files are read in memory and never saved.
The mentor answers using the student's profile and roadmap, in the language the student uses.

## Files
| File | Purpose |
|------|---------|
| server.js | Backend: builds prompts, calls Gemini, returns JSON. Holds the secret key. |
| public/index.html | Chat UI, roadmap, progress tracking (saved in browser localStorage). |
| package.json | Dependencies (express, @google/genai, dotenv, express-rate-limit). |
| .env.example | Template for your secret settings. |
| .gitignore | Keeps .env and node_modules out of GitHub. |

## Safety built in
- Key only on the server, never in the browser.
- Rate limit: 20 AI calls per IP per 15 min (edit in server.js). Free Gemini limits are small
  and change, so this also protects your daily quota.
- User input is trimmed and treated as data in the prompt.

## Limitations (mention in your report)
- Free-tier limits are low and change; check your live numbers in Google AI Studio.
- Course suggestions come from the model's knowledge and may be outdated.
- Free hosts may sleep when idle, so the first load can take about a minute.
- Progress is stored per browser, not per account.
