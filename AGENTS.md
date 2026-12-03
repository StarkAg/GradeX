# Working in this repo

## Always open a live progress page for long jobs

Whenever a job runs longer than about a minute or goes through many items
(backups, imports, migrations, uploads, deploys, long test runs), open a live
progress page for it. Always, without being asked, as the job starts.

- A small server on this computer only (127.0.0.1), opened in the browser pane.
  It is not hosted.
- One column per job, all running jobs on one page.
- A big count ("55 of 75") with a bar: blue while working, green when finished,
  red when stopped.
- One line saying what is happening now, or why it stopped.
- Every finished item in a list, newest on top. It refreshes itself every 2 seconds.
- Plain white page, black print, large type, no emojis.
- The count comes from the job's own log, never from a guess. Green means the job
  said it finished.
- Keep student details, passwords, tokens and keys off the page and out of its log.

A ready script: `scripts/live-progress.mjs` in StarkAg/shiv-hardware-erp, with
`docs/live-progress.md` there.
