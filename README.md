# Study Mate
Your Personal Academic Companion

A responsive student productivity and learning web app built with HTML, CSS, JavaScript, Vite and Supabase.

## Included modules
- Dashboard and academic overview
- Study planner and task tracking
- Lectures and notes
- Flashcards with flip interaction
- Assignments and due dates
- Pomodoro focus timer
- Quiz and practice
- AI study assistant interface
- Progress dashboard
- Achievements
- English / Bahasa Melayu
- Light / dark theme
- Supabase email authentication and user-scoped database
- Local demo mode when Supabase credentials are not configured

## Requirements
- Windows 10/11, macOS or Linux
- Node.js LTS (includes npm)
- A code editor
- Supabase account for cloud authentication and database

## 1. Run locally
Open the project folder in your editor. In the terminal:

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite, usually http://localhost:5173.

Without Supabase credentials, the app opens in local demo mode. Demo data is stored in the browser's localStorage.

## 2. Connect Supabase
1. Create a project at https://supabase.com.
2. In Project Settings > API, copy the Project URL and publishable key (or legacy anon key).
3. Copy `.env.example` to `.env.local`.
4. Put your values in `.env.local`:

```env
VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_OR_ANON_KEY
```

5. Open Supabase Dashboard > SQL Editor.
6. Paste and run `supabase/schema.sql`.
7. Restart Vite (`Ctrl+C`, then `npm run dev`).

The app uses Supabase Auth email/password. For a classroom demo, configure email confirmation in Supabase Auth settings according to your needs. You can create a test account using the sign-in form; if sign-in fails because the account does not exist, the app attempts sign-up.

### Security
- Use only the Supabase publishable/anon key in the browser.
- Never put the `service_role` key or any secret key in `.env.local` or frontend JavaScript.
- The SQL enables Row Level Security (RLS), and policies restrict each user's rows to their own `auth.uid()`.

## 3. Enable the AI assistant
The assistant has a local educational fallback. To enable a real AI response:
1. Install and log in to the Supabase CLI.
2. Set the provider key as a server-side secret:
   `supabase secrets set OPENAI_API_KEY=your_key`
3. Deploy the function:
   `supabase functions deploy study-assistant`
4. Ensure your Supabase project allows function invocation for authenticated users.
5. Restart the app and test the AI Assistant page.

Do not put the AI provider key in Vite variables. `VITE_` variables are exposed to the browser.

## 4. Build for production
```powershell
npm run build
npm run preview
```
The production site is generated in `dist/`.

## Project structure
```text
study-mate/
├── index.html
├── package.json
├── .env.example
├── README.md
├── src/
│   ├── main.js
│   ├── style.css
│   └── supabase.js
└── supabase/
    ├── schema.sql
    └── functions/
        └── study-assistant/
            └── index.ts
```

## Presentation demo flow
1. Sign in / open demo workspace.
2. Show dashboard and task overview.
3. Add a task and mark it complete.
4. Create a lecture note.
5. Create and flip a flashcard.
6. Run the focus timer.
7. Answer a quiz question.
8. Ask the study assistant a question.
9. Show progress, achievements, and settings.
10. Explain Supabase Auth, database storage, and Row Level Security.

## Current scope and limitations
This is a semester-project starter implementation. The core browser interactions and local demo persistence are included. Cloud persistence sync is implemented for the `study_items` table. For a production deployment, improve conflict handling and use upsert-based per-item synchronization, add email verification and password reset flows, and test policies with separate user accounts. The calendar currently presents tasks by due date rather than a full drag-and-drop calendar. Quiz content is sample content for demonstration.
