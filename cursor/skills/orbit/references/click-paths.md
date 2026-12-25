# ORBIT click paths

Version 2.0 · 2026-12-24. The rules in SKILL.md apply to every step here.

Labels in code marks are the exact words on the page; a narrow window may shorten a tab's label.

### Working the pages

- **Uploading:** do not click a drop area, which opens the computer's file window. Set the file on the hidden file input next to that drop area's label with your upload tool. If you cannot, ask the user to drop it.
- **Dropdowns** and **suggestion boxes:** open or type, then click the option in the list.
- Extra options sit under `More options` or `Filters`. Open it first. Check that a tab, chip or switch shows as selected.
- `Show the …` or `Open …` means an earlier result is still there.
- `Hold to remove` and other hold buttons are for the user. Leave drag editing to the user.
- A cookie banner: the privacy choice is the user's.
- Pop-up messages vanish, so rely on result headings. Long jobs: wait and look again; never press a run button twice.
- After a download, check the file arrived. Close a rating window without rating.

### Common errors

- "Your session expired": the user signs in again.
- "No credits remaining" or "This check costs N credits and you have M": stop and tell the user. An institution's limit message: they ask their admin.
- "in the last hour, which is the limit": wait the time it gives.
- A Word file that cannot be read: the user saves it again from Word as .docx. PDF manuscripts are not supported. A zip with several Word files: ask which.
- A failed run says whether credits were taken.

### Research Topic Finder

`/dashboard/topics`

1. `Your area`: type a field or a sentence. Optional, under `More options`: `Method or skill`, `Region`, `Data or lab access`, `Time you have`.
2. Press `Find 5 ideas · Free`. Done when the list says how many ideas it found. Read the two paper counts before any percentage. It does not pick a best topic.
3. On an idea: `See papers`, or `Write brief` (counts as a search). Then `Download PDF` or `Download .docx`. A brief is a starting point: check every claim.

Errors: "You have used all your free searches" or "The Topic Finder is busy today": wait or tell the user.

### Literature Discovery

`/dashboard/discovery`

1. In `Search papers` type keywords, a sentence or a DOI (ask first for an abstract), then `Search`. `Search by meaning instead` / `Search by keywords instead` switch the mode.
2. `Filters`: `Only show free-to-read papers`, `From year`, `To year`, and the sort: `Relevance`, `Newest first`, `Most cited (citation count)`. Citation count is not quality.
3. Open a paper for `Cited by`, `References`, `Similar papers` and `Map this paper`. Export with `RIS`, `BibTeX`, `CSV` or `Markdown` before leaving.
4. ORBIT ranking: narrow the list first. Press `1 credit` beside "Which of these actually matter to your paper?", fill `Your abstract` (120 characters or more), then press the button starting `Analyse` (1 credit, up to 30 results). Done when "Analysis ready" shows. `Copy paragraph` copies a draft to rewrite, never to paste into the paper unread.

Read a retraction notice before citing a paper marked retracted.

**Library** (`/dashboard/library`, Starter and Ultra): `Save` on a paper (ask first); export `RIS` or `BibTeX`.

### Research Gap Finder

`/dashboard/research-gap-finder`. AI-assisted starting point. Read every quote before you use a gap. The report needs their AI key. Only the PDFs' text is sent, kept until the report is ready; the report is kept 24 hours.

1. `Drop PDFs here, or choose them`: 3 to 20 papers, up to 10 MB each; or in Library or Literature Discovery select papers and press `Find gaps in these N papers`. Optionally name the area.
2. Press `Build the study table · Free`.
3. The user ticks the consent box. After their yes, press `Find the gaps for 2 credits`. Charged if 1 or more hold up.
4. Done when "Your gap report" shows. `Download PDF` or `Download Word`.

Read each quote before using a gap. "Still open?" is a count of later papers, not a verdict.

### Dataset Discovery

`/dashboard/datasets`

1. Tab `Find datasets`: choose `DOI registries` or `Hugging Face` (names only, so one or two words), type, `Search`. Read the licence; "not stated" is not permission. Open `Dataset card`. Export `RIS`, `BibTeX`, `CSV` or `Markdown`.
2. Tab `Where to deposit mine`: pick `Your field`. Prefer a repository marked as giving a DOI.
3. Tab `Data statement`: pick `Journal or publisher`, add what happened to the data, then `Copy` or `Word (.docx)`. Tick "openly available" or "share on request" only if the user says it is true.

### Readiness Check

`/dashboard/readiness`. The manuscript is read in the browser and not uploaded.

