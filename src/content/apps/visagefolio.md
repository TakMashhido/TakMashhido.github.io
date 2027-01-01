---
title: VisageFolio
summary: A private photo organizer with face recognition. Teach it a face and it finds that person in every photo and video, sorts them into folders, searches your library in plain words and locks private photos in an encrypted vault, all offline on your own NVIDIA GPU.
seoDescription: VisageFolio, an offline AI photo organizer for Linux. Face recognition, sorting by person, plain-word search, duplicate finder and an encrypted vault on your own GPU.
url: https://github.com/TakMashhido/VisageFolio#install
kind: software
linkLabel: Install guide
os: Linux with an NVIDIA GPU (4 GB or more)
license: MIT
download: https://github.com/TakMashhido/VisageFolio/releases/latest
appCategory: MultimediaApplication
category: Side project
status: Live
date: 2026-12-29
tags: [Face recognition, Photo organizer, Semantic search, Encryption, Privacy, Offline-first]
stack: [Python, FastAPI, PyTorch, CUDA, React, TypeScript, Vite]
repo: https://github.com/TakMashhido/VisageFolio
art: shield
screenshot: /images/apps/visagefolio.webp
screenshotAlt: The People page of VisageFolio, with a card and a photo count for each person it has learned
featured: false
---

## What it does

VisageFolio finds the photos of one person in a library of thousands, the way a cloud gallery does, but on your own computer. No photo is uploaded, there is no account, and after setup it works without the internet.

- **Face recognition.** Finds a person in group shots, selfies, distant and low-quality photos, and in videos.
- **Sort by person.** Moves or copies someone's photos into a folder with their name, also by year or month, with a preview first and an undo afterwards.
- **Search in plain words.** Describe a photo in many languages, narrowed by person, place and date. Text in screenshots and documents is searchable too.
- **Ask about a photo.** A local vision model describes it, reads it or answers a question.
- **Tidy up.** Finds exact copies, lower-quality copies, look-alikes and blurry shots, and keeps the best version.
- **Encrypted vault.** A hidden, password-protected place for private photos, albums and people.

It also has an offline map of places, albums, self-filling collections and "On this day" memories.

## How to use it

1. Install it on Linux with Git and uv, then run `uv run visagefolio setup` once to download the models and `uv run visagefolio` to start it. It opens in your browser.
2. Add your photo folders in **Settings**. Your files stay where they are.
3. Under **People**, type a name, add ten or so varied photos of that person and click **Train**. Training takes seconds.
4. Click **Improve accuracy** and answer yes or no to the photos it is unsure about. It learns from your answers.
5. Open **Sort into folders**, check the preview and start. Every sort can be undone.

The [install guide](https://github.com/TakMashhido/VisageFolio#install) walks through each step with screenshots.

## How it works

Large face networks (SCRFD to find faces, AdaFace and LVFace to describe them) learned from millions of faces, and retraining them on a few dozen photos would make them worse. So VisageFolio trains a small network per person on top of them, on your GPU. It trains on harder versions of your photos and against about 9,000 photos of strangers, then measures its accuracy on photos it has not seen. On Labeled Faces in the Wild, with 3 photos given per person, it files 99.7% of the remaining photos correctly and wrongly files 1 in 59,440.

Search and collections use SigLIP 2, text reading uses PP-OCR, and questions go to a small Qwen model that is loaded only while it answers. The vault encrypts each file with AES-256-GCM under a random key, wrapped by your password and a recovery code with Argon2id.

The app listens on `127.0.0.1` only. The code is under the MIT license; the face models have their own terms, and the detector is for non-commercial research use.
