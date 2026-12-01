# Prompt Studio — Suno-inspired UX redesign

A responsive React + TypeScript implementation of the **full Suno UX redesign** across the Home, Prompt Guide, Song Details, Prompt Library, Create, and music Library screens. This is an **independent educational UX prototype**, not an official Suno app or integration.

## Screens and connected flows
- **Home (01):** simple composer, inspiration, direct Create
- **Prompt Guide (07, 08, 08B, 08C):** guide on/off, expanded searchable genre picker, custom fields for every category
- **Song Details (03, 04):** song metadata, lyrics, style, save-to-Prompt-Library confirmation
- **Prompt Library (05, 09):** searchable text-first prompts, editing, saving, reusing
- **Create (06):** prefilled style from Prompt Library, optional lyrics/instrumental, mock creations list
- **History (10):** version history and restore as a new version
- **Music Library:** separate song library, navigation to Song Details

## Features
- Optional Prompt Guide toggle, without losing the typed song idea
- Suggested multi-select chips for genre, tempo, mood, and instruments
- Searchable expanded option pickers and custom text inputs for every category
- Extra details for production, effects, and arrangement
- Prompt Inspiration cards
- Direct Create flow that carries prompt settings to the Create workspace (does **not** generate audio)
- Prompt Library with create, edit, search, delete, use prompt, and version history
- Restore any old version **as a new version**, preserving history
- Browser-local persistence using `localStorage`
- Responsive desktop and mobile layouts

## Run locally

Install [Node.js](https://nodejs.org/) version 20 or newer, then:

```bash
npm install
npm run dev
```

Open the local address printed by Vite (usually `http://localhost:5173`).

## Build

```bash
npm run build
npm run preview
```

## Publish to GitHub

Create a new empty GitHub repository, then from this folder:

```bash
git init
git add .
git commit -m "Build prompt studio UX prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your values.

## Deploy to GitHub Pages

1. Run `npm install` and `npm run build`.
2. In your GitHub repository, open **Settings → Pages**.
3. Select **GitHub Actions** as the deployment source.
4. Commit the included `.github/workflows/deploy.yml` workflow to `main`.
5. Wait for the **Deploy to GitHub Pages** workflow to finish.

Vite's `base: './'` supports repository subpaths on GitHub Pages.

## Limitations

This demo does not connect to Suno, generate songs, or play actual music. The bottom player is visual-only. The Create button produces a mock song entry, not audio. Some original Figma screens are represented as interactive states rather than separate routes. Version comparison is not implemented; history and restoration are supported. Prompt data is stored in each browser's local storage; it is not synchronized across devices or accounts. For real music generation, you would need an authorized service/API and a secure backend. Do not put secret API keys in frontend code.
