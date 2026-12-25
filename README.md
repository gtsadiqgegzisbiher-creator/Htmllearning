# HTML Learning Academy

A responsive, self-paced HTML course built with plain HTML, CSS and JavaScript. The curriculum takes learners from absolute beginner foundations to advanced, accessible and professional HTML practice.

## Learning path

The course contains **5 levels and 20 focused units**:

1. **Foundations** — how the web works, the HTML document, elements and attributes, text and headings.
2. **Page content** — links and URLs, images and alternative text, lists, and data tables.
3. **Real websites** — semantic page structure, forms, form controls and validation, audio/video and embedded content.
4. **Professional HTML** — metadata and resource links, accessibility, global attributes, native interactive elements and templates.
5. **Advanced practice** — validation and debugging, responsive images and performance, search-friendly structure and safer publishing, and a multi-page capstone project.

## How a unit works

Each unit is intentionally small and follows the same routine:

- Understand the concepts and why they matter.
- Study a worked HTML example.
- Read a step-by-step explanation of the example.
- Complete guided practice tasks.
- Try a challenge that applies the idea in a new situation.
- Pass a two-question knowledge check.

Units unlock in order. Earlier completed units remain available for review.

## Features

- 20 detailed, structured learning units across 5 levels
- Prerequisite-based progression from beginner to advanced
- Worked examples and explanations in every unit
- Guided practice checklists and independent challenges
- Two-question knowledge check with feedback per unit
- Saved progress, practice checklist and passed checks using browser localStorage
- Sandboxed live HTML playground
- HTML glossary and full curriculum roadmap
- Responsive mobile navigation
- No backend, account, API key, database or external runtime library required

## Run locally

Open `index.html` in a browser, or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to Vercel

Import this repository into Vercel. Select **Other** as the framework preset, leave the build command empty, and use `.` as the output directory. No environment variables are needed.

## Progress and privacy

Progress is saved in localStorage in the learner's current browser on the current device. It is not synchronized to another device and is not sent to a server. Clearing the browser's site data may remove saved progress.

## Project structure

- `index.html` — complete single-page learning application
- `README.md` — course and deployment instructions
- `vercel.json` — static deployment configuration
