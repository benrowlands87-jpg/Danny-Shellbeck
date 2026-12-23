# Danny Shellbeck

A little life of his own — a browser-based garden character prototype.

## Current project direction

- Preserve the approved garden environment and Danny's approved character appearance.
- Keep Danny visible within the garden scene; do not replace him with a grey placeholder or allow him to wander off-screen.
- Keep separate sections for Memories, History, Thoughts and Needs.
- Each section should open its own history/list when selected, rather than introducing a separate memories screen.
- Track Danny's actions, thoughts, memories and changing needs over time.
- Let Danny gradually notice problems in his surroundings and develop useful building projects from his own needs.
- Keep the activity/history and thoughts distinct. The activity section records what he does; the thoughts section records what is on his mind.
- The current prototype simulates Danny locally in the browser. It is not yet connected to a live autonomous AI service.

## Current working source

The latest working source saved with the project is:

`danny_shellbeck_memories_history_thoughts_fixed.html`

It includes the separate Memories, History, Thoughts and Needs sections and the needs-history direction. Use this file as the current source when updating the deployed site.

## GitHub repository

Repository: https://github.com/benrowlands87-jpg/Danny-Shellbeck

The GitHub Pages site is expected at:

https://benrowlands87-jpg.github.io/Danny-Shellbeck/

## Updating from Windows

1. Download the latest HTML source from the ChatGPT project folder.
2. Open the repository on GitHub and select `index.html`.
3. Choose the pencil (Edit this file) only for small text changes. For the full HTML update, use **Add file → Upload files** or the file replacement workflow in GitHub's web interface.
4. Replace the existing deployed `index.html` with the latest source file, and name the uploaded file exactly `index.html`.
5. Enter a commit message such as `Update Danny prototype: memories, thoughts and needs history`.
6. Commit directly to `main`.
7. Open **Settings → Pages** and confirm **Deploy from a branch**, branch `main`, folder `/(root)`.
8. Wait for the Pages deployment to finish, then refresh the live site. If the browser shows an older copy, hard-refresh with Ctrl+F5.

## Important

Do not overwrite the approved garden or character design while updating the history panels. Test all four sections and confirm that their records display correctly after a page refresh. The prototype's locally stored records remain in the browser/device where they were created; publishing a new HTML file does not automatically transfer another device's local browser data.
