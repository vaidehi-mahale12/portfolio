# Vaidehi Mahale — Portfolio

Personal portfolio website with an interactive avatar that follows your cursor, and sections for projects, skills, journey, certificates, books, hobbies and more.

**Tech:** plain HTML, CSS and JavaScript — no build step. The avatar is made of real video frames (`atlas*.webp`, mapped in `frames.json`) played along a pose graph so the head and eyes turn smoothly toward the cursor.

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
(Opening `index.html` directly won't load the avatar, because browsers block `fetch()` from `file://`.)

## Deploy
Import this repository on [Vercel](https://vercel.com/new) — framework preset **Other**, no build command, output directory `.`.
