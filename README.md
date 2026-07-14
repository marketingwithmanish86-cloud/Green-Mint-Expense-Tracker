# Tally — goal-first budgeting

A budgeting app with AI-powered goal advice, built with Next.js.

## What's in this project

- `app/page.js` — the app's entry point
- `components/TallyApp.jsx` — all the app logic (transactions, goals, dashboard)
- `app/api/advice/route.js` — a secure server-side route that calls the Claude API. Your API key never reaches the browser.
- Data is saved in the browser's local storage (per-device, no login needed for this version).

## How to get this live (no coding required)

### 1. Get an Anthropic API key
1. Go to https://console.anthropic.com and sign up (this is separate from your claude.ai chat login).
2. Add a small amount of credit (a few dollars covers plenty of testing).
3. Go to **API Keys** and create a new key. Copy it somewhere safe — you'll need it in step 4.

### 2. Put this project on GitHub
1. Create a free account at https://github.com if you don't have one.
2. Create a new empty repository (e.g. `tally-app`).
3. Upload this entire folder to that repository. The easiest way: on the repo page, click **Add file → Upload files**, then drag in all the files and folders from this project (keep the folder structure intact).

### 3. Deploy on Vercel
1. Create a free account at https://vercel.com — sign up with your GitHub account, it's the smoothest option.
2. Click **Add New → Project**, then select the `tally-app` repository you just created.
3. Vercel will auto-detect it as a Next.js project. Don't change any build settings.
4. Before clicking Deploy, open **Environment Variables** and add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: the key you copied in step 1
5. Click **Deploy**. In about a minute, Vercel gives you a live link like `tally-app.vercel.app` — that's your app.

### 4. Try it
Open the link, add a transaction and a goal, then click "Get advice" on the Dashboard. That request goes: your browser → your Vercel app's secure API route → Anthropic → back to you. Your API key stays safely on the server the whole time.

## Notes and honest limitations

- **Data is per-browser.** Since there's no login/database yet, your data won't follow you between devices, and clearing your browser data will clear the app's data too. Fine for testing; worth upgrading (e.g. adding Supabase) once you're ready for real users.
- **Anyone with the link can use it and rack up API costs on your key.** Fine while you're the only one testing it. Before sharing widely, consider adding a simple password gate or real user accounts.
- To update the app later, just push new commits to the GitHub repo — Vercel redeploys automatically.
