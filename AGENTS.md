# AGENTS.md

Instructions for AI agents generating or editing resumes in this repo. The candidate lives and applies in Switzerland, so follow Swiss CV conventions below unless the user says otherwise.

## Candidate facts (source of truth)

Use these exactly. Never invent dates, numbers, employers, titles, levels, or technologies. If a fact is missing, ask the user instead of guessing.

| Field         | Value                                                                    |
| ------------- | ------------------------------------------------------------------------ |
| Name          | Sébastien Barbier                                                        |
| Date of birth | 31 January 1988 (shown without a "Born" label)                           |
| Location      | 8005 Zürich, Switzerland                                                 |
| Nationality   | French (shown as "French nationality")                                   |
| Work permit   | B permit (EU/EFTA)                                                       |
| Email         | contact@sebastienbarbier.com                                             |
| Website       | sebastienbarbier.com                                                     |
| Phone         | Only in `applications/` copies; use the placeholder `+41~xx~xxx~xx~xx` in the root `resume.tex` |
| Languages     | French: native, English: fluent (no CEFR level), German: B1 (Goethe-Zertifikat B1, passed July 2026) |
| Education     | Master's in Computer Science (2011) and Bachelor's in Computer Science (2009), University of Franche-Comté, France. The Erasmus year and HNC stay off the resume |

Portrait: `assets/resume-photo.jpg` (optimized) top-left in the Swiss header; omit for the public web variant (`\noresumephoto` / `\publicresumevariant`). Source masters stay out of the repo (`assets/resume_photo.jpg` is git-ignored).

Decided by the user, do not add: interests, availability or notice period, mention of work certificates, a "References available on request" line.

Product name: always write `Shellui` (never ShellUI). Shellui is a **personal project** (started Jan 2026, ongoing), not a job: show it in a "Personal Project" section (plural once there are several) with the title "Full-Stack Developer". Never use the word "Founder" for Shellui, in the header, the page header, bullets, or cover letters.

From Aug 2021 to Nov 2023, Sébastien was a **liquidity provider in crypto**, investing his own capital. Show it as "Liquidity Provider, Decentralized Finance (DeFi)" with the organisation line "Private investor (own capital)", never "Self-employed" (it was private asset management, not a registered business). Activity: on-chain DeFi AMM pools, which fully funded his living costs for over two years (no protocol names, no custom tooling claimed). In parallel, Sébastien worked on personal projects, which may be mentioned:

- **Seven23** (seven23.io, since 2011): open-source, end-to-end encrypted, fully manual budget app. Web app in React, Redux, MUI, D3 and Workbox (offline-first, runs without an account); backend on Django and Django REST Framework with Swagger/Redoc API docs, Docker images and GitHub Actions CI. 112 + 59 GitHub stars (170+ across both repositories). **Never list Seven23 on the root public `resume.tex`** (it remains on sebastienbarbier.com). Mention it in an application copy only if Sébastien asks.
- **FromEdwin.com**: learning project on asynchronous performance metrics; stopped and no longer online. Do not describe it as a live product.

SAP: employer legal name is **SAP (Schweiz) AG**, department Field Service Management (FSM) Self-Service & Platform Extensibility, Feb 2020 to Jul 2021, last title Associate Development Architect (earlier Technical Lead). Details come from `references/`.

## Reference documents

`references/` holds private source documents (work certificates, contracts, job descriptions, project notes). Read them before writing or rewriting experience: they are the preferred source for scope, technologies, and results, together with the facts above. Rules:

- Never quote or name the documents in the resume (no mention of work certificates), and never copy referee names or contact details.
- The folder is git-ignored and must never be pushed. `scripts/check-pii.sh` (pre-commit hook and CI) fails if any file under `references/` or `applications/` is tracked.
- If a fact is not in `references/`, the facts above, or the root `resume.tex`, ask the user.

## Swiss CV conventions

1. **Personal details in the header**: name, target title, email, phone, website, then one line with postcode and city, date of birth, nationality, and work permit. Swiss recruiters expect date of birth, nationality and permit; the permit tells them no visa sponsorship is needed.
2. **Length and format**: A4, two pages maximum, reverse chronological, `Mon YYYY -- Mon YYYY` dates.
   - **Never write "Present"** (or "today", "now") as an end date, for experience and projects alike: ATS parsers handle a real date better. Use the current month and year on the day the PDF is generated (for example `Jan 2026 -- Oct 2026`), and update it on every rebuild, in the root resume and in application copies.
