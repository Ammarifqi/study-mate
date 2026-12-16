# Study Mate
Your Personal Academic Companion

A static student productivity website built with HTML, CSS, and JavaScript. No npm, build step, backend, or Supabase account is required.

## Features
- Dashboard, study planner, notes, flashcards, and assignments
- Pomodoro focus timer, quiz, progress, and achievements
- English and Bahasa Melayu; light and dark themes
- Name-only local profile
- Study data saved in browser local storage
- Local study assistant

## Publish with GitHub Pages
The GitHub Actions workflow publishes the static files in `site/` when you push to `main`. You can also start it manually from **Actions → Deploy Study Mate → Run workflow**. It uploads the site directly; it does not install Node or run npm.

1. Push this repository to GitHub.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the deployment source.
3. Open the **Actions** tab and wait for **Deploy Study Mate** to finish.
4. Visit the Pages URL shown in the workflow deployment.

To preview locally, open `site/index.html` with a static server such as the VS Code Live Server extension. No npm commands are needed.

## Profile and data
The name is a profile label, not a password or secure login. Study data stays in that browser's local storage; it is not synced between devices. Anyone using the same browser profile can access it. Use **Export my data** in Settings to make a backup.

## Project structure
```text
study-mate/
├── .github/workflows/deploy.yml
├── docs/PRESENTATION_SCRIPT.md
├── site/
│   ├── index.html
│   └── src/
│       ├── main.js
│       └── style.css
├── .gitignore
└── README.md
```

## Presentation demo flow
1. Enter a name to open the workspace.
2. Show the dashboard and task overview.
3. Add a task and mark it complete.
4. Create a lecture note and flashcard.
5. Demonstrate the focus timer and quiz.
6. Ask the local study assistant a question.
7. Show progress and settings.
8. Explain that profile and study data are stored in browser local storage.

## Limitations
Data is local to one browser and can be lost if its storage is cleared. The name-only profile does not provide account security. The calendar presents tasks by due date rather than as a full interactive calendar, and quiz content is sample content.
