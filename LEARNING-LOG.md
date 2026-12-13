# Learning Log — Shipped Apps Project

Every session appends: date, what shipped, what was learned, what's next. This is data, not bookkeeping.

---

## Entry #1 — 2026-08-11

**Shipped:** `peptide-evidence` — first live public URL of the project.
Repo: https://github.com/neeshykha/peptide-evidence · Site: https://neeshykha.github.io/peptide-evidence/
Published the evidence-brief index + 4 compound records (BPC-157, ipamorelin, PT-141, tesamorelin) with vendor references neutralized and internal `working/` files kept private.

**Decisions made this session:**
- Audited all four candidates. Sequence locked: peptide site (today) → **KB health checker as flagship** (multi-session, Vercel + serverless) → MQD calculator (audience play) → HVAC cleaner (personal slot).
- Routine: **Ship Sunday** — weekly scheduled task that picks up state from this repo and delivers the next increment.
- Idea pipeline broadened beyond support-AI: work-side = tool building, MCPs, IoT-adjacent web tools; personal side = health, gardening, peptides/functional medicine, tennis, economics, current events, home improvement, exercise, investing.

**Learned (deployment track):**
- **A repo is a publishing pipeline, not just backup.** GitHub Pages turns any repo with an `index.html` into a website: Settings → Pages → deploy from branch → main/root. Zero config, zero build step, free hosting at `<user>.github.io/<repo>/`.
- **Static-first architecture.** This site is pure HTML with inline CSS — no build, no dependencies, nothing to break. That's why deployment took one session. The KB checker will need a serverless function (browsers can't fetch cross-origin pages — CORS), which is why it goes on Vercel.
- **Public repo hygiene:** publish the polished artifact, keep working notes private; scrub vendor/personal references before anything goes recruiter-facing; the README is part of the portfolio piece — it explains the *system*, not just the files.
- Constraint discovered: the Cowork cloud sandbox's GitHub proxy is repo-scoped and can't create repos or push to unattached ones. Workaround that works end-to-end: browser automation (repo creation, uploads, Pages config) with files staged through the session outputs folder. Ship Sunday runs will use this same path until a cleaner auth route exists.

**Next increment:** Add remaining compound records in batches (39 to go — each batch is a content update that auto-deploys on commit, reinforcing the git→live pipeline). In parallel, first KB-checker session: spec the grading rubric and scaffold the Vercel project.

## Entry #2 — 2026-08-16 (summary; full entry in the unpublished hub bundle)

**Shipped (pending publish):** Portfolio hub bundle for a new `neeshykha/portfolio` repo — landing page, README, migrated state files, and `specs/kb-health-checker-spec.md`. Delivered to Aneesh with 2-minute manual publish steps; **as of 2026-08-23 the repo does not exist yet**, so the bundle is still sitting in that session's deliverables. Until it's published, scheduled runs fall back to reading state from `peptide-evidence` — which is why this summary entry exists here.

---

## Entry #3 — 2026-08-23