3. **No unexplained gaps**: every period since 2009 is covered by a role, self-employment, or project. Gaps longer than three months need a one-line explanation.
4. **Languages with levels**: CEFR (A1 to C2) where known, otherwise native or fluent, exactly as in the facts table. German level matters for German-speaking Switzerland, so keep it visible.
5. **Facts over hype**: Swiss readers value precision and an understated tone. Prefer concrete scope, numbers, and outcomes; avoid words like "passionate", "rockstar", or "world-class".
6. **Soft skills section**: four or five short lines, each backed by evidence from the experience section (who, where, what). No unbacked adjectives.
7. **Education**: degree, field, institution, country, and year. Keep foreign degree names clear (for example "Master's in Computer Science").
8. **References**: no references line (user's choice). Never list referee names or contacts without explicit consent, and do not mention Swiss work certificates (Arbeitszeugnisse).
9. **Language of the CV**: match the job ad (English, German, or French). In German versions use Swiss spelling (`ss`, never `ß`) and `DD.MM.YYYY` dates.
10. **Leave out**: salary expectations, reasons for leaving, religion, marital status, and anything not relevant to the role. No interests or availability line (user's choice).
11. **Spelling of places**: use local names (`Zürich`) and company legal forms (`AG`, `GmbH`).

## Writing style

- No long blocks of text: the summary is at most three lines, and any text longer than two lines becomes separate bullets.
- Bullets: one idea each, ideally one line, never more than two. Prefer several short bullets over one long one.
- **What, how, result:** every experience and project bullet is one sentence that says what was done, how (with concrete technical terms: languages, frameworks, protocols, tools), and the result (scope, outcome, or number). Example: "Built durable background jobs (what) on Celery and Redis with retries and a transactional outbox (how), so no webhook is lost on failure (result)." Results must come from real facts (`references/`, facts above, root `resume.tex`); if no result is known, ask the user rather than inventing one.
- At most five bullets per role, fewer for older roles.
- Bold only job-relevant keywords, sparingly (a few per section).
- Older roles (before 2014) go in "Earlier Experience" with one bullet each.

## AI positioning

Keep the public resume and tailored copies aligned with [sebastienbarbier.com](https://sebastienbarbier.com): **AI is the first group** in the Technical Skills section. Within that group, order terms as on the site: **Agentic AI**, then **Autonomous systems**, then LLMs, streaming responses, structured outputs, tool calling, RAG, MCP, and AI-assisted engineering (coding agents in the daily workflow).

When tailoring or rewriting the About me summary, experience bullets, and cover letters (Interest and Desire in AIDA), **surface AI work prominently** where real facts support it, for example:

- Agentic AI and autonomous systems (wording must match what Sébastien actually shipped)
- LLM integrations, RAG, MCP, streaming chat UIs, and tool calling at **Unique AG**
- AI skills and tooling used in delivery (only tools and practices backed by `references/`, root `resume.tex`, or the site)

Do not invent AI scope, models, metrics, or employers. If a job ad or narrative needs AI evidence that is not in those sources, **ask Sébastien one specific question** before adding the claim. The root `resume.tex` stays broadly representative; application copies may reorder bullets or strengthen AI in the summary when the ad warrants it.

If putting **AI** first makes the CV overflow to three pages, keep the group order but tighten the Technical Skills block (no extra blank lines between skill groups) and rebalance bullets before removing honest content. Always re-run `scripts/check-page-fill.sh` after layout changes.

## Tailoring for a job offer

A low ATS score (about 40 percent MATCH) almost always means the agent handed off a lightly edited root resume after **one** keyword pass. That is a process failure. Tailoring is **keyword-first**, then **edit**, then **score**, then **re-edit**, up to **three ATS rounds**. Do not treat the ATS report as a post-mortem on a finished CV.

### Mandatory pipeline (do not skip)

**Step 0 — Check for a duplicate before creating a folder or tailoring documents.** Resolve the employer's canonical job URL and posting/requisition ID when available. Check the private Obsidian JobRoom `Applications index.md` and dated `Applications/` records across all months, then check `Drafts/`. Match by posting ID or canonical URL first. If those are missing, compare employer and exact role title and inspect the archived posting to resolve any ambiguity; the same title with a different posting ID can be a different requisition. If the role was already applied to, stop and point Sébastien to the dated record rather than creating or submitting another pack. If a matching draft exists, reuse it. If the records are unavailable or inconclusive, tell Sébastien before starting a new pack; do not treat an unchecked history as clear. Keep private application details out of this repository.

1. Create `applications/YYYY-MM-DD-company/` (git-ignored). **`YYYY-MM-DD` must be today's real calendar date** (run `date +%Y-%m-%d` in the shell; do not reuse a date from an older application folder, chat history, or a previous agent's path). Example: if today is 3 December 2026, use `applications/2026-12-03-kraken/`, never `2026-12-01-…` unless that was the actual day the application was started. Copy `resume.tex`, [`ats-report.tex`](./ats-report.tex), and [`cover-letter.tex`](./cover-letter.tex) into it. Copy `assets/resume-photo.jpg` as `resume-photo.jpg` in that folder and point `\resumephotopath` at it. Use the same calendar date in cover-letter and ATS report date fields.
2. Save the job description as **`job-offer.pdf`** in that folder, so the ad survives after the posting goes offline:
   - **Link:** download the page content and save it as PDF (for example, headless Chrome `--print-to-pdf`, or fetch the text and use the text method below). Keep the source URL and the download date at the top. If the page needs a login or blocks the download, ask the user to paste the text.
   - **Pasted text:** write it verbatim into `job-offer.tex` (company, job title, location, date saved, then the full ad, without rewording) and build it with `make -f ../../Makefile docker TEX=job-offer.tex CURDIR=$(pwd)`.
3. **Extract keywords before rewriting the CV** (same groups as **ATS and HR check** step 1). Aim for roughly **25 to 40** distinct keywords from the ad. A thin list (under about 15) produces a misleading score and a weakly tailored CV.
4. **Draft the application CV for those keywords** (Round 0 content): change the **title** to match the ad when honest, rewrite the **3-line summary**, reorder and reword **bullets**, and update **Technical Skills** and **Soft skills** so true ad terms appear as exact strings ATS can find. Bold a few of those terms sparingly. Apply the **leadership principles lens** below (application copies and cover letters only; leave the root `resume.tex` generic).
5. Follow any per-application instruction from the user (for example, hiding a project) without changing the root resume.
6. Add the real phone number only in the application copy. Update ongoing end dates to the current month. Name the final PDF `sebastien_barbier_resume.pdf`.
7. Build and verify (PDF, two pages, page fill, PII). Then run the **ATS and HR check** below, including the **mandatory 3-round improvement loop**. Fill in `ats-report.tex` and build **`ats-report.pdf`** in the same application folder (`make -f ../../Makefile ats-report` from that folder).
8. Write the **AIDA cover letter** after Round 1 keywords are known, so Desire can name honest gaps instead of inventing stack.
9. **Handoff gate:** do not present the application as done until `\RoundOneScore` and `\RoundTwoScore` are both filled with real scores (or Round 2 note explicitly says "attempted; no further honest gains" with what was tried). A single-pass CV plus a report that lists gaps without editing the CV is incomplete work.

### How to turn PARTIAL / MISSING into MATCH (honest only)

Use these edits between ATS rounds. Never invent tools or employers.

| Lever | What to do |
| ----- | ---------- |
| Title / footer | Align with the ad title when true (for example Senior Software Engineer, Lead Frontend). |
| Summary | Put 3 to 6 of the ad's strongest true terms in the three lines. |
| Bullets | Prefer the **ad's wording** when the fact already exists (for example "real-time streaming", "consumer-facing", "mentored"). |
| Skills | Add exact tool names that are already true in master data but missing from the skills block. |
| Soft skills | Mirror 2 to 3 chosen leadership themes with one line of proof each. |
| Domain | Surface DeFi, fintech, healthcare, and so on when the ad cares and the fact is real. |

If a keyword stays MISSING after you have searched `references/`, root `resume.tex`, and the facts table, leave it MISSING, put it under **Gaps to address in interview**, and state it in the cover letter Desire paragraph when it is a must-have in the ad.

## Leadership principles lens (tailored applications)

Use [Amazon's 16 Leadership Principles](https://www.amazon.jobs/content/en/our-workplace/leadership-principles) as an internal framing tool for **application copies** and cover letters, not for the public root resume. Read the posting and infer seniority and scope, then choose **2 to 3** principles that best match what the role emphasises (for example ownership, deliver results, and dive deep for a senior IC; hire and develop the best for a lead or manager role). In the handoff or `ats-report.tex` notes, name the chosen principles and give one short sentence on why they fit this ad.

**Evidence only:** show each principle through outcomes, decisions, and numbers from real work. Do not name Amazon or quote principle titles in the CV or cover letter unless Sébastien is applying to Amazon. Favour results over activity lists. Every claim must be backed by facts in `references/`, the candidate facts above, root `resume.tex`, or verifiable content on sebastienbarbier.com.

**Missing evidence (hard stop):** once you have chosen principles for this application, if a principle you intend to use has no backing fact in those sources, **stop tailoring**. Do not substitute a different principle without telling Sébastien, and do not invent metrics, outcomes, or examples. Ask Sébastien one **specific** question (role, timeframe, decision, or number) that would let you support that principle honestly. Continue only after he answers or asks you to drop that principle.

**Resume (application copy):** reflect the chosen principles in the About me summary, in the ordering and wording of experience bullets, and optionally in Soft skills as short working principles with one line of proof each (still evidence-backed).

**Cover letter:** weave the same principles into the **Interest** and **Desire** AIDA paragraphs, one concrete example per principle.

## ATS and HR check

Run this workflow **whenever a tailored CV is generated from a job offer** (application copy under `applications/YYYY-MM-DD-company/`). Act as an **HR and ATS expert for the Swiss labour market**. Use the job spec (and Swiss context: permit, languages, local titles, AG/GmbH employers). **Never use em or en dashes as punctuation** in the report; use commas, colons, or full stops.

This section is not optional documentation. It is the **quality loop** that raises MATCH scores. Skipping it, or filling Round 2 / Round 3 with `n/a` without attempting CV edits, is incomplete.

### 1. Extract keywords

From the job spec, list all relevant terms, grouped as needed. Do this **before** the final CV wording is locked:

- Hard skills and tools (languages, frameworks, cloud, methods)
- Domain and product context (industry, compliance, customer type)
- Seniority and role scope (lead, staff, architect, ownership)
- Soft skills and ways of working (only if stated in the ad)
- Languages and location or permit requirements

Use roughly **25 to 40** keywords. Include must-haves even when they will stay MISSING; the score must reflect the real ad, not a curated easy list.

### 2. Classify each keyword against the CV

For every extracted keyword, check the generated CV (LaTeX/PDF text) and assign **one status** (shown in the PDF with a **coloured row** and in the legend; **no emoji** in the report):

| Status | Meaning | PDF row colour |
| ------ | ------- | -------------- |
| **MATCH** | Keyword clearly present (same term or unambiguous equivalent in context) | Green background |
| **PARTIAL MATCH** | Implied by experience but not explicitly stated; ATS may miss it | Yellow background |
| **MISSING** | Important in the ad but absent or not supportable from master data | Red background |

In `ats-report.tex`, add one row per keyword using `\MatchRow{keyword}{notes}`, `\PartialRow{keyword}{notes}`, or `\MissingRow{keyword}{notes}`. The template includes a visual legend with coloured boxes.

### 3. Score and verdict

- **Match score:** percent of keywords that are **MATCH** (state numerator and denominator; optional half weight for PARTIAL MATCH, but always report MATCH-only percent as the primary score in `\RoundOneScore`, `\RoundTwoScore`, `\RoundThreeScore`).
- **ATS screening verdict:** pass / borderline / fail, with one short paragraph (parseability, exact terms, title alignment, length).
- **HR check verdict:** pass / borderline / fail, with one short paragraph (Swiss expectations, clarity, permit/nationality visible if relevant, gaps, tone).

**Score expectations:** after honest iteration, many well-matched roles land around **65 to 80 percent MATCH**. A first score near **40 percent** usually means the title, summary, bullets, and skills still read like the generic root resume. That is a signal to keep looping, not to hand off. Domain-mismatched ads can stay lower after three honest rounds; document why in the report.

### 4. Line manager view

Add a subsection **Line manager view:** what a hiring manager will skim first (title, last roles, stack proof), and **top concerns** (missing must-haves, weak proof, seniority mismatch, domain gap). Be direct and factual, not motivational.

### 5. Mandatory improvement loop (up to 3 rounds)

**Every application must run this loop.** Round 1 is the first scored CV after keyword-aware drafting. Rounds 2 and 3 exist to raise the MATCH percent by editing the CV, not by rewriting the report alone.

For **each** round:

1. Classify all keywords (step 2) and record the MATCH-only score in `\RoundOneScore`, `\RoundTwoScore`, or `\RoundThreeScore` with a short note of what changed.
2. If PARTIAL MATCH or honest MISSING rows remain, **edit the CV** using the lever table under **Tailoring for a job offer** (title, summary, bullets, skills, soft skills, domain wording). Prefer the ad's exact terms when the underlying fact is already true.
3. Rebuild the resume PDF; re-run `scripts/check-page-fill.sh` and `scripts/check-pii.sh`. Fix layout before scoring again.
4. Re-run steps 2 to 4 and write the new score into the next round macro.

**Minimum effort before handoff:**

- Complete **Round 1** and **Round 2** with real scores, or document in `\RoundTwoNote` that Round 2 edits were attempted and list what was tried with no honest gain.
- Run **Round 3** when Round 2 still has PARTIAL MATCH rows that look convertible (same fact, wrong wording), or when the MATCH-only score is still under about **60 percent** and honest levers remain.
- Setting Round 2 or Round 3 to `n/a` without an attempted CV edit is not allowed.

**Strict rule:** never add a skill, keyword, or claim that is not backed by real facts in the **master resume data** (this file’s candidate facts table, documents in `references/`, root `resume.tex`, and existing true bullets). Do not invent employers, metrics, or tools. Raising the score by fabricating stack is worse than a lower honest score.

Stop the loop when:

- No further honest gains remain (state which MISSING rows are blocked by missing master data), or
- **3 rounds** are completed.

Keywords that remain MISSING or PARTIAL MATCH after iteration go under **Gaps to address in interview** in the template (brief bullet each: what to say with evidence from real experience, without adding them to the CV as false claims). Mirror must-have gaps in the cover letter Desire paragraph.

### 6. Save `ats-report.pdf`

On every run, overwrite the application copy of **`ats-report.tex`** and rebuild **`ats-report.pdf`** (root template: [`ats-report.tex`](./ats-report.tex), `make ats-report`). The PDF must include:

- Job title, company, date of report, language of CV (header macros)
- **Legend** with green, yellow, and red boxes (MATCH, PARTIAL MATCH, MISSING)
- Keyword table with **real background colours** per row
- **Score per round** (Round 1, Round 2, Round 3) so progress is visible
- Final **ATS** and **HR** verdicts and **Line manager view**
- **Gaps to address in interview**
- Optional: keywords from the ad that were deliberately not added (with reason), in notes or gaps section
- Leadership lens names (internal) in the header or notes

Do not commit application reports; they stay under git-ignored `applications/`. The root `ats-report.tex` may keep demo placeholder content for agents to copy.

## Cover letters (AIDA)

Every generated cover letter must follow the **AIDA** structure below. Use the language of the job ad (English, German, or French). **One A4 page maximum.** Tone: sober and professional, Swiss-style precision; no sales language, clichés, or hype (for example avoid "passionate", "thrilled", or "perfect fit"). **Never use em or en dashes as punctuation** in prose; use commas, colons, or full stops. Job titles and `Shellui` rules (spelling, personal project, no "Founder") still apply. Use only facts from the resume and job ad; if a hook needs company detail you do not have, ask the user instead of inventing it.

| Step | Purpose |
| ---- | ------- |
| **Attention** | Open with a **specific, factual hook** tied to the company or role (a concrete detail from the ad, product, stack, or scope). Not a generic "I am applying for…" opener. |
| **Interest** | The **most relevant experience** for this posting: role, employer, technologies, and outcomes that match the ad. |
| **Desire** | **Concrete proof of value** Sébastien would bring this employer, using **only real facts** from the resume (scope, systems shipped, leadership, domain). |
| **Action** | A **clear, confident close** that asks for a conversation (interview or call). No pressure tactics or availability deadlines unless the user supplies them. |

### Hourglass (sand timer): broad, specific, broad

Keep AIDA as the structure. Use the hourglass to decide how far to zoom in at each step:

1. **Open wide (Attention).** Name the larger problem or goal that makes the role interesting. Ground it in a concrete detail from the posting, so the opening could not be sent unchanged to another employer.
2. **Narrow to evidence (Interest and Desire).** Use one or two relevant examples. Explain the problem, what Sébastien personally did or decided, and what that made possible. Use outcomes only when supported. Pick details that show how he works rather than repeating the CV.
3. **Widen again (Action).** Return to the goal from the opening and connect the evidence to what Sébastien could help this team do. Close with an invitation to discuss that work. Do not introduce another career example or claim a result he has not delivered.

For example, open with the need to modernise a frontend people already depend on. Narrow to the candidate's role in a specific migration and the decisions they owned. Close by connecting that experience to how the client could modernise in stages without disrupting users.

The hourglass shapes the story; it does not add sections or override the one-page A4 limit.

For each application, copy [`cover-letter.tex`](./cover-letter.tex) into the application folder (or edit the copy there), set the header fields, and replace the four AIDA body paragraphs. The root `cover-letter.tex` is the public demo; keep it on one page when rebuilt.

## Build and verify

- Build with `make` (pdflatex), or `make docker TEX=resume.tex` when pdflatex is missing (start Docker Desktop first). For an application folder: `make -f ../../Makefile docker TEX=resume.tex CURDIR=$(pwd)`.
- **Web/public PDF:** `make public` builds **`resume-public.pdf`** via [`resume-public.tex`](./resume-public.tex) (`\def\publicresumevariant{1}` then `\input{resume.tex}`). That variant drops phone, postcode, date of birth, nationality, and work permit from the header and shows only the printable email and website. Do not add GitHub or LinkedIn labels: this PDF is for print, and those words are not URLs. Application copies keep the full Swiss header.
- Render previews with `docker run --rm -v "$(pwd):/workdir" -w /workdir minidocks/poppler pdftoppm -png -r 80 resume.pdf preview`, then check them visually.
- Verify: exactly two pages, no orphaned headings, no overfull lines, `scripts/check-page-fill.sh <pdf>` passes, and `bash scripts/check-pii.sh` passes.
- Delete preview images and LaTeX aux files afterwards.

## Page fill (strict)

- **No blank at the end of any page.** The last line of page 1 and page 2 must end within 15pt (about one line, 5 mm) of the bottom margin.
- This is a hard gate: run `scripts/check-page-fill.sh <pdf>` after every build. It must print `ok` for every page. Never hand over a PDF while it reports `BLANK AT END`; keep adjusting content until it passes.
- Fill with content, never with spacing: keep the preamble's fixed spacing and do not add `\vspace`, `\vfill`, stretchable glue, or extra line spacing to pad a page.
- Balance first by moving whole roles across the `\newpage` (never split a role), then add or trim short, true bullets until each page is full.
- Use the full width too: every bullet or skill line either fits on one line or fills its second line by at least half. No last line holding only one or two words; reword until it fits.

## Privacy

- The root `resume.tex` and `resume.pdf` are public in the repo: no real phone number and no street address. `scripts/check-pii.sh` (also the pre-commit hook and CI) enforces this.
- **`resume-public.pdf`** (`make public`) is the web-safe variant: no phone, home address, date of birth, nationality, or permit. Use it on sebastienbarbier.com or anywhere you do not want Swiss personal-detail fields.
- The standard **`resume.pdf`** (and application PDFs) keep postcode and city, date of birth, nationality, and permit for Swiss recruiters; only the real phone number belongs in git-ignored application copies.
- `references/` and `applications/` are private and git-ignored; the privacy check fails if anything under them is tracked.
