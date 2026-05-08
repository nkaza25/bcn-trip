# For Maya — May 9–16

A private, photo-puzzle itinerary site. Each of the eight days is locked behind a small set of multiple-choice questions tied to photos from our memories. Answer all of them, see a sweet note, then unlock the day's plan.

## What's in here

```
.
├── index.html        ← the entire site, single file
├── images/           ← drop the photos here (see images/README.md)
└── README.md
```

## Deploy to GitHub Pages

1. Create a new public repo on GitHub (e.g. `for-maya`).
2. Copy these files into it.
3. Drop the photos into `images/` with the exact filenames listed in `images/README.md`.
4. Commit and push:
   ```bash
   git init
   git add .
   git commit -m "for maya"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```
5. In the repo, go to **Settings → Pages**. Set source to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
6. Wait ~1 minute. Site is live at `https://<your-username>.github.io/<repo>/`.
7. Send Maya the link.

## Editing questions, answers, notes

All content lives in the `CONFIG` object inside the `<script>` block of `index.html`. Search for the `✦ CUSTOMIZE EVERYTHING IN THIS BLOCK ✦` banner. You can edit:

- `date`, `lockedTitle`
- each question's `prompt`, `options`, `answer`, `hint`, and `image`
- `sweetNote` (an array of lines shown after all questions are answered)
- `reveal.title`, `reveal.body`, `reveal.note`

Text answers are case-insensitive and accept arrays for variants, e.g. `answer: ["la concha", "concha"]`.

## Reset

Maya's progress is saved in her browser (`localStorage`). If you want to reset it during testing, click the small "Reset" link in the footer.
