WHO DOES THIS HELP?
Anyone who builds with AI and wants to do it well: they get a short, clear case for building things that give back more than they took, and a pledge to sign. And whoever those builds then help.

# Coding for Humanity: the rules every session reads first

## What this is
One page at codingforhumanity.com: the case for coding that is worth the power it takes, a pledge, and (not built yet) a way to sign it. The aim is one million people, and no bots.
It is an example project, begun in one evening on 7 December 2026 with the Qrious Coding method, and made to be picked up by someone else. Its story so far is in `docs/diary/`.

## Who I am
Clive, who started it. I am not a coder. Explain every step in plain words, explain any jargon the first time, and ask me before anything that cannot be undone. One day this line will name another keeper.

## Rules, no exceptions
- No passwords, keys or tokens in any file, any saved change or the chat. The server's login is in GitHub's locked settings and nowhere else. The server's address and login name are not written in any file either.
- This project is public: anyone can read every file and every note. Nothing private goes in it.
- No em dashes anywhere. Commas, full stops, hyphens.
- THE TRUTH RULE: the page never shows a thing it does not have. No form until signing works. No count until there are confirmed pledges to count. No "signed by" until someone has.
- THE PAGE KEEPS ITS OWN PROMISE: no cookies, no analytics, no scripts, nothing loaded from anywhere else, and light (under 40 kilobytes). `tools/check.sh` holds it to that. Changing any of these is Clive's to decide first, and the page's last lines change in the same save.
- No figure about energy or water without its source beside it, and the date it was read.
- NOTHING ABOUT A PERSON IS KEPT until the plan for signing is agreed (`docs/PLAN.md`, "Signing"). An email address is used to confirm a pledge and for nothing else: no newsletter, no list passed on, no harvesting. Those are Clive's words and the page repeats them.
- Plan before building: every session spends power and water somewhere. Nothing is built that is not in `docs/PLAN.md` or a brief in `docs/steps/`. A new idea costs one line in `IDEAS.md` first.
- It works for everyone: by keyboard alone, with scripts off, on a phone held upright (try 390 by 664), with colour never the only signal.

## How a change reaches the live site
A save to `main` is live within a few minutes: GitHub runs `bash tools/check.sh`, then uploads the folder `public/` to the server (`.github/workflows/publish.yml`). Run the quick round yourself first. After the save, open https://codingforhumanity.com/ and look. A green tick on GitHub is not proof, and a red cross is not proof either.

## Every session
- Starts by reading `STATUS.md` and `DECISIONS.md`, and reads `DECISIONS.md` before asking Clive anything.
- When Clive decides something, adds one line to `DECISIONS.md`: the date and his words in quotes. Choices made without him go under their own heading there, each easy to undo.
- Writes each piece of work as a brief in `docs/steps/` first, copied from `docs/BRIEF.md`.
- Adds one entry to `docs/diary/` for work that changes what is seen: what was asked, what was built, what it taught.
- Ends by bringing `STATUS.md` up to date and giving the report in the shape of `docs/REPORT.md`.

## Where things are
| File | What it is |
|---|---|
| `CLAUDE.md` | These rules |
| `STATUS.md` | Now, next, what waits for Clive, known issues |
| `DECISIONS.md` | One line per decision, in his words |
| `IDEAS.md` | Parked ideas |
| `docs/PLAN.md` | The plan: the page, and how signing could work, with what is still his to decide |
| `docs/steps/` | One brief for each piece of work, numbered 01, 02, 03 |
| `docs/diary/` | The project's own diary, one entry at a time |
| `docs/BRIEF.md`, `docs/REPORT.md` | The blank brief, and the shape of every report (from the Qrious Coding kit) |
| `public/` | The live site: `index.html`, `style.css`, `.htaccess` |
| `tools/check.sh` | The quick round |
| `.github/workflows/publish.yml` | What GitHub does on every save to `main` |