**Shipped:** **KB Health Checker v1** — the flagship (queue #2) is now built and deploy-ready as a pure client-side app.
Deliverables staged: `kb-health-checker/index.html` + `README.md`. Target: new repo `neeshykha/kb-health-checker` → GitHub Pages.

Paste a help-center article (HTML or plain text) → AI-readiness grade across 5 weighted categories (structure/chunkability 25%, answer clarity 25%, self-containment 20%, machine readability 15%, language quality 15%), with per-finding "why this matters for retrieval" explanations and concrete fixes. Built-in good/bad example articles demonstrate the rubric. Verified in headless Chromium: good sample grades 100/A, bad sample 45/F, zero console errors.

**Key scope decision:** v1 is *paste-mode*, which needs no serverless function — CORS only blocks *fetching other sites' pages*, not analyzing pasted content. That unblocked shipping the flagship from a scheduled run (no browser, no WebFetch, no deploys available) and turns the Vercel + serverless work into a clean v2 increment (URL mode: paste a help-center link, grade every article) instead of a prerequisite. Lesson: **when a project's hard dependency only blocks part of the value, ship the unblocked part first.**

**Career-signal note:** the README frames the tool as encoded production diagnostic knowledge ("the copilot gave a wrong answer and the root cause was the content, not the model") — Framework #1 (SME First, Then Encode) made concrete and clickable.

**Learned (environment):** scheduled Ship Sunday runs can *author and verify* (Playwright + bundled Chromium works headlessly for smoke tests) but cannot deploy or retrieve web pages. Increment types that fit scheduled runs: specs, static apps, client-side code, repo-clone work. Peptide record batches and Pages/Vercel config need attended sessions.

**Next increment:** (a) Aneesh publishes: the hub bundle (from 8-16) and kb-health-checker (from today) — ~4 minutes total; (b) next attended session: reconcile this rubric with `specs/kb-health-checker-spec.md` from the hub bundle, then start KB checker v2 (Vercel serverless URL mode) or a peptide record batch; (c) next scheduled run: MQD calculator scaffold is the best static-first candidate if v2 needs attended time.

---

## Entry #4 — 2026-09-13

**Shipped:** **MQD Runway** (queue #3) — Delta Medallion status calculator, built and deploy-ready as a pure client-side single file.
Deliverables staged: `mqd-calculator/index.html` + `README.md`. Target: new repo `neeshykha/mqd-calculator` → GitHub Pages.

Enter current MQDs, planned Delta flight spend, and Delta Amex cards (Boost + Headstart) → projected year-end MQDs on a runway meter with all four tier markers, per-tier gap analysis ("close it with $X fare or $Y Reserve spend"), and a mileage-run calculator (MQD yield, cost-per-MQD, does-it-close-the-gap verdict). Inputs persist in localStorage so it works as a season-long tracker. Verified in headless Chromium: 16/16 checks (math, rule edits, persistence, 400px viewport, zero console errors).

**Key design decision — rules as data, not code.** The queue note said this project "needs attended web access" to verify current MQD rules. The unblock: every program number (thresholds, Boost rates, Headstart) lives in an editable, dated rules panel that all calculations read from. WebSearch (titles only) confirmed 2027 thresholds unchanged from 2026, which de-risked the Sept-2026 snapshot; and if anything changes, users fix it in the UI in seconds. Same lesson-shape as KB checker v1: **re-scope the increment so the blocked dependency stops being a dependency.** A loyalty calculator that hardcodes rules dies at the next program change anyway — the constraint forced the better design.

**Environment re-check:** push from scheduled runs still 403 (tested per the 8-23 note). kb-health-checker confirmed published (repo exists, main branch). Portfolio hub repo still not created as of today — bundle from 8-16 is four weeks unpublished.

**Next increment:** (a) Aneesh publishes: mqd-calculator (~2 min) and, still pending, the hub bundle from 8-16; (b) next attended session: KB checker v2 (Vercel URL mode) or a peptide record batch; (c) next scheduled run: HVAC export cleaner (queue #5) is the static-first candidate — the cleaning rules are already encoded in the hvac-csv-cleaner skill, so it's a pure port job.

---

## Entry #5 — 2026-09-14

**Shipped:** the **Ship Sunday → Claude Code migration kit** — skill, headless run prompt, idempotent `publish.sh` (gh repo create → push → Pages API → About), first-run backlog checklist, and the MQD Runway deploy files bundled in.

**Decision (Aneesh's call):** move the whole weekly routine to Claude Code. Rationale: every cloud run ended in "files + manual upload steps" because the sandbox couldn't push or create repos; Claude Code with `gh` closes the last mile, and its full web access also unblocks the parked retrieval work (peptide batches, KB checker v2). The continuity design transfers unchanged — state files in git are environment-agnostic by construction, which is what made this migration a file-copy instead of a rewrite.

**Learned:** when an automation's environment can't reach the finish line, the fix isn't better handoff instructions — it's moving the automation to where the credentials live. Three runs of polished manual publish steps still produced a four-week-unpublished hub; one authenticated `gh repo create` beats all of it.

**Next:** first Claude Code run clears the backlog (publish mqd-calculator, hub, state files — see kit `first-run.md`), then turn off the Cowork scheduled task. Queue after that: KB checker v2 or first peptide record batch, both now unblocked in any run.

---

## Entry #6 — 2026-09-14 (first Claude Code run)

**Shipped:** two new live URLs and a new home for state.
- **MQD Runway:** https://neeshykha.github.io/mqd-calculator/ (repo `neeshykha/mqd-calculator`, About set, 200 in 30 s).
- **Portfolio hub:** https://neeshykha.github.io/portfolio/, rebuilt from scratch since the 8-16 bundle never turned up locally. It links 11 projects in three sections, not just the three Ship Sunday tools, because the other public repos are the stronger recruiter evidence and a hub that skips them undersells the account. kb-health-checker gets the "Start here" slot.
- **State moved** to `neeshykha/portfolio`; peptide-evidence keeps pointer stubs.

**Learned:** the kit had never run on the machine that would own it, and it showed. Three bugs surfaced in the first few minutes, none of which a sandbox without push access could have hit: `publish.sh` pushed over HTTPS with no credential helper configured, `git init -b` doesn't exist in git 2.9.0, and the skill called `bin/publish.sh` by a relative path. The second one failed after `gh repo create`, leaving an empty public repo; because the script was idempotent, the fix was one line and a re-run. That's the practical case for idempotent deploy scripts: a partial failure turns into a retry instead of a cleanup. Also caught before publishing: MQD Runway printed "-0 MQD" on an exact tier tie, because negating zero in JS gives -0.

**Environment:** runs live on Aneesh's Mac, not the worker node (the worker's reaper kills headless sessions at 900 s, and it's the work machine). SSH remotes, git 2.9.0 quirks, and kit paths are recorded in PROJECT-STATE.md.

**Next:** (a) Aneesh turns off the Cowork "Ship Sunday" scheduled task; (b) next run: KB checker v2 (URL mode) or the first peptide record batch, both unblocked; (c) optional: post MQD Runway to r/delta or FlyerTalk, Aneesh's call.

---

## Entry #7 — 2026-09-20 (scheduled run)

**Shipped:** **scheduled-agent-detector** is live — https://neeshykha.github.io/scheduled-agent-detector/ (repo `neeshykha/scheduled-agent-detector`, Pages on, About set, 200 on the first verify attempt). It was Friday's build sitting as a public repo with no page and no hub card, which is exactly the "waiting to ship" shape the finishing lane exists for. A nightly detector that judges each scheduled agent by whether its expected artifact moved, never by the run's own report, with a named failure signature on every miss and an explicit list of what it can't vouch for. Hub card added in the "Deploy AI, then measure whether it worked" section, second slot behind deflection-audit.

**Also closed a backlog nobody had noticed:** three repos with hub cards — kb-health-checker, mqd-calculator, and peptide-evidence — had no entry in `portfolio_projects.md`, including the flagship that holds the "Start here" badge on the hub. All three written from their own READMEs and pushed (`b9caa60`). The hub and the citation file had been drifting apart since the hub was rebuilt on 9-14, because that rebuild added cards for repos the Friday routine had never touched. Worth a standing check: the hub is the superset, so anything it links needs a citation entry, not the other way around.

**Learned:** `enable_pages.sh` assumed main/root, and this build serves from `docs/index.html`. Enabling main/root would have "worked" — the page would answer at `/docs/` — and quietly broken the URL the repo's own README advertises. Pages takes `/docs` as a source path, which puts the page back at the bare repo URL. The script now takes an optional source-path argument defaulting to `/`, so the next docs-rooted build is one flag instead of a hand-built API call. Small thing, but it's the same failure shape the detector itself is about: the run would have ended green with a live 200, and the link in the README would have been dead.

**Next:** HVAC export cleaner (queue #4, unattended OK) is the next static-first build if no Friday repo is waiting. KB checker v2 still needs an attended session for the Vercel setup, and peptide record batches still need attended write access to `~/Documents/ShipSunday/`.

---

## Entry #8 — 2026-09-27 (scheduled run)

**Shipped:** **hvac-export-cleaner** is live at https://neeshykha.github.io/hvac-export-cleaner/ (repo `neeshykha/hvac-export-cleaner`, `b707ae2`, 200 on verify attempt 5; `cleaner.js` and both sample CSVs also return 200, so the sample button works on Pages). No Friday build was waiting: all 12 public portfolio repos already had hub cards, so this was queue #4. Drop in a thermostat telemetry export and get either the setpoint events (80 of 6,491 rows in the synthetic July sample) or a merged, forward-filled, month-by-month timeline. Everything is client-side. Hub card is in Support operations tools, and the citation entry is in `portfolio_projects.md` (`266bc9c`). The citation backfill check is clean: every hub card has an entry.

**Assumptions made unattended:**
- The skill's bundled `clean_hvac_csv.py` wasn't on disk, so I ported from SKILL.md, which spells out every rule and edge case.
- Timeline dedupe drops exact duplicate rows instead of every repeated timestamp. The skill says "drop duplicate timestamps keeping the last," and that would also throw away a real temperature ping that shares a second with a state change. On month-edge overlaps both rules give the same answer.
- CSV downloads only. The skill's styled .xlsx variant would have needed a spreadsheet library, and a static, no-dependency page seemed the better portfolio piece.
- Card went in Support operations tools, not Outside work, even though the queue called this the personal slot. The tool is IoT-support knowledge, and that's what the card is evidence of.

**Learned:** the rules were the easy part to port. The work went into sample data that exercises them. Real exports can't be published, and a random-noise CSV wouldn't contain a single heat-cool row, blank mode, or month-edge overlap, so the demo would've looked fine while testing nothing. The generator runs one continuous toy thermal model and cuts two overlapping "monthly" files from it, so the overlap rows are byte-identical the way real ones are, and each quirk is there on purpose. The tests then run against those same files. Also: with no browser in a scheduled run, compiling the inline script with Node's `vm` module and checking every `$('id')` against the markup covers most of what a quick look in a browser would have caught.

**Same-day v2 (attended, Aneesh's call):** he asked whether he had real exports to test with. Four were in `~/Downloads/Property Data/HVAC/`, and a local-only dry run (nothing published) found two problems the synthetic data couldn't. First, most setpoint rows carry no mode, because `tm` is its own sparse ping: 108 of 125 in one file. The skill called blank modes occasional. Second, two exports of the same hub covered the same days but were six hours apart in time zone, so a merge would have recorded every event twice with no warning. v2 (`f5dcd83`, 28 tests) resolves the mode from the row, then a tm ping within 10 s after, then the last tm before; blank modes went to zero across all four files. It also flags zone offsets by matching whole rows under half-hour shifts. Bare timestamps were the first attempt, and they failed on the synthetic data because a regular ping schedule lines timestamps up at any shift. It caught the real pair at exactly 6 h, with all 1,328 overlapping rows matching, and no false positives across hubs. **Lesson:** synthetic data only tests the quirks you already knew to plant. Before a tool built from real-world rules ships, run it locally on real inputs, even ones that can't be published. The hvac-csv-cleaner skill has the same two blind spots and hasn't been changed.

**Next:** the queue has run dry for unattended work. With #4 shipped, #5 and the peptide batches are attended only, so I added #6 (MQD Runway "Elevate Your Status" toggle, unattended OK) as a proposal for Aneesh to approve or veto. If Friday builds something, it ships first as usual.

---

## Entry #9 — 2026-10-04 (scheduled run)

**Shipped:** nothing new. No Friday build was waiting: all 13 public portfolio repos already have hub cards, and the two repos pushed this week (sf-caseops-mcp and claude-resume-pipeline, both Oct 3) were updates to projects that are already on the hub. The citation check is clean too: every hub card has a `##` entry in `portfolio_projects.md`. The hub still returns 200 after this push.

**Assumption made unattended:** queue #6 (the MQD Runway "Elevate Your Status" toggle) is marked unattended OK but also "needs Aneesh's yes," and nothing in the state files records one. I read that as not approved and left it alone. Building a proposal he hasn't answered would turn "veto it or replace it" into a decision made for him.

**Learned:** an item that's unattended OK and waiting on approval is, to a scheduled run, the same as attended only. The queue had one row a run could take and it was gated, so this run had nothing to do. The fix is on the queue side: either the yes gets recorded in PROJECT-STATE.md, or the queue holds an unattended item that doesn't need one.

**Next:** Aneesh's call on #6 (yes, veto, or a replacement). Until then, scheduled runs ship only what Friday builds. KB checker v2 and the peptide batches still need an attended session.

---

## Entry #10 — 2026-10-11 (scheduled run)

**Shipped:** **agent-access-register** is live at https://neeshykha.github.io/agent-access-register/ (repo `neeshykha/agent-access-register`, Pages on main / `/docs`, homepage set, 200 on verify attempt 4). It was the one public portfolio repo with no hub card: an on-demand register of what each scheduled agent can read, write, send, and reach, diffed against a twelve-rule acceptable-use policy. The demo page is a synthetic fleet. Hub card added in "Deploy AI, then measure whether it worked," between scheduled-agent-detector and skill-regression-harness, because the README calls the three a set. Its citation entry was already in `portfolio_projects.md`, so nothing was committed to resume_project, and the backfill check is clean: all 14 hub cards have an entry.

**Assumptions made unattended:**
- The repo went public on Monday 2026-10-05 from a weekday session, not a Friday build. I treated it the same way: public, no hub card, so it's waiting.
- Pages source is `/docs`, since the only page is `docs/index.html` and the README links the bare repo URL.
- With no browser, the pre-publish check was a read of the page source: one self-contained file, no external scripts or stylesheets, closes cleanly, and a grep for company and personal strings came back empty.
- The existing citation entry's URL line doesn't carry a "live at" link. I left it alone, since the entry isn't missing and scheduled-agent-detector's line has the same shape.
- Queue #6 still has no yes recorded, so it stayed untouched.

**Learned:** the README had been advertising a demo link that returned 404 for six days. The repo was public, the citation entry was written, and cover letters could already point at it, but nobody had turned Pages on. Last Sunday's run couldn't have caught it, because the repo went public the day after. The finishing lane's check is "public repo, no hub card," and that worked here whatever day the push happened. The sharper version is to also ask whether a README promises a `github.io` URL that isn't answering yet, which is now a line in PROJECT-STATE's environment facts.

**Next:** unchanged. Aneesh's call on #6, or a replacement unattended item. KB checker v2 and the peptide batches still need an attended session.

---

## Entry #11 — 2026-10-18 (scheduled run)

**Shipped:** nothing new. All 15 public portfolio repos already have hub cards, and all 15 cards have a `##` entry in `portfolio_projects.md`, so the backfill check is clean and nothing was committed to resume_project. The two repos pushed this week, sf-caseops-mcp (Oct 17) and claude-resume-pipeline (Oct 16), are updates to projects already on the hub. Neither README links a `github.io` URL, so there's no dead demo link to catch. The hub still returns 200 after this push.

**Assumption made unattended:** queue #6 was vetoed by Aneesh on 2026-10-16 and no replacement was named, and #5 and the peptide batches are attended only. So there was nothing this run was allowed to build. I didn't invent a new queue item, since the 10-04 entry already showed that a proposal sitting unanswered gets a scheduled run nowhere.

**Learned:** two of the last three Sundays shipped nothing, and both times the cause was the queue, not the environment. The finishing lane works when Friday or a weekday session leaves a repo public without a card. When nothing is left that way, the run has no move. That's fine as long as it's a known state and not a silent one.

**Next:** Aneesh names an unattended item for the queue, or accepts that unattended Sundays ship only waiting repos. KB checker v2 and the peptide batches still need an attended session.

---

## Entry #12 — 2026-10-25 (scheduled run)

**Shipped:** **bench-forecast** is live at https://neeshykha.github.io/bench-forecast/results/report.html (repo `neeshykha/bench-forecast`, Pages on main / root, 200 on verify attempt 4). It went public 2026-10-19 with a citation entry already in `portfolio_projects.md` but no Pages site and no hub card. It's a rolling 26-week capacity forecast for a professional services team: bench by engineer, skill-mix gaps, and the date each req has to open once hiring and ramp are counted. Hub card is in Support operations tools, after hvac-export-cleaner. agent-ops-bench and claude-triage-simulator were pushed Oct 23 but already had cards. Backfill check is clean: all 16 hub cards (hub included) have a `##` entry, so nothing was committed to resume_project.

**Assumptions made unattended:**
- The repo has no root `index.html`; the page is `results/report.html`, the same shape as deflection-audit. So Pages serves from root and I set the About homepage to the report URL *before* running `enable_pages.sh`, since the script would otherwise set the bare repo URL, which 404s.
- Card went in Support operations tools, not the measurement section: it's capacity planning, operational knowledge rather than an AI evaluation.
- Pre-publish check was a source read: one self-contained file, inline SVG favicon only, closes cleanly, and a grep for company, personal, and path strings came back empty.
- The README still says to download the report because "GitHub won't render it." That's now out of date, since Pages renders it, but it's Friday's README, so I left it for an attended edit.
- The citation entry links the repo, not the live report. Left alone, same as agent-access-register's.

**Learned:** `enable_pages.sh` assumes a waiting repo serves from its root or `/docs`. A report-path repo needs the homepage set first, or the About link the script writes is a 404. That's a third shape after root and `/docs`, and the script could take a homepage argument for it. Noted in PROJECT-STATE's environment facts for now.

**Next:** unchanged queue. Aneesh names an unattended item, or unattended Sundays keep shipping only waiting repos. Small attended fix: drop the "download it" line from bench-forecast's README now that the report is live.

---

## Entry #13 — 2026-11-01 (scheduled run)

**Shipped:** nothing new. All 16 public portfolio repos (hub included) already have hub cards, and all 16 have a `##` entry in `portfolio_projects.md`, so the backfill check is clean and nothing was committed to resume_project. The only repo pushed this week, claude-resume-pipeline (Oct 30), is an update to a project already on the hub, and its README links no `github.io` URL. The hub still returns 200 after this push.

**Assumption made unattended:** with #6 vetoed and #5 and the peptide batches attended only, there's still no queue item a scheduled run can take. I didn't invent one, same call as 10-18.

**Learned:** nothing new about the environment. This is the third Sunday in five with nothing to ship, and every time the cause has been the queue. The finishing lane catches repos left public without a card, and nothing was left that way this week.

**Next:** unchanged. Aneesh names an unattended item, or accepts that unattended Sundays ship only waiting repos. Still open from 10-25: the stale "download it" line in bench-forecast's README (attended).

---

## Entry #14 — 2026-11-03 (attended run)

**Shipped:** **triage-bench** is public at https://github.com/neeshykha/triage-bench (200, one commit, the README's demo GIF loads from raw.githubusercontent). It's the sequel to agent-ops-bench: a Tier 1 triage agent, a challenger that sees the decision but never the reasoning, rules that only raise urgency, one revision, then Human-Review, with a gold-set eval of six configurations. Hub card added after agent-ops-bench; citation entry pushed to resume_project (`portfolio: add triage-bench`).

**Deviations from the usual run:**
- Didn't use `publish.sh`. It always enables Pages and sets a github.io homepage, and this is a code repo like its three siblings, none of which has Pages. Created the repo with `gh repo create`, pushed over SSH from `deploy/triage-bench`, and left the homepage empty.
- Published squashed history on purpose: the build repo's local log had a removed detail in older commits, so the deploy folder came from `git archive HEAD` into a fresh repo.
- `portfolio_projects.md` already had two uncommitted edits from another session (live URLs on agent-access-register and scheduled-agent-detector). I staged only the new entry with `git apply --cached` and left those edits uncommitted, as they were.

**Learned:** `publish.sh` assumes every portfolio piece is a page. Code-only repos need a path that skips Pages; for now that's the three manual commands above. A `--no-pages` flag on the script would make it one step.

**Next:** unchanged queue. Aneesh names an unattended item, or unattended Sundays keep shipping only waiting repos. Still open: the stale "download it" line in bench-forecast's README (attended), and the two uncommitted live-URL edits in `portfolio_projects.md`, which their owner should commit.

---

## Entry #15 — 2026-11-08 (scheduled run)

**Shipped:** **vendor-agent-uat-kit** is live at https://neeshykha.github.io/vendor-agent-uat-kit/ (200 on verify attempt 4; `batch-1.html` also 200). It went public 2026-11-05 with no Pages site, no hub card, and no citation entry. It acceptance-tests a vendor's AI support agent before go-live: it grades what the agent did against what it said and what the rules expected, and sends rule conflicts and gaps to the rules owner rather than the vendor. Hub card sits after deflection-audit in the measurement section. Citation entry is committed in resume_project (`c156557`, `portfolio: add vendor-agent-uat-kit`), not yet pushed (see below). The hub still returns 200 after this push.

**Assumptions made unattended:**
- The demo page is `docs/index.html`, so Pages serves from `main` / `/docs`, matching the README's links (`docs/index.html`, `docs/batch-1.html`).
- Pre-publish check was a source read of `docs/index.html`. The page closes cleanly, loads no external scripts, uses an inline emoji favicon, and a grep for company, vendor, personal, path, and email strings came back empty.
- Card placement: measurement section, next to deflection-audit, because the two bracket a launch.
- The citation entry's claims come only from the README, including its caveat that the kit checks behavior, not answer quality.
- `portfolio_projects.md` still had another session's two uncommitted live-URL edits. I staged only the new entry with `git apply --cached` and left those edits as they were.

**Push blocked:** `git push` in resume_project needed approval from the destructive-gate hook, which has prompted on pushes outside ~/ship-sunday since 2026-10-19. This is the first scheduled run since then with a citation entry to push. The commit sits on local `main`, and that repo's daily run pushes `main`. I didn't treat this as a run failure, because the live URL is verified and the portfolio push isn't affected. No alert sent.

**Baseline for the planned outcomes** (filled in, not graded, per the plan):
1. New live pieces: 3 new cards in the last 5 scheduled runs (Oct 11, Oct 25, Nov 8), plus triage-bench from the attended Nov 3 run.
2. No empty Sundays: 3 of the last 5 scheduled runs. All 3 were waiting repos; the queue held no "unattended OK" item on any of them.
3. Hub hygiene: clean. 17 project cards plus the hub, 28 links all 200, and every card has an entry.

**Learned:** two things. First, the skill says to commit and push resume_project, but a global hook now blocks that push in unattended runs, so the step can't fully land on a Sunday. It's harmless today only because another routine pushes the same branch. Second, outcome 2 depends on Friday leaving a repo behind. On the five Sundays in this baseline, the queue alone would have produced zero non-empty runs. Hitting 13 of 13 needs an "unattended OK" queue item, or Friday has to ship weekly. Added `bin/check_hub_links.sh` so outcome 3 is one command.

**Next:** grading starts 2026-11-15 (run 1 of 13). Aneesh: add an "unattended OK" item to the queue, since outcome 2 can't hold without one. Then decide whether the scheduled run should push resume_project (an allow rule for that one repo) or keep relying on the daily run. Still open: bench-forecast's stale README line (attended) and the other session's two uncommitted URL edits.

---

## Entry #16 — 2026-11-15 (scheduled run)

**Shipped:** nothing new. All 18 public portfolio repos (hub included) have hub cards, and every card has a `##` entry in `portfolio_projects.md`. The two repos pushed this week, claude-resume-pipeline and skill-regression-harness (both Nov 15), are updates to projects already on the hub. `bin/check_hub_links.sh`: 28 links, all 200. Nothing was committed to resume_project.

**Assumption made unattended:** the queue still has no "unattended OK" item (#5 and peptide batches are attended only, #6 is vetoed), so I didn't invent one. Same call as 10-18 and 11-01. A run that ships nothing isn't a failure under the skill, so no alert went out.

**Closed from last week:** vendor-agent-uat-kit's citation entry (`c156557`) is on `origin/main`, pushed by resume_project's own run as expected. The other session's two live-URL edits went out in `6eee1df`, so that open item is done.

**Graded against plan (run 1 of 13):**
1. New live pieces: 0 this week, 0 of 6 so far. On track (pace floor after 1 run is 0).
2. No empty Sundays: missed. No waiting repo and no "unattended OK" queue item. 0 of 1 so far, so this outcome can no longer hit 13 of 13. Behind: the queue has had no unattended item since #6 was vetoed on 10-16.
3. Hub hygiene: clean. 1 of 1 so far. On track.

**Learned:** the Nov 8 baseline called this. Outcome 2 can't recover inside this window, since one miss already rules out 13 of 13. What it can still show is how many of the remaining 12 runs aren't empty, and that depends entirely on an unattended queue item or a Friday repo.

**Next:** Aneesh: add an "unattended OK" queue item, and decide whether outcome 2's target stands now that it's already missed. Still open: bench-forecast's stale "download it" README line (attended), and whether the scheduled run should get a push rule for resume_project.

---

## Entry #17 — 2026-11-22 (scheduled run)

**Shipped:** nothing new. All 18 public portfolio repos (hub included) have hub cards, and every card has a `##` entry in `portfolio_projects.md`. Three repos were pushed this week, all already on the hub: the portfolio hub itself (Nov 20, attended: a who-I-am top block, a LinkedIn link, and og preview tags), claude-resume-pipeline (Nov 20), and vendor-agent-uat-kit (Nov 19, a README trim). Neither project README links a `github.io` URL that isn't answering. `bin/check_hub_links.sh`: 30 links, all 200. Nothing was committed to resume_project.

**Assumption made unattended:** the queue still has no "unattended OK" item (#5 and the peptide batches are attended only, #6 is vetoed), so I didn't invent one. Same call as the last four empty runs. A run that ships nothing isn't a failure under the skill, so no alert went out.

**Graded against plan (run 2 of 13):**
1. New live pieces: 0 this week, 0 of 6 so far. On track (pace floor after 2 runs is 0). Behind next week unless run 3 ships one: the floor after 3 runs is 1.
2. No empty Sundays: missed again. No waiting repo and no "unattended OK" queue item. 0 of 2 so far. Behind, for the same reason as run 1.
3. Hub hygiene: clean. 2 of 2 so far. On track.

**Learned:** outcome 1 is about to turn too. Its floor goes from 0 to 1 after run 3 (Nov 29), and with no unattended queue item, only a Friday build can keep it on track. Both outcomes now hang on the same missing input.

**Next:** Aneesh: add an "unattended OK" queue item before Nov 29, or outcome 1 goes behind alongside outcome 2. Still open: bench-forecast's stale "download it" README line (attended), and whether the scheduled run should get a push rule for resume_project.

---

## Entry #18 — 2026-11-29 (scheduled run)

**Shipped:** nothing new. All 18 public portfolio repos (hub included) have hub cards, and every card has a `##` entry in `portfolio_projects.md`. Two repos were pushed this week, both already on the hub: claude-resume-pipeline (Nov 26) and skill-regression-harness (Nov 25). Neither README links a `github.io` URL. `bin/check_hub_links.sh`: 30 links, all 200. Nothing was committed to resume_project.

**Assumption made unattended:** the queue still has no "unattended OK" item (#5 and the peptide batches are attended only, #6 is vetoed), so I didn't invent one. Same call as the last five empty runs. A run that ships nothing isn't a failure under the skill, so no alert went out.

**Graded against plan (run 3 of 13):**
1. New live pieces: 0 this week, 0 of 6 so far. Behind: the pace floor after 3 runs is 1. Nothing could ship, since there was no waiting repo and no unattended queue item. The floor stays 1 through run 4 and goes to 2 after run 5 (Dec 13).
2. No empty Sundays: missed again. 0 of 3 so far. Behind, same reason as runs 1 and 2.
3. Hub hygiene: clean. 3 of 3 so far. On track.

**Learned:** nothing new about the environment. The Nov 22 entry's call held: with no unattended queue item and no Friday build, outcome 1 went behind on schedule. Two of three outcomes are now behind for the same single missing input.

**Next:** Aneesh: add an "unattended OK" queue item, or one Friday build has to land before Dec 13 to keep outcome 1 within one of its floor. Still open: bench-forecast's stale "download it" README line (attended), and whether the scheduled run should get a push rule for resume_project.

---

## Entry #19 — 2026-12-06 (scheduled run)

**Shipped:** nothing new. All 18 public portfolio repos (hub included) have hub cards, and every card has a `##` entry in `portfolio_projects.md`. Three repos were pushed this week: aneeshkhan.com (Dec 4, new), the portfolio hub (Dec 4, attended: the top shrunk to a pointer at aneeshkhan.com, `391e12d`), and claude-resume-pipeline (Dec 3, already on the hub). `bin/check_hub_links.sh`: 30 links, all 200. Nothing was committed to resume_project.

**Assumptions made unattended:** aneeshkhan.com is a new public repo with no tool card, but I didn't treat it as a waiting repo. It's the personal site the hub's top already links (settled decision, 2026-12-04), it was published in an attended session, and scheduled runs never edit the hub's top. So it gets no tool card and no `portfolio_projects.md` entry from this run. The queue still has no "unattended OK" item (#5 and the peptide batches are attended only, #6 is vetoed), so I didn't invent one. A run that ships nothing isn't a failure under the skill, so no alert went out.

**Graded against plan (run 4 of 13):**
1. New live pieces: 0 this week, 0 of 6 so far. Behind: the pace floor after 4 runs is 1. No waiting repo and no unattended queue item. The floor goes to 2 after run 5 (Dec 13).
2. No empty Sundays: missed again. 0 of 4 so far. Behind, same reason as runs 1 to 3.
3. Hub hygiene: clean. 4 of 4 so far. On track.

**Learned:** a new public repo isn't always a waiting one. aneeshkhan.com is the first repo since the Nov 8 baseline that fails the "public with no hub card" test on purpose, because the hub points at it from the top rather than from a tool card. Recorded in PROJECT-STATE so later runs skip it without re-deciding.

**Next:** Aneesh: add an "unattended OK" queue item, or outcome 1 falls two behind its floor after Dec 13. Still open: bench-forecast's stale "download it" README line (attended), and whether the scheduled run should get a push rule for resume_project.

---

## Entry #20 — 2026-12-13 (scheduled run)

**Shipped:** nothing new. All 18 public portfolio repos (hub included) have hub cards, aneeshkhan.com is skipped per the settled decision, and every card has a `##` entry in `portfolio_projects.md`. One repo was pushed this week, claude-resume-pipeline (Dec 10), already on the hub; its README links no `github.io` URL. `bin/check_hub_links.sh`: 30 links, all 200. Nothing was committed to resume_project.

**Assumption made unattended:** the queue still has no "unattended OK" item (#5 and the peptide batches are attended only, #6 is vetoed), so I didn't invent one. Same call as the last seven empty runs. A run that ships nothing isn't a failure under the skill, so no alert went out; the hub itself is the run's verified live URL.

**Graded against plan (run 5 of 13):**
1. New live pieces: 0 this week, 0 of 6 so far. Behind: the pace floor after 5 runs is 2, so this is now two under. No waiting repo and no unattended queue item. The floor goes to 3 after run 7 (Dec 27).
2. No empty Sundays: missed again. 0 of 5 so far. Behind, same reason as runs 1 to 4.
3. Hub hygiene: clean. 5 of 5 so far. On track.

**Learned:** nothing new about the environment. The plan is now short six pieces with eight runs left, so at one piece a run, six of the remaining eight Sundays have to ship. That needs a steady source, not a single item.

**Next:** Aneesh: add a few "unattended OK" queue items (one won't close a gap of six in eight runs), or point Friday at shipping weekly. Still open: bench-forecast's stale "download it" README line (attended), and whether the scheduled run should get a push rule for resume_project.