1. Tab `Browse styles & journals` (search and pick), `Paste a guidelines URL` or `Upload a guidelines PDF`. Press `Continue`.
2. `Drop your finished manuscript here` (.docx, up to 10 MB). Choose `Research article` or `Review`. The switch `Also check funders and trial numbers online` sends those numbers out: ask first.
3. Compare `Rule Preview` with the journal's own page.
4. Press `Run the check · 1 credit` (style) or `· 2 credits` (journal), or `Run free re-check · Free` (same paper and journal within 24 hours).
5. Done when the report shows. `Download report`; `Check another` starts over.

Never add names or affiliations to a blind-review paper to pass a check.

### Reference Check

`/dashboard/references`

1. Tab `Paste a list · 1 credit`: fill `Your reference list`, press `Check references`. Or tab `My manuscript · 2 credits`: `Drop a .docx here, or choose one` (.docx, .tex with .bib, .zip), press `Read the list`, then `Check N references`. Up to 300 references. Nothing is charged if none matches a published record.
2. Done when the results show. Choose a journal or `No specific journal` and a style, then `Download .docx`, `Download .bib` or `Open in Overleaf` (sends the list to Overleaf: ask first).

"No reference section found": the paper needs a References heading. Treat each disagreement as a question: open the DOI and decide.

### AI Content Remover

`/dashboard/ai-content-remover`. Needs the user's AI key. Files are stored encrypted for a short time: up to 30 minutes while checking, about 1 hour after a run.

1. `Drop your manuscript here` and `Drop the report PDF here` (a Turnitin or iThenticate AI-writing report, up to 10 MB each). Choose `Low · 3 credits` or `High · 4 credits`. Press `Start the free look · Free`.
2. The user ticks "Your manuscript text is sent to (their provider) using your own key." Then, after their yes, `Run Low · 3 credits` or `Run High · 4 credits`.
3. Done when "Your edited paper is ready" shows. Download `Tracked changes (.docx)`, `Clean copy (.docx)`, `Change list (.json)` at once.

Say plainly: no score is promised. The user accepts or rejects each change in Word and follows the journal's rule on disclosing AI use.

### Plagiarism Remover

`/dashboard/plagiarism-remover`. Needs the user's AI key and a free OpenAlex key. Files are stored encrypted for up to 30 minutes while checking, about 1 hour after a run, or 24 hours with the email option.

1. `Drop your manuscript here`; optionally `Drop your Turnitin report here` and `Add PDFs` of cited papers (up to 10). Press `Check similarity · Free` (can take over two minutes). `Check again with these PDFs` is optional.
2. Choose `Low` or `High`. The user ticks the consent box. After their yes, press `Reduce similarity · Low · 2 credits` (or High).
3. Done when "Your reworded paper is ready" shows. Download the same three files.

Say plainly: the free number is an estimate, not a Turnitin score, and no score is promised. It is not a way to hide copying: uncited text needs a citation, not rewording.

Expired free check: run it again. Missing OpenAlex key: the user adds it on Profile.

### Smart Reviewer

`/dashboard/smart-reviewer`. AI-simulated review, not a prediction of any journal's decision. Needs the user's OpenAI, Anthropic or Groq key. The paper is kept encrypted until the review is ready, the review for 24 hours.

1. `Drop your manuscript here` (.docx, .doc, .odt or .rtf, in English, up to 10 MB). Choose `Standard · 3 credits` or `Deep · 6 credits`; under `More options` a journal (`Start typing a journal name`) and `Document type`.
2. Press `Start the free look · Free`.
3. The user ticks "Your manuscript text is sent to (their provider) using your own key." Then, after their yes, `Run Standard · 3 credits` or `Run Deep · 6 credits`.
4. Done when "Your review" shows. `Download PDF` or `Download Word (.docx)`.

"This report is no longer kept": it expired. A concern marked not confirmed is not a finding.

### Format Paper

`/dashboard/format`. 42 built-in templates, or the user's own.

1. `Drop your research paper here` (.docx, .doc, .odt, .rtf, .docm or .zip, up to 10 MB). `Choose a template`.
2. Press a template name, or `Custom Template` and drop their .docx or .dotx. `Continue`.
3. Check what ORBIT read, fix wrong lines, then `See the preview`. `Looks right, see the preview` or `This is my paper, convert anyway` are the user's call.
4. Look at the preview with the user. The credit is spent on this click: `Download .docx · 1 credit` (or `2 credits`). Ask first.

A "looks like a journal's template, not your paper" message: upload their own draft. `Format for another journal` starts the next. Compare the file with the journal's template.

### Figure Builder

`/dashboard/figures`

