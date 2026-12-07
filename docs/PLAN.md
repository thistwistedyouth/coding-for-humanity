# The plan

WHO DOES THIS HELP? Anyone who builds with AI and wants to do it well, and whoever their builds then help.

Purpose: what this site is, what is built, and how signing could work | Read when: every piece of work | Written: 2026-12-07

## 1. What it is, in Clive's words (7 Dec 2026, 01:12)

"a nicely presented page explaining how ai coding can and should be done more efficiently and should create benefits that outweigh the energy needed to create the product. This is about making tools that save and improve things and help people. we ask people to sign to note that they desire coding to be used for good. Are aim is to get a million signatures and not bots. We want a pledg. no harvesting of your emails, they are just use to confirm the pledge.."

## 2. What is built (brief 01)

One page, `public/index.html`:
1. The opening: the headline, the case in three lines, and the test (what it took, what it gives back).
2. The aim: one million people, and no bots.
3. What a build costs: two figures, each with its source, read on 6 Dec 2026.
4. Spend it once.
5. Four questions before you build.
6. The pledge, in Clive's own words of 01:33: two sentences and a question.
7. How signing will work: three steps, and what an email address is used for.
8. What you can do today.

## 3. Signing: a plan, not built

### What has to be true
- A PERSON, NOT A BOT, stands behind each pledge: confirmed by a link sent to an email address.
- THE ADDRESS IS USED TO CONFIRM THE PLEDGE AND FOR NOTHING ELSE. No newsletter, no list passed on, no harvesting. His words.
- THE SAME ADDRESS CANNOT SIGN TWICE, or the count means nothing.
- THE COUNT shows confirmed pledges only.

### What that needs, in plain words
Plain files cannot remember anything, so signing needs two things this site does not have yet:
- SOMEWHERE TO KEEP A LIST: a small database on the same hosting.
- SOMETHING TO SEND THE EMAIL: a little server code, and a sending address at this name that other mail servers trust.

That is a real change: the page stops being plain files only, and a handover then includes the database.

### How to keep the promise about addresses
Do not keep the address. Keep a fingerprint of it.
- When someone signs, the server sends the confirming email and then keeps only a scrambled fingerprint of the address (a one-way sum, mixed with a secret kept on the server), never the address itself.
- The fingerprint is enough to stop the same address signing twice. It cannot be turned back into the address, and it cannot be used to send anyone anything.
- A pledge not confirmed within a few days is deleted.
- SAID HONESTLY ON THE PAGE: "We do not keep your address. We keep a scrambled fingerprint of it, so the same address cannot sign twice."
- A fingerprint of an address is still information about a person in the eyes of data protection law, so the page needs a short, plain privacy note saying who is responsible and how to have a pledge removed. A session is not a lawyer: Clive's own reviewer should read that note.

### Keeping bots out
- The confirming link is the main guard: no confirmation, no pledge.
- A hidden field that only a bot fills in, and a limit on how many pledges one connection can start in an hour.
- No puzzle from another company: it would load their code and watch visitors, which the page promises not to do.

### At a million
A shared hosting package limits how many emails it will send in an hour. Long before a million, the sending would move to a service made for it. That is a later decision, and it does not change what is kept.

### A name to show (his answer, 7 Dec, 01:27: "Name")
A shown name is the one thing kept that a person can be known by, so it is kept carefully.
- THE NAME IS WHAT THE SIGNER TYPES, short, and shown as plain words only. A first name and an initial is enough, and the page says so.
- IT SHOWS ONLY AFTER THE LINK IN THE EMAIL IS PRESSED. An unconfirmed name is never shown and is deleted after a few days.
- EVERY CONFIRMING EMAIL CARRIES A SECOND LINK: remove my pledge. It works without the address being kept.
- A MILLION NAMES IS NOT ONE PAGE. The page shows the count and the newest few; the rest is paged.
- A NAME CAN BE SOMEONE ELSE'S, OR RUDE. So: a short list of words that are refused, a way for anyone to report a name, and Clive able to take one down. While the numbers are small, names could wait for his yes before they show: his to decide.
- THE PRIVACY NOTE says a name and a fingerprint are kept, why, for how long, and how to have them removed.

### Something back for a signer (his idea, 7 Dec, 01:30; not decided)
"their should be a benefit to the people pledging they get an ethical coding badge for their site and a link from this site?"

A session's view, his to overrule:
- THE BADGE: YES. Given to everyone whose pledge is confirmed. A small picture they download and keep with their own site, so nothing calls back here and this site never sees their visitors.
- WHAT IT SAYS MATTERS. "Ethical coder" would be a claim nobody has checked, and anyone could wear it. "I signed the Coding for Humanity pledge" is true, and it can link to the pledge so a visitor can read what was signed.
- THE LINK FROM HERE: CAREFULLY. A page of links to signers' sites is what link-sellers and bots look for, and the aim is no bots. It also reads as this site vouching for whatever is linked.
- SO, IF LINKS ARE WANTED: a link shows only after Clive has looked at the site and said yes; it is marked so that search engines give it no weight, which takes away the reason to sign for a link; and a link can be taken down.
- A SMALLER, SAFER FORM: every signer gets the badge and their name; a short list of projects made to the pledge, chosen by hand, gets the links.

### Clive's to answer before brief 02
ANSWERED, 7 Dec, 01:27: 1, "fine". 2, "Name". ANSWERED, 01:33: 3, The Matlock Therapy Centre Ltd (his words: "The Matlock Therapy"). 4, the pledge is his own words now (`DECISIONS.md`). STILL OPEN: whether names show straight away or wait for his yes, and whether signers get links (above).
1. Is it all right for this site to have a small database and a little server code, for signing only?
2. Does a signer give a name to be shown, or is it a count and nothing else? (A count alone keeps the least.)
3. Whose name stands on the privacy note as the one responsible?
4. Should the pledge's four lines be settled before signing opens, so nobody signs words that then change?

## 4. Later, his to decide

- Who keeps the project after him, and how they are chosen.
- Whether the longer pledge, Code for humanity at qriouscoding.com, and this one become one.
