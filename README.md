# DSA Platform

A full-stack Data Structures and Algorithms practice platform built to help developers solve curated coding problems, run code against test cases in real time, and track their interview prep progress without clutter.

Built solo by Punam Behera.

## Live links
- **App:** https://vercel.app
- **Backend API:** https://your-backend-url.onrender.com

*Note: the backend is hosted on Render's free tier, so the very first request after a period of inactivity can take 30–60 seconds to wake up. Everything after that is fast.*

## Demo accounts

| Role | Email | Password |
| :--- | :--- | :--- |
| User | demo.user@dsaplatform.demo | password123 |


## What it does
Users can browse a structured list of DSA problems filtered by topic (Arrays, Strings, Trees, Graphs, Dynamic Programming) and difficulty. Opening a problem loads a split-screen workspace with the problem statement, examples, and an interactive code editor.

When you hit **Run** or **Submit**, the frontend sends your code to the backend, executes it against hidden test cases, and returns detailed feedback — showing which test cases passed, which failed, and any runtime or syntax errors. Every accepted submission updates your solved count, streak, and submission history automatically.

## Tech stack
- **Frontend:** React, Tailwind CSS, [Monaco Editor / CodeMirror], deployed on Vercel
- **Backend:** Node.js, Express, MongoDB with Mongoose, deployed on Render
- **Code Execution / AI:** [e.g., Judge0 API / Piston API / Gemini API for hints]
- **Auth:** JWT-based authentication with protected user routes

## How code execution and submission actually work
This was the core piece to get right, so it's worth explaining.

When a user clicks **Submit**, the frontend doesn't run untrusted code in the browser. Instead, it sends the user's code, chosen language, and `problemId` to the Express backend. 

The server fetches the hidden test cases for that problem from MongoDB, bundles them with the user's solution, and [sends them to the Judge0 execution sandbox / runs them against expected outputs]. Once the result comes back, the server verifies every test case output:
- If all test cases pass, it records an `Accepted` submission in MongoDB and adds the `problemId` to the user's solved list (using `$addToSet` so solving the same problem twice doesn't inflate the solved count).
- If any test case fails, it stops and returns the exact input, expected output, and actual output so the user can debug without guessing.

## Running it locally

### Backend
```bash
cd backend
npm install
# add a .env file with MONGO_URI, JWT_SECRET, PORT, and any API keys
npm start
```

### Frontend
```bash
cd frontend
npm install
# add a .env file with VITE_API_URL pointing at your backend (e.g. http://localhost:5000)
npm run dev
```

## Known limitations
- **Cold starts on free hosting:** Because Render spins down free instances after 15 minutes of inactivity, the first code run or login after a break takes ~45 seconds before the server responds.
- **Language support:** Currently supports [JavaScript / Python / C++ / Java] — adding multi-language boilerplate templates is next on the list.
- **No live contests yet:** Problems are self-paced; timed mock contests and leaderboards are planned for a future update.

## Why I built this
Most coding platforms feel overwhelming when you're trying to stay consistent with daily DSA practice, and building one from scratch was the best way to understand what happens behind the scenes when you hit "Submit" — from structuring problem schemas and test cases in MongoDB to handling user authentication and code evaluation cleanly.
