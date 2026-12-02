# booknook

A cozy desktop app for logging books you've read, built with electron.

## Preview
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/480e7846-5a32-4e73-aecb-9bb00a8570d5" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/97d0db5d-5e6a-4d54-af02-63a8ffbbac6c" width="100%" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/d674b2fe-fb4f-4fb9-88b6-c5ba774adb09" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/fb07d0b3-c681-4fbf-8fc4-cca4bbc14281" width="100%" /></td>
  </tr>
</table>

## How to run it
Runs on Node.js 22 LTS or newer (https://nodejs.org).
```
npm install
npm start
```

## Build installers
    npm run dist:linux   # AppImage + .deb - run on Linux

Results land in `dist/`.

## Your data
Stored in a SQLite file `booknook.db`:
- Windows: `%APPDATA%\booknook\booknook.db`
- Linux:   `~/.config/booknook/booknook.db`
- MacOS:   `~/Library/Application Support/booknook/booknook.db`

## Layout
    main.js        window, database, file dialogs (main process)
    preload.js     tiny safe bridge to the UI
    db.js          SQLite + CSV import/export + validation
    renderer/      index.html, styles.css, app.js (UI), stats.js (facts), glyphs.js (icons)

Shortcuts: Ctrl+N add a book, Delete removes the selected book in the library.
