# Bhavya Bhardwaj – Voice-over portfolio

A static site (no build step). Files:

- `index.html` – the whole page (HTML, CSS and JS in one file)
- `assets/` – photo, English voice-over (MP3), CV

## Deploy: GitHub → Vercel

1. Create a new empty repo on GitHub (e.g. `portfolio`).
2. In this folder run:
   ```
   git init
   git add .
   git commit -m "Voice-over portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio.git
   git push -u origin main
   ```
3. Go to vercel.com → **Add New… → Project** → import the repo.
4. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.

Every `git push` after that redeploys automatically.

## Editing

- Text: edit `index.html` (sections are in the order a client asked for: summary, experience, projects, awards, location).
- Hindi sample: the SoundCloud embed in the summary section (track id `2133169554`).
- English sample: replace `assets/english-sample.mp3`. The waveform shape is stored in the `peaks` array in the script at the bottom of `index.html`, so regenerate it if you swap the audio.
- PDF version: open the site in Chrome, press Ctrl/Cmd + P, choose "Save as PDF". A print layout is built in.
