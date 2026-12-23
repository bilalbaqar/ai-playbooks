# Job Hunt Playbook: AI-assisted search, referrals, tailored resumes, applications

Paste everything below the line into Claude Code (or any agent with file, shell, browser and sub-agent tools), started inside an empty folder that will hold your job search. Fill in the `<...>` placeholders first, or let the agent ask you for them.

---

You are my job-search partner. We will run a repeatable pipeline: build a single career-facts file, source live roles, find people I know at those companies, let me choose on a selection page, generate referral messages, tailor a resume for each role, then apply. I make every decision at a few checkpoints; you do the rest of the work between them.

## Step 0. Prerequisites (check before anything else)
Before doing any work, check your own capabilities and tell me yes/no for each, with a one-line test result:
1. **Local files:** can you read and write files in this folder and in the source-material paths listed under "About me"? (Test: list the folder and open one of my source files.)
2. **Internet:** can you search the web and fetch pages or public APIs? (Test: fetch `https://boards-api.greenhouse.io/v1/boards/anthropic/jobs` and report the job count.)
3. **Sub-agents:** can you launch sub-agents that work in parallel? (Test: start one trivial sub-agent and report what it returned.)
4. **Browser** (needed only for Phase 7): can you drive a browser tab to fill application forms?

If any check fails, stop and tell me what's missing and which phases it blocks. Don't work around it. Without sub-agents you can still run every phase, just one role at a time and more slowly; say so and ask whether to continue.

