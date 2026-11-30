# Full free setup checklist (tick each box in order)

Total cost: 0. You only need a computer, internet and an email address.
Free-tier rules change, so if a screen looks different, follow the on-screen instructions.

## A. Accounts (all free)
- [ ] **Google account** (any Gmail). Needed for the free AI key.
- [ ] **GitHub account** at github.com (stores your code).
- [ ] **Render account** at render.com (free hosting). Sign up with GitHub. Railway or Vercel also work.

## B. Software on your computer
- [ ] **Node.js 18+** from nodejs.org (LTS). Check: open a terminal, run `node -v` and `npm -v`. Both must print a version.
- [ ] **VS Code** (or any editor) from code.visualstudio.com.
- [ ] **Git** from git-scm.com. Check: `git --version`.

## C. Get the free AI key
- [ ] Go to **aistudio.google.com**, sign in, click **Get API key**, create one, copy it.
- [ ] Look at the **rate limit** page in AI Studio and note your daily limit (free tiers are small).
- [ ] Copy the exact **Flash model name** shown in AI Studio (e.g. a name like gemini-...-flash).

## D. Project files
- [ ] Folder looks like this (index.html MUST be inside `public`):

      beyond-classroom/
        server.js
        package.json
        .env.example
        .gitignore
        README.md
        SETUP-CHECKLIST.md
        public/index.html

## E. Run it on your computer
- [ ] Open a terminal in the project folder.
- [ ] `npm install` (finishes without red errors).
- [ ] Copy `.env.example` to `.env`; paste your key after `GEMINI_API_KEY=`; set `GEMINI_MODEL=` to the model name from step C if the default fails.
- [ ] `npm start`. You should see "Running on http://localhost:3000".
- [ ] Open **http://localhost:3000/api/health**: expect `"keySet":true`. If false, your `.env` is wrong.
- [ ] Open **http://localhost:3000**, answer the 5 questions, and get a roadmap.
- [ ] Tick a course (progress bar moves) and ask the mentor one follow-up question.

## F. Fix common problems
| Problem | Fix |
|---|---|
| `keySet:false` | `.env` missing/misnamed or key not pasted; restart `npm start` |
| "model not found" in the terminal | Put a current model name from AI Studio in `GEMINI_MODEL` |
| 429 / "quota" error | You hit the free limit; wait and try later |
| Blank page | `index.html` is not inside the `public` folder |
| `npm` not recognized | Reinstall Node.js, then reopen the terminal |

## G. Put it online (free)
- [ ] Confirm `.gitignore` contains `.env`, then push the folder to a new **GitHub** repo (never upload `.env`).
- [ ] On **Render**: New > Web Service > pick your repo.
- [ ] Build command `npm install`, start command `npm start`, instance type **Free**.
- [ ] Add environment variables: `GEMINI_API_KEY` (your key) and `GEMINI_MODEL`.
- [ ] Deploy, then open `https://YOUR-APP.onrender.com/api/health` (expect `keySet:true`).
- [ ] Open the main link on your phone and test the full flow.
- [ ] Note: free servers sleep when idle; the first visit can be slow. Open it before a demo.

## H. Before you submit
- [ ] Share the live link and GitHub repo link.
- [ ] Test with 3 different profiles (e.g. arts, medicine, engineering) and save screenshots.
- [ ] Ask 5 to 10 students for feedback (usefulness 1 to 5).
- [ ] Write the report: problem, architecture (browser, server, AI), testing, limitations, future work.
- [ ] Disclose AI use as your institution requires.