- `From a table`: `Drop CSV, TSV or XLSX here, or choose one`, or `Or paste a table` and `Parse pasted table`. `Analyse table · 1 credit` spends it. Pick a chart, set `Figure title`, `Printed width`, `Colours`. Never retype the user's numbers.
- `From text`: paste the user's own words (15 to 1,500), pick a type, `Build diagram · 1 credit`. Needs their AI key. A missing count stays "n = ?": never fill it with a worked-out number.
- `Check a figure` (free): pick `Journal or publisher` and `What the figure is`, then upload.

Download `SVG`, `PNG 300 DPI`, `600`, `1200`, the same for `TIFF`, `Vector PDF` or `Slide (.pptx)`. Check every point and box against the source.

### Journal Suggestion

`/dashboard/suggest` (page heading "Find a Journal")

1. Tab `Suggest journals`: `Title`, `Abstract` (25 words or more). Optional `Fee`, `Free to publish`, `Open access`; under `More options`: `Your ORCID iD`, `DOAJ listed`, `Leiden core only`, `Best match` / `Cheapest first`.
2. Press `Find journals`. Done when "ORBIT read your abstract as being about" shows. If those topics are wrong, add clearer field words and run again. Compare a run without filters.
3. `More about this journal` for reasons and warnings. It gives no impact factor, quartile or acceptance odds.
4. History: tab `Journal history` (`?tab=history`), type a name or ISSN and click it; `Check it on Scopus` leaves ORBIT.

### Submission Letters

`/dashboard/cover-letter`. Needs the user's AI key. Nothing is saved, so copy or download before leaving.

1. Choose `New submission`, `Resubmission` or `Transfer`. Fill the journal box, `Paper title`, `Abstract` (120 characters or more), and for resubmission `What you changed`; for transfer the first journal and who suggested the move.
2. Press `Draft the cover letter · 1 credit` (or resubmission / transfer letter).
3. Done when the `Letter draft` box fills. `Copy text` or `Download .docx`.

Response to reviewers: choose `Response`, paste `The reviewers' comments`, `Split into points` (free), add `What you did` per point, `Draft the responses · 1 credit`, then `Copy the letter` or `Word (.docx)`. Fill every blank from facts the user gives.

### Paper to Slides

`/dashboard/deck`

1. `Drop a .docx here, or choose one` (up to 10 MB, 250 words or more).
2. Pick `Conference talk`, `Thesis or viva defense`, `Lab meeting or journal club` or `Lightning talk` and a length. Tab `Outline · 1 credit` or `Narrated · 3 credits` (needs their AI key).
3. Press `Plan the talk`. The credit is spent here.
4. Review: `Remove slide N`, edit, `Done`. Pick a theme, `Build and download` (free; the file downloads by itself). `Try another theme` is free.

If narration fails ORBIT gives the outline deck at the outline price. Check every number against the paper.

### Paper to Poster

`/dashboard/poster`. Your own sentences, or the same ones shortened by AI on your own key. Read the whole poster before you print it. My sentences needs no AI key. Cost: 1 credit, or 3 with Shortened by AI, spent when the poster is made; editing and downloads are then free.

1. `Drop your .docx here, or choose one` (up to 10 MB), or `Only have an abstract?` and fill `Title`, `Authors`, `Abstract` (60 words or more; a thin poster).
2. `Poster size`: A0 and A1 (portrait or landscape), 48 x 36 in, 36 x 48 in, a 16:9 digital poster for a screen, or a custom size (short side at least 420 mm, long side at most 2600 mm). Or `Find your conference`: 13 conferences (NeurIPS, CVPR, EGU and ESMO among them) can be found by name: the size is set and the checks compare the poster with it, and for a few with other things the conference asks for, as read on its own page on 23 Dec 2026. Most are rules for 2026 meetings. For any other conference ORBIT knows no rules.
3. Choose `My sentences · 1 credit` or `Shortened by AI · 3 credits`. The second needs their AI key and their tick on the consent box; it only leaves words out, so compare each line with the full sentence.
- Press `Make my poster`. In the "Replace your poster?" window, `Keep my poster` or `Make a new one` is the user's choice (a new one costs again).
- Edit: classic (the main message on top, the sections in columns), billboard (the main message large in the middle, for wide pages at least 70 cm high) and digital (one 16:9 screen with the message, one figure and up to 3 short points). Type only what the user gives. The logo tick is theirs. Go through the checks.
- Press `Download`, then `Download PDF` (for printing), `Download PowerPoint` or `Download picture`. Over 56 inches the PowerPoint is half size.

Say that the poster is not saved: download before leaving.

### Conference Deadlines

`/conference-deadlines`, free, no sign-in: read "Upcoming deadlines". Confirm each date on the conference's own site.
