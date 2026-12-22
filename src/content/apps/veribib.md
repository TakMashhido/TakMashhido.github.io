---
title: VeriBib
summary: A free citation checker that catches fake and AI-hallucinated references. Paste a bibliography and every entry is checked against Crossref, OpenAlex, DataCite, arXiv, PubMed, Google Books and live web pages.
seoDescription: VeriBib, a free citation checker that finds fake and AI-hallucinated references by verifying each one against Crossref, OpenAlex, DataCite, arXiv and PubMed.
url: https://koustavmondal.com/VeriBib/
kind: web
license: MIT
category: Side project
status: Live
date: 2026-11-15
tags: [Citation checker, Reference verification, AI hallucination, BibTeX, DOI]
stack: [JavaScript, Node.js, Crossref, OpenAlex, arXiv API]
repo: https://github.com/TakMashhido/VeriBib
art: paper
screenshot: /images/apps/veribib.webp
screenshotAlt: The VeriBib home page, with three example references marked verified, needs review and not found
featured: true
---

## What it does

VeriBib checks a reference list against the scholarly registries and tells you which entries are real. Language models often invent citations that look right, and VeriBib is built to catch them:

- **Fabricated DOIs.** Identifiers that no DOI agency has registered.
- **Borrowed identifiers.** A real DOI or arXiv ID attached to the wrong paper.
- **Misattribution.** A real title credited to different authors or the wrong year.
- **Dead or mismatched links.** Blog posts, documentation and other web citations that no longer say what they are cited for.

Every verdict shows its evidence: the title, author, year and identifier checks behind it. Verified entries can be copied or exported as **APA, IEEE, MLA or BibTeX**.

## How to use it

1. Paste your bibliography. APA, MLA, Chicago, Harvard, IEEE, Vancouver, BibTeX and RIS all work, as do bare DOIs, arXiv IDs, PMIDs, ISBNs and URLs, even mixed in one list.
2. Press **Verify references**. Each reference is marked *verified*, *needs review* or *not found*, with a confidence score.
3. Open an entry to see why, then copy the corrected citation in the style you need.

It is free, needs no sign-up, and runs in your browser.

## How it works

VeriBib splits the list into references, extracts the fields of each one, and searches the registries for a matching record. It then scores how well the title, authors, year and identifiers agree with that record. The same engine also runs as a small Node.js server with a JSON API, which can inspect cited web pages as well as ping them. The source and the setup guide are on GitHub.
