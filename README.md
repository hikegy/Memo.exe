# Memo.exe — hikegy

**Your thoughts. Locally stored. Under control.**

Memo.exe — a standalone, browser-based application for notes, ideas, and quick jottings.

## Features
- Create and edit notes with auto-save.
- Data stored in the browser’s IndexedDB.
- Markdown-style formatting and preview.
- Tags, search, and sorting.
- Pinned notes and favorites.
- Archive and deletion.
- Export and import of JSON backups.
- Dark and light themes.
- Responsive interface.
- Keyboard shortcuts: `N` for a new note, `Ctrl/Cmd + K` for search, `Ctrl/Cmd + S` to save.

## Getting Started
Open `index.html` in a modern web browser. For the most reliable experience, you can run a local static server:

```bash
python -m http.server 8000
```

Then, navigate to `http://localhost:8000`.

The application requires no backend, user account, build process, or dependency installation. Google Fonts are used solely for styling; your notes are never sent over the network.

## Important Note on Storage
Notes are stored in the IndexedDB of your specific browser profile. They persist after closing the tab or restarting the browser, but they are not synchronized across devices. Clearing site/profile data or deleting your browser profile may result in the loss of your notes. Please export a JSON backup regularly via the "Settings & Data" section.

## Security
Your data remains within your browser and is never transmitted to a server by the application. Note that this is not encrypted storage: others with access to the same browser profile could potentially view your notes.

## Structure
- `index.html` — the application interface. - `styles.css` — styling and responsiveness.
- `app.js` — logic and IndexedDB.
- `assets/favicon.svg` — icon.

## Version
1.0.0