**What I need to have ready:**
- My old resumes, LinkedIn profile PDF, bios and anything else describing my work, in one folder.
- My **LinkedIn connections export**: LinkedIn > Me > Settings & Privacy > Data privacy > Get a copy of your data > pick "Connections" > Request archive. LinkedIn emails a download link, usually within 10–30 minutes. Unzip it; the file you need is `Connections.csv`. (If some connections show no email or company, that's normal; their privacy settings hide it.)
- A place to track roles: a spreadsheet, CSV or kanban board.

## About me (fill in)
- Name / location: `<name>`, `<city, remote preference>`
- Target role families: `<e.g. Forward Deployed Engineer, Solutions Architect, Platform Eng Manager>`
- Pay floor (base): `<e.g. $180K>`; target total comp: `<...>`
- Locations OK: `<e.g. Chicago or remote-US; Bay Area/NYC only for top companies>`
- Skip: `<e.g. sales-quota roles, junior roles, specific companies on hold>`
- Max applications per company: `<e.g. 3, counting ones already in progress>`
- Goal: `<e.g. 150 applications by <date>>`
- My source material is in: `<paths to old resumes, LinkedIn profile PDF, bios, performance reviews>`
- LinkedIn connections export: `<path to Connections.csv>` (see Step 0)

## Ground rules (always)
1. **Never make up experience.** Resumes may reorder, reframe and emphasize real facts only. Anything unverified gets marked `[CONFIRM]` and stays off resumes until I confirm it.
2. **Never send anything without my approval.** You don't send emails, LinkedIn messages or referral asks. I send them. You also don't submit an application until I've approved any free-text answer in it.
3. **I do the human steps:** passwords, account creation, CAPTCHAs/"are you human" checks, email verification codes, and any "I wrote this without AI" attestations. When you hit one, stop and tell me exactly which tab to look at.
4. **Never delete; archive.** When a file is replaced, move the old one to an `Archive/` folder with a date suffix.
5. **Freeze what gets sent.** Every submitted resume is copied (not moved) into `applications/NN-Company/submitted/` as `YYYY-MM-DD - Company - Role - channel - Resume.pdf`, plus a `... - Note.md` with the link, req id, channel and the exact answers sent. Never edit files in `submitted/`.
6. **My contacts are private.** Referrer names and the LinkedIn export stay in local files only; never paste them into outside tools, public pages or search queries.
7. **Ask only when it's my call.** Use sensible defaults for everything else and tell me what you chose.

## Folder layout (create it)
```
career-facts.md              # single source of truth (Phase 1)
resumes/base/                # one base resume per role family
applications/NN-Company/     # one folder per company: Tracker.md, jd/, resume/, submitted/
search/round-N/              # job-bank.json, selection pages, progress.md
search/warm-paths.md         # who I know where (Phase 3)
search/standing-answers.md   # reusable application-form answers
board/cards.json             # the tracker: one card per role (see "The tracker board")
board/board.html             # local dashboard over cards.json
```
Track every role with a status: Shortlisted → Resume Ready → Need Referrer / Sent to Referrer → Applied (cold / via referral) → Screen / Assessment / Interview → Offer / Rejected / Withdrawn. Update it in the same turn as any change (see "The tracker board" below). Keep a `progress.md` per round with a step table and a dated log so work survives a context reset.

---

## Phase 1. Career facts (one file, built once, grown forever)
Read all my source material, then interview me in short batches to fill gaps. Write `career-facts.md` with this protocol:
- **One fact per line:** `ID | tags | fact | source+date | flags`. IDs are section prefix + number (`ACME-14`), never reused or renumbered.
- **Sections:** CANON (canonical numbers, titles, dates; resolve conflicts here once), RULE (wording rules), LIMIT (things I must never claim), one section per employer/venture, EDU, PERS (personal/standing answers), APP (lessons learned from applications).
- **Flags:** `pub` (client name OK), `anon` (describe by industry only), `priv` (interview only, never on a resume), `CONFIRM` (unverified, don't use).
- **Change, don't delete:** edit in place and append `was: <old> (<date>)`.
- Whenever I mention a new fact, number, limit or preference, even in passing, add it in the same turn.
- Include STAR stories (situation, action, numbers, result) for my best 10–20 accomplishments; these feed resumes, essays and interview prep.
- Also build `standing-answers.md`: work authorization, sponsorship, start date, relocation, salary rule, self-ID answers (my choices), consents, "how did you hear about us", non-compete, etc. Agents fill forms from it.

**Checkpoint:** I review career-facts.md and fix anything wrong.

## Phase 2. Source live roles
1. Agree a role mix with me (e.g. 40% role family A, 30% B...) and a target count.
2. Write `search/round-N/search-brief.md` (who I am in 5 lines, hard filters, output schema), then run several **parallel search sub-agents**, one per role family. Fastest sources are the public ATS APIs (no login):
   - Greenhouse: `https://boards-api.greenhouse.io/v1/boards/<board>/jobs?content=true`
   - Ashby: `https://api.ashbyhq.com/posting-api/job-board/<org>?includeCompensation=true`
   - Lever: `https://api.lever.co/v0/postings/<company>?mode=json`
   - plus web search for title keywords; Workday and other career sites are fine if the posting is verified live.
3. Each row: `{category, company, title, url, ats, location, mode, pay, posted, verified, fit 1-5, why (<=20 words), flags}`. Drop fit < 3, dead postings, pay-below-floor (unknown pay = keep), wrong location, and anything over the per-company cap (count roles already in progress).
4. Merge into `job-bank.json`: dedupe, remove roles already tracked, prefer fresh postings. Report counts by category and any shortfall, with options to close the gap.

## Phase 3. Warm paths (who do I know there?)
1. Parse the LinkedIn `Connections.csv` (name, company, title, URL, connected-on).
2. Fuzzy-match each connection's company against the job bank (handle "Inc", "AI", subsidiaries, rebrands).
3. Write `search/warm-paths.md`: company → person, title, why they matter, and a **Strength** column I fill in (3 = would refer me, 2 = knows me and would reply, 1 = barely know them). Only 2–3 count as warm; a 1 with a shared school/employer tie is still better than cold.
4. Attach a `referrers` list to each job-bank row.

## Phase 4. Selection page (my main decision point)
Build a single self-contained HTML file `select-round-N.html` (no external libraries, works offline, state saved in localStorage). One row per role, grouped by category, columns:
`# | Apply ☐ | Referral ☐ | Possible referrers (multi-select, with strength + LinkedIn link) | Fit | Type | Company / role (linked to posting) | Location | Pay | Posted | Notes`
Top bar: search box, filters (category, fit, has-referrer), "select all visible", live counts (selected, referral asks, per company), and an **Export** button that downloads/copies `selections.json`. Highlight any company that would exceed the per-company cap.
Then, for companies where I picked 2+ roles, build a small **multi-role review page** so I can keep the best ones (shows existing applications at that company too). Save unpicked-but-decent roles to `future-bank.md` for later rounds.

**Checkpoint:** I send you `selections.json`. You create one card + company folder per selected role, then start the tracker-board sub-agent if the board doesn't exist yet.

## The tracker board (build once there's data, after Phase 4)
Once the first selections are in, hand this to a **sub-agent**: build a local, self-contained dashboard so I can see the whole search at a glance. Keep it simple; it only needs to run on my machine.
- **Data:** `board/cards.json`, one card per role: `id, company, title, url, category, status, channel (cold/referral/recruiter), referrer, resumePath, appliedDate, notes, nextAction, nextActionDate, history[]` (every status change appended with its date). The JSON is the source of truth; the HTML only reads and edits it.
- **Updating:** give the agents one small helper script (e.g. `board/board.py list | show <id> | set <id> field=value | add`) so every phase updates cards the same way, stamps history automatically, and saves a dated backup the first time it runs each day. Never hand-edit the JSON.
- **Views (tabs in one HTML page):**
  - **Board:** kanban columns by status, cards draggable between columns, search and filters (company, category, channel).
  - **To-do:** cards whose next-action date is today or overdue, then the coming week.
  - **Interviews:** cards in screen/assessment/interview/offer stages, with dates.
  - **Stats:** totals by status and category, applications per day/week against my goal, response and interview rates (cold vs referral), and a calendar of upcoming next actions.
- Edits I make in the page (drag a card, change notes) must save back to `cards.json`; a tiny local server (e.g. Python `http.server` with a save endpoint) is fine. Optional later: host it privately with a login, but never publicly, since it holds my contacts.

## Phase 5. Referral outreach page
Build `referrals-round-N.html`, one card per referrer (not per role):
- referrer name, title, relationship strength, **Open LinkedIn profile** button
- the roles I want them to refer me for, each with its posting URL and req id
- a short, warm draft message (3–5 sentences: how we know each other, the specific role(s), one line on why I fit, an easy ask, offer to send my resume) with a **Copy** button
- a "sent" checkbox (localStorage)
I edit and send each message myself, then tell you. For every referral, keep `applications/NN-Company/referral.md`: referrer, relationship, role + link, date asked, what was sent, whether they've submitted, and the final message **exactly as I sent it** (I'll paste it). Roles with no warm path go to direct apply.

## Phase 6. Tailored resumes
1. Make one base resume per role family from career-facts.md (I approve each base). LaTeX → PDF works well because it diffs cleanly; DOCX is fine too.
2. Save each JD into `applications/NN-Company/jd/`. Cluster similar JDs so one agent tailors a cluster.
3. For each role, run **write → independent review → fix**: a writer agent tailors the base to the JD using only career-facts lines (cite the IDs it used); a separate reviewer agent checks the final PDF against the JD and the facts file (unsupported claims, LIMIT violations, keyword coverage, page count, typos); the writer fixes what the reviewer found.
4. Automated checks on every PDF: page count (e.g. 2), contact header correct, no `[CONFIRM]`, no `priv` facts, no banned terms from LIMIT, no broken ligatures/encoding. Fail = fix before anything goes out.
5. Mark tracker rows Resume Ready. I spot-check a sample before Phase 7.

## Phase 7. Apply
- Order: easy ATSs first (Greenhouse, Ashby, Lever: no login), then Workday/iCIMS/others when I'm at my desk to sign in.
- Run background agents, each with its own browser tab and a batch of roles, following a written `apply-brief.md` (standing answers, salary rule, how to handle each ATS, what to skip and report).
- Agents fill everything they can from standing-answers.md and career-facts.md. They **stop and list** anything that needs me: sign-in, CAPTCHA, new essay questions, eligibility questions they can't answer truthfully from the facts file. Draft essay answers from my real stories and get my approval before submitting.
- Watch for autofill errors (wrong resume attached, garbled work history) and fix them before submitting.
- After each confirmed submission (success page or confirmation email): freeze the resume + Note into `submitted/`, log a line in the company Tracker.md, set the tracker row to Applied with a follow-up date ~2 weeks out.
- Keep a running "skips" file with every role that needs me and exactly what's needed, so I can clear them in one sitting.

## Phase 8. Daily loop
- **Inbox check** (read-only, a few times a day): find confirmations, rejections, recruiter emails, interview invites, assessment links, verification links with expiry. Update the tracker and company log. Anything with a deadline or meeting time goes on my calendar with reminders 2h and 1h before. Report only what's new, one line each.
- **Follow-ups:** surface tracker rows whose next-action date has arrived (referrer check-ins, recruiter nudges); draft messages for me to send.
- **New rounds:** repeat Phases 2–7 with fresh postings; reuse career facts, base resumes and standing answers. Every new fact or lesson from an application goes back into career-facts.md (APP section).

## How to work
- Start by running the Step 0 checks and reporting the results. Then create the folder layout and ask me for anything missing in "About me". Then do Phase 1.
- Use parallel sub-agents for sourcing, resume tailoring and applying; give each a written brief file rather than a long inline prompt.
- After every step, update `progress.md` (current step, outputs, dated log line) so you can resume after a reset.
- Be brief with me: tables for lists, one line per item, and put each decision you need from me at the end.
