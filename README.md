# Practice Questions

Minimal lecture-organized question bank, currently serving **Neuro Exam 1**. One exam is shown at a time.

## Question source

Questions live in the [Practice Questions — Master Bank](https://docs.google.com/spreadsheets/d/1gi5dqdqHy3FZTa2bzkwtidwMKRa4peSQHvjw9KU2tBk/edit) Google Sheet, one tab per exam (`Neuro Exam 1 Questions`). The Sheet is published with **File → Share → Publish to web → Entire document**, and `DEFAULT_CSV_URL` in `index.html` points at the current tab's published CSV.

GitHub Pages deploys from **main**, root folder.

## Updating questions

Append rows to the current exam's tab. The site loads the published CSV on open or refresh; Google can take a few minutes to update it.

Columns: `id, lecture, category, source, question, A, B, C, D, E, correct, explanation, status, version, updated_at, type, answer, section, reference, faculty_key_note, source_page, F, G, H, question_image_url`.

- `id` is permanent: progress is keyed by it. Never change or reuse one.
- `type=mcq` with two to eight choices; `correct` is the letter of the answer. Only multiple-choice questions are shown.
- `status=inactive` hides a question.
- `question_image_url` may name an image in this repository: `assets/questions/<name>.png` (lowercase letters, digits and hyphens; also jpg or webp).
- The `Lectures` tab is the human-readable catalog. `LECTURE_ORDER` in `index.html` sets the order and numbering; append each new lecture's exact name.

## Switching to a new exam

Add a tab with the same header, then in `index.html` update the titles, the "coming soon" and "no questions yet" messages, `DEFAULT_CSV_URL`, `LECTURE_ORDER`, `LECTURE_SPAN` and the `neuro-exam1-csv-url` key. Leave `STORE`, `PREF` and `firebase-config.js` alone: they hold saved progress and logins.

## Progress and privacy

Progress is saved in browser localStorage, by question ID. Different browsers and devices do not automatically sync. Export a JSON backup before clearing browser data or changing devices. First-attempt accuracy is preserved through retries.

The repository and published Sheet content are public. If the Google Sheet cannot load, the site displays a connection error rather than substitute test questions.

## Student login (Firebase) — one-time setup

This version supports **Sign in with Google** and **email/password**, with private cloud-saved question progress. It remains in guest mode until Firebase Authentication and Firestore have been configured and enabled for the project.

1. Go to https://console.firebase.google.com and create a **Firebase project** (Spark/free plan is fine for a small classroom study app).
2. In **Project settings → Your apps**, register a **Web app**. Copy the `firebaseConfig` values (`apiKey`, `authDomain`, `projectId`, `appId`). These are public web configuration identifiers, **not** service-account secrets.
3. In **Build → Authentication → Sign-in method**, enable **Google** and **Email/Password**.
4. In **Authentication → Settings → Authorized domains**, add `b0og.github.io` (domain only, no `https://` or repository path). Modern Firebase projects may not automatically authorize GitHub Pages.
5. In **Build → Firestore Database**, create a **Standard** database in **Native mode**. In the **Rules** tab, replace the defaults with the contents of the repository's [firestore.rules](./firestore.rules) file, then **Publish**. Do **not** leave permissive test-mode rules live.
6. The Firebase **public web app configuration** is already saved in `firebase-config.js`. After enabling authentication, publishing Firestore rules, and deploying GitHub Pages, students can sign in.

**How saving works:** Each user gets separate cloud documents under `users/{uid}/progress/{questionId}`, with first-attempt history and bookmarks. The site retains the existing browser-local guest progress. The first time a user signs in from a browser containing guest answers, it offers to import *unmatched* guest records into their account; it does not silently mix students' answers. Import/export JSON remains available. Sign out returns to the current browser's guest records.

**Important:** Logging in protects **individual progress**, not the question bank. Questions remain public in the published Google Sheet. The GitHub Pages frontend is still publicly viewable. Firebase must be configured and the Firestore rules published before cloud sync is operational.
