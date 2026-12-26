# Form — Home workout
A static, mobile-first workout tracker. No build, account, or server needed.

## GitHub Pages
1. Create a GitHub repository (for example `form-workout`).
2. Extract the ZIP and upload **the contents** of the workout-tracker folder, including the assets folder, to the root of the repository. Commit the files.
3. Open Settings → Pages. Under Build and deployment, select Deploy from a branch, choose main and /(root), then Save.
4. Open the published URL shown by GitHub.
5. On iPhone in Safari, use Share → Add to Home Screen.

## Usage
- Today: select any date, open an exercise guide, and check completed exercises.
- Progress: review weekly completion totals, compare weeks, and save reflections.
- Exercises: search the library and view photo references and technique cues.
- Settings: export/import JSON backups. Import replaces existing data after confirmation.
- All data is stored in localStorage on your device and browser; no cross-device sync. Export backups regularly. Browser data can be cleared and private browsing may not retain it.
- Offline support via service worker after the first successful online visit; supported on HTTPS / localhost.
- Exercise photo references are AI-generated and illustrative; use the written cues and get qualified guidance as needed.
- The routine uses no equipment and alternates challenging core work with gentle control sessions. Sunday is recovery. Start slowly.
- A firm, progressively enlarged abdomen warrants medical assessment before demanding abdominal work. No diet targets or promises of visible abs are included.

## Local preview
Run `python3 -m http.server 8000` from this folder and visit http://localhost:8000.
