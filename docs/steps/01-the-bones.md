# Brief 01: The bones

WHO DOES THIS HELP? A visitor who has ten seconds: they get the idea in one line and a pledge they could say yes to. And Clive, who wanted to show how quickly a real page can go up.

Written: 2026-12-07, about 01:15. Built the same hour.

## What Clive asked
"can we get the bones of a site up to show how quick it can be", with what the page is for, in full in `DECISIONS.md` and `docs/PLAN.md`, section 1.

## What is built
- `public/index.html` and `public/style.css`: the page of `docs/PLAN.md`, section 2.
- `public/.htaccess`: one line, so the server opens `index.html` first.
- `.github/workflows/publish.yml`: on every save to `main`, the quick round, then the upload of `public/`, then a read of the live site that never fails the run.
- `.github/scripts/ftp-seed-state.sh`: a copy from Qrious Coding, for a first upload into an empty folder.
- `tools/check.sh`: the quick round.
- The rules, the status, the decisions, the ideas, the plan, this brief and the first diary entry.

## What is not built, and why
Signing. It needs somewhere to keep a list and something to send an email, and four answers from Clive first (`docs/PLAN.md`, section 3). The page says signing is not open, and has no form and no count.

## What was looked at
The page at 390 by 664 and 1280 by 800, top to bottom, before the first save. Nothing wider than the screen. The quick round passed.

## Watch for
- THE NAME IS NEW. It can take a few hours before codingforhumanity.com opens everywhere, and longer for its padlock.
- THE FOLDER. If the host's own holding page shows after the upload, the `FTP_FOLDER` entry points to the wrong place.
- A RED CROSS IS NOT PROOF, and nor is a green tick. Open the address and look.
