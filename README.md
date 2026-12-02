# Backseat

Backseat: I paint in oil to full albums and track every session to find out what the music does to my hand. Devine passion project, 2026.

This repo holds the development diary (built with [Astro](https://astro.build)), published at https://janrymarski.github.io/Backseat/

## Writing a diary post

```sh
npm install
npm run new -- "Day 2: Audio analysis research"   # creates a post from the template
npm run dev                                        # preview at http://localhost:4321/Backseat/
```

Posts live in `src/content/posts/`. The research question page is `src/pages/research.astro`.
Pushing to `main` rebuilds and deploys the site through GitHub Actions.

## Lab: painting analysis demo

`public/lab/painting-analysis/index.html` is a standalone OpenCV.js demo, live at https://janrymarski.github.io/Backseat/lab/painting-analysis/ once merged. Drop in a photo of a painting or a palette and it shows the dominant colours (k-means in Lab), lightness, contrast, warmth, saturation, edge density, stroke energy and dominant stroke direction (structure tensor), plus the same numbers as JSON for TouchDesigner. Everything runs in the browser.

## Style

Light monospace look: Fragment Mono, pill links, thin rules, no images.
