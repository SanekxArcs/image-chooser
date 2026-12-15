# Image Chooser

> **Sort a photo folder at the speed of a swipe.**

Image Chooser is a local-first desktop app for quickly triaging photos and videos. Open a folder, decide what to keep, delete, revisit, or send to one of your own destination folders—then keep moving.

![Desktop](https://img.shields.io/badge/desktop-Electron-47848f?logo=electron&logoColor=white)
![React](https://img.shields.io/badge/UI-React-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/language-TypeScript-3178c6?logo=typescript&logoColor=white)
![Local first](https://img.shields.io/badge/privacy-local--first-10b981)
![License](https://img.shields.io/badge/license-MIT-blue)

![Image Chooser reviewing a photo, with the details panel and filmstrip](docs/screenshots/viewer-dark.png)

## Why Image Chooser?

Large media folders are painful to clean one file at a time. Image Chooser puts the next item front and centre so your only job is to make a quick decision.

- Preview images **and videos** in the desktop app.
- Sort with keyboard shortcuts, buttons, or drag gestures.
- Keep your files on your machine—there is no account, upload, or cloud service.
- Send media to **Keep**, **Later**, **Delete**, or custom shortcut folders.
- Undo the most recent decisions before they are applied.
- Resume an unfinished desktop session after reopening the app.
- Stay smooth on 24–45 MP camera files: photos are decoded off the main thread at screen resolution and prefetched ahead, so decisions animate instantly.
- Check focus with a true 100% zoom (`Enter` or double-click).
- Light, Dark, and true-black OLED themes, plus a layout that adapts from a phone-sized window to 21:9 and 32:9 ultrawide monitors.

## Screenshots

| Start screen | Light theme |
| --- | --- |
| ![Start screen with the Open folder button and keyboard hints](docs/screenshots/setup.png) | ![Reviewing a photo in the light theme](docs/screenshots/viewer-light.png) |

The photos in the screenshots are generated placeholder landscapes.

## What happens to my files?

Image Chooser organizes files by **moving** them; it does not edit image contents.

| Decision | Destination |
| --- | --- |
| Keep | `<selected folder>/_keep` |
| Later | `<selected folder>/_later` |
| Delete | `<selected folder>/_delete` |
| Custom shortcut | The destination folder assigned in Settings |

The **Delete** action is a staging area, not an immediate permanent deletion. In the desktop app, decisions are queued while you review, then applied when you finish, choose another folder, or close the app. Use the final **Permanently delete** button only after checking `_delete`.

Files are never overwritten: if the destination already has a file with the same name, the move is refused, the original stays where it is, and the app reports it. Moves between drives copy first and remove the original only after a complete copy.

> Before sorting irreplaceable files, make a backup.

## Quick start — desktop app (recommended)

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or later
- Windows for the packaged Windows build; macOS packaging is also configured

### Run in development

```bash
cd electrone
npm install
npm run dev
```

Choose a folder in the app and start sorting.

### Build the desktop app

```bash
cd electrone
npm install
npm run build
```

For a Windows installer, run:

```bash
npm run dist
```

For macOS, run `npm run dist:mac`. From the repository root, `npm run dist:win` does the same as `npm run dist` inside `electrone/`.

## Keyboard controls

| Key | Action |
| --- | --- |
| `←` | Move to Delete |
| `→` | Move to Keep |
| `↓` | Move to Later |
| `↑` | Undo last action |
| `Space` | Skip |
| `Enter` | Zoom to 100% (again or `Esc` to fit) |
| `Shift` | Toggle video sound |
| `Esc` | Choose another folder |
| `Ctrl+I` | Show or hide the details panel |
| `Ctrl+B` | Show or hide the filmstrip |
| `Ctrl+,` | Settings |
| Custom letter/number | Move to its configured shortcut folder |

You can also drag right to keep, left to delete, or down for later.

## Folder shortcuts and display settings

Open **Settings** (the gear in the title bar, or `Ctrl+,`) to assign a single letter or number to a destination folder. During review, press that key to queue the current item for that destination. Settings also controls the theme (System, Light, Dark, OLED), whether folder shortcuts appear in the bottom bar or the side panel, how folder names are shortened, and whether the app prefers the dedicated GPU on laptops with two (applies after restart).

## Browser version

The original browser-based version is retained in this repository. It is useful for a lightweight local workflow, but the Electron app is the actively featured version and adds video support, native folder selection, custom folders, settings, and session persistence.

Build and run the supported React browser interface on port 3456:

```bash
npm install
npm install --prefix client
npm run build
npm run start
```

Then open [http://localhost:3456](http://localhost:3456). On Windows, `launch.bat` starts the server and opens that page for you; `HOW_TO_RUN.txt` explains how to give it a desktop shortcut.

There is also a React/Vite client under `client/`. During development, the root command starts both the API on port 3456 and Vite on port 5173:

```bash
npm install --prefix client
npm run dev
```

Open the Vite address printed in the terminal (normally [http://localhost:5173](http://localhost:5173)). When no browser build exists, the Express server keeps the old static interface in `public/` as a fallback.

## Project layout

```text
electrone/       Electron desktop application
  src/main/      File operations, session persistence, and IPC handlers
  src/preload/   Narrow renderer-to-main bridge
  src/renderer/  React user interface
client/          Original browser React client
server.js        Original local Express server
public/          Original static browser interface
test/            Automated tests (Node test runner)
docs/            Screenshots used in this README
```

## Tests and CI

Automated tests use the built-in Node.js test runner and cover the local server and the desktop app's file operations:

```bash
npm install
npm test
```

`npm run typecheck` type-checks the Electron app and builds the browser client. GitHub Actions runs the tests, the type check, and an Electron build on Ubuntu and Windows for every push and pull request to `main`.

## Releasing

Download the latest Windows installer from [Releases](https://github.com/SanekxArcs/image-chooser/releases).

To publish a new version, bump `version` in `electrone/package.json`, commit, then push a matching tag:

```bash
git tag v2.1.0
git push origin v2.1.0
```

The Release workflow runs the tests, builds the installer on Windows, and creates a GitHub release with `ImageChooser-Setup-<version>-x64.exe` attached. It stops if the tag doesn't match the app version.

## Contributing

Contributions are welcome. For changes that touch file operations, please include manual checks for:

1. Empty folders, non-media files, and unreadable files.
2. Undo, restart/resume, and finishing a session.
3. Existing destination files with the same name.
4. Large folders and videos that remain open in the preview.
5. Windows and macOS packaging when the change affects Electron.

Before opening a pull request, make sure the tests and builds pass, the same checks CI runs:

```bash
npm test
npm run typecheck
npm run build --prefix electrone
```

## Roadmap

- An option to rename instead of skip when a destination already has a file with the same name.
- A review screen before queued moves are committed.
- More automated tests, especially for session recovery.
- Platform security hardening for the Electron window.
- Consolidate the two browser interfaces into one supported web client.

## License

[MIT](LICENSE)
