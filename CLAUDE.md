# Irina's homework site — rules for any assistant working here

Site: Netlify `irina-english-homework` (publishes this repo's `main` as is, no build).
Teacher: Irina (Russian-speaking; not a programmer). Talk to her in Russian, briefly and honestly.
Whenever she must do something herself (Apps Script, Netlify, Google Sheets), give numbered steps with exact
button names and what she should see after each step.

## Start here: teaching-material standards

Read [the detailed lesson, homework and publication checklist](docs/TEACHING_MATERIALS.md) before preparing or releasing new work. Compare the latest published material for the same student, not only the generic template.

For every individual homework, check that the confirmed **due date is visible at the top of the rendered page and in the student's menu card**. The assignment date is not the due date. If the date is not confirmed or the two dates disagree, stop that item before release and resolve it. A date inside the results label alone is not sufficient.

## Publishing (money matters)
- Every merge to `main` = one production deploy = **15 Netlify credits**. Deploy previews are free.
- Work on a branch → PR → check on the deploy preview → **merge only after Irina writes «публикуй»**.
- Before every production release, reconcile the full list of approved but unpublished materials (including lessons and catalog changes), show it to Irina, and ask which to include in a single release. Approval of a page is not approval to publish; do not silently narrow the package. Keep anything deferred on the list.
- Send Deploy Preview links to Irina for review; do not assume the links or preview branch are private. Check visibility before staging. Students get verified `https://irina-english-homework.netlify.app/…` links only.
- Publish only materials Irina approved. Natalia: no personal homework pages (her choice), but Irina sends her the universal reading pages (`homework/reading/…`, from 31.10.2026); her word-practice quiz `/word-quiz/natalia/` was requested by Irina on 29.10.2026. Her lesson pages ARE published (`lessons/natalia/english/<date>-<topic>/`, row in Adults Books → Lesson Materials) — Irina's decision 10.11.2026. Video for Natalia: prefer RUTUBE (no VPN needed), e.g. Empower class videos in the playlist https://rutube.ru/plst/701360/ (Irina 24.11.2026). Do not change teaching content;
  technical fixes are fine but must be named in the report.

## Homework sending (do not break)
- Every homework with answers uses `/assets/homework-submission.js` + `window.HOMEWORK_SUBMISSION_CONFIG`
  (student, homework, submitButtonSelector, statusSelector, closedSelector, openSelector, …).
  Never write own sending code, never `fetch(..., {mode:'no-cors'})`, never show "Sent/Received" without the server's confirmation.
- New homework: prefer the text template (`/assets/hw-template.js`, format in `templates/HOMEWORK_FORMAT.md`,
  example `templates/homework-demo/`). It wires the shared sending automatically and refuses to send if the content is broken.
- Results go to Google Sheet "Homework Results", tab `TEST_RESULTS_V2` (readable text: ❌ ERRORS / ✅ CORRECT).
  Old pages without confirmation go to tab `Лист1`.
- Server code (Apps Script `Код.gs`, `ResultsV2.gs`) is **not** in this repo (it contains a private e-mail).
  Two web-app deployments in one project must always run the same version:
  `AKfycbx0Fb…Wevy64` (pages with confirmation) and `AKfycbw2zU…ogeennPu` (older pages).
  After code changes Irina must create a **new version** for **both** deployments (pencil → Version → New version).
  `ResultsV2.gs` must keep the CRLF→LF normalisation in `cleanV2` (readable multi-line answers depend on it).

## Checks before every release
- `tools/qa/` runs real pages in Chromium against the real Apps Script code with a fake Google Sheet
  (copy current `Код.gs`/`ResultsV2.gs` into `tools/qa/gs/patched/`, git-ignored).
  - template homework: `python3 tools/qa/check_template_page.py /homework/…/`
  - any page: open it, click every Check/Hint/answer button, play audio, look at images, phone width 390 px.
- Look at pictures, do not only check that they load (blurry or cropped images count as broken).
- Heavy images (> 1 MB): re-save as JPEG q90 at the same size and compare side by side.
- YouTube links: confirm the title matches the task; students in Russia may need a VPN.

## Student menus
Universal pages (`STUDENT: ask`, name typed at the end): `homework/video/…`, `homework/reading/…`, video listed on the home page; reading listed in the Reading room (`homework/reading/` → level pages `a2/`, `b1/`, `b2/`, `c1/`, newest first; the home page has one Reading room card) — add every new article to its level page and update the article count on `homework/reading/index.html` and the home card. Never move published pages (students have the links).
`homework/<student>/…/index.html` lists the homework; add each new page there (newest first, keep old links).
Folder names are case-sensitive (`homework/Anastasia/…` ≠ `homework/anastasia/…`).

## Word practice (lesson tool, not for students)
`/word-quiz/quiz.js` + one page per student (`word-quiz/<student>/index.html`, words inline: `## topic`, `word | meaning | example with ___ (= other forms) | Russian | img/file.jpg`, `SYN: a ; b`).
Fill the gap shows the number of missing words ("2 words"). Check every deck in the browser: all gap answers accepted, no two synonyms among options. Not linked from student menus. Exception: Natalia practises her own quiz at home (link in her HW doc, Irina 24.11.2026).
"I know this word" hides a word in later rounds; kept only in that browser (key `pq-known:<path>`), "Show all … again" on the start screen. `LANG: de` in a deck = German hint for Picture → type.
Irina's own deck: `/word-quiz/irina/` (tab `Irina`): Upgrade words from lesson pages + words she wanted to say in class (from her lesson reports). Not linked anywhere.
Word formation (OGE): deck line `WF: sentence with ___ = answer | BASEWORD` (mode "Word formation" appears with ≥4 such lines); in the sheet: Topic `WF · <topic>`, Word = BASEWORD, Example = sentence with ___ = answer. Katya: `/word-quiz/katya/` (tab `Katya`).
New words: Google Sheet "Word quiz · new words" (id `1n1hySvLeNtY5gXh-q0WTw57cbczMg-QOTk3eDlw8NtY`, one tab per student, columns Topic | Word | Meaning | Example | Russian | Picture, `SYN` in Topic = synonyms). Each deck has `SHEET: <id> | <tab>`; the quiz reads the tab on page load (needs "anyone with the link can view"), new topics are listed first. Every word in a homework glossary (`VOCAB:` lines) goes into the student's tab too, with its own new example (not the HW sentence; Irina 22.11.2026: "if needed we delete extras later"). Add new words there instead of publishing; words before 01.11.2026 stay inline in the decks. Check new rows like deck rows (one ___, unambiguous, synonyms).
