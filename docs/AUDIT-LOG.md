# Site Audit Log

Living log of audits and live fixes. Each entry includes a **revert tip** so major route
disturbances can be undone quickly.

## Baseline

| Field | Value |
| --- | --- |
| Started | 2026-07-23 |
| Pre-audit HEAD | `f94d2f9` (Softens 3D bevel texture) |
| Git tag (create after first commit) | `audit-baseline-2026-07-23` |
| Safe revert | `git checkout audit-baseline-2026-07-23 -- docs/` or restore listed files from that tag |

**Do not delete this file** while continuous auditing is active.

---

## How to revert

1. Identify the entry that caused the issue (file list below).
2. Restore those files from the baseline tag or from the previous good commit:
   ```bash
   git checkout audit-baseline-2026-07-23 -- docs/index.html docs/site.js
   ```
3. Or restore the entire docs folder:
   ```bash
   git checkout audit-baseline-2026-07-23 -- docs/
   ```
4. Re-run `python scripts/audit_routes.py` to confirm primary routes are healthy.

Primary routes that must stay healthy: `index.html`, `start-here.html`, `courses.html`,
`help.html`, `python-course.html`, `csharp-course.html`, `ai-course.html`,
`course-viewer.html`, `quiz-viewer.html`, `certificate.html`, `tracks.html` (redirect).

---

## Entries

### 2026-07-23 — Audit Round 1 (research + engagement foundation)

**Research sources**
- OCR GCSE Computer Science J277 (esp. Component 02: algorithms, programming fundamentals, robust programs, Boolean logic, languages/IDEs)
- AQA GCSE Computer Science 8525 (algorithms, programming, data representation, networks, cyber security)
- Pearson Edexcel GCSE Computer Science 1CP2 (principles + on-screen computational thinking)
- NCCE / Teach Computing Curriculum (10-strand taxonomy; 12 pedagogical principles)
- BCS, The Chartered Institute for IT (Computing Quality Framework / chartered teaching standards via NCCE consortium)

**Findings**
1. Homepage has interactive widgets but no “resume learning” path for returning learners (progress exists in localStorage but is invisible on Home).
2. Nav has no active-state feedback; Certificate and Standards are discoverability gaps.
3. Help page is thin vs beginner friction (ZIP, Module 1, quizzes, progress reset).
4. Beginner modules cover programming fundamentals well; explicit mapping to exam-board topics (algorithms design, Boolean logic framing, robust programs / validation) was not surfaced to learners.
5. No automated route integrity check for the static site.

**Changes**
- Added `docs/site.js` — shared resume CTA, active nav, last-lesson memory.
- Added `docs/standards.html` — public curriculum alignment (OCR/AQA/Edexcel/NCCE/BCS).
- Added `docs/STANDARDS-ALIGNMENT.md` — internal mapping + gap plan.
- Added `scripts/audit_routes.py` — route/file integrity checker.
- Wired resume banner + site.js into key pages; expanded Help; linked Standards from Courses/nav.
- Course viewer records last viewed lesson for resume.
- CSS: resume bar, active nav, FAQ, standards chips (`styles.css?v=audit1`).

**Files touched**
- `docs/site.js` (new)
- `docs/standards.html` (new)
- `docs/STANDARDS-ALIGNMENT.md` (new)
- `docs/AUDIT-LOG.md` (this file)
- `docs/styles.css`
- `docs/index.html`
- `docs/courses.html`
- `docs/start-here.html`
- `docs/help.html`
- `docs/python-course.html`
- `docs/csharp-course.html`
- `docs/ai-course.html`
- `docs/course-viewer.html`
- `docs/quiz-viewer.html`
- `docs/certificate.html`
- `scripts/audit_routes.py` (new)

**Revert tip:** restore listed files from `audit-baseline-2026-07-23` or `f94d2f9`.

**Route risk:** Low — additive pages/scripts; existing hrefs preserved; `tracks.html` redirect unchanged.

---

### 2026-07-23 — Audit Round 2 (nav consistency + algorithm habit)

**Findings**
1. Advanced course pages lacked Standards nav link (discoverability gap).
2. Boolean logic was taught but not named in exam-board language on C# Module 3.
3. Algorithm “design before code” habit (OCR/AQA expectation) was implicit only.

**Changes**
- Added Standards link + cache-bust on all `*-advanced-course.html` pages (fixed a brief bad newline during batch edit — verified clean).
- Python Module 3: pseudocode “Design before you code” block.
- C# Module 3: Boolean logic framing.
- Playground toolbar wraps challenge chips cleanly on small screens.

**Files touched**
- `docs/*-advanced-course.html` (9 files)
- `python-beginner-workbook/module-03-control-flow/README.md`
- `csharp-beginner-workbook/module-03-control-flow/README.md`
- `docs/styles.css`

**Revert tip:** `git checkout audit-baseline-2026-07-23 -- docs/` then re-apply Round 1 only if needed; or restore the listed files from HEAD~n after commit.

**Route risk:** Low after nav fix verification. Run `python scripts/audit_routes.py`.

---

### 2026-07-23 — Audit Round 3 (playground + continuous loop)

**Changes**
- Homepage playground: Ctrl/Cmd+Enter runs code (faster practice loop).
- Armed continuous audit loop every 15 minutes (sentinel `AGENT_LOOP_TICK_siteaudit`).
- Baseline tag: `audit-baseline-2026-07-23` → commit `f94d2f9`.

**Revert tip:** restore `docs/index.html` from baseline if playground JS misbehaves; kill loop PID if continuous auditing should stop.

**Route risk:** None — additive keydown handler only.

---

### 2026-07-23 — Rebase onto remote main (accounts / support / promo)

**Context**
Remote main had advanced (accounts API, Support, shared `site.js` header, promo assets). Rebase conflicts resolved by keeping remote site shell and merging audit features into it.

**Merged into remote architecture**
- `Standards` nav link in shared `NAV_LINKS`
- Resume banner + last-lesson memory + playground challenge chips in `docs/site.js`
- `docs/standards.html` updated to `data-pf-header` / `config.js` pattern
- Module 3 Boolean / algorithm framing retained
- Route auditor updated for Support + Account pages

**Revert tip:** `git checkout audit-baseline-2026-07-23 -- docs/` only restores pre-accounts docs; prefer reverting this commit SHA after push if needed.

---

### 2026-07-23 — Audit heartbeat (loop failure diagnosis)

**Why the loop “didn’t run”**
- Background shell PID for the 15m loop exited after ~78s (`exit_code: unknown`) — killed/aborted before `Start-Sleep 900` finished.
- First `AGENT_LOOP_TICK_siteaudit` only emits *after* that sleep, so no wake ever reached the agent.

**This check**
- `python scripts/audit_routes.py` → 0 errors / 0 warnings (24 HTML pages).
- Working tree clean on `main` tracking `origin/main`.

**Action**
- Restart continuous loop at **5 minutes** so ticks are more likely to survive session churn; first audit already done this turn.

---

### 2026-07-23 — Audit tick (5m loop #1)

**Routes:** `audit_routes.py` → 0 errors / 0 warnings.

**Gap:** Help page had no in-body link to Standards (nav only).

**Fix:** Added Help card “Is this an official OCR / AQA / Edexcel course?” → `standards.html`; added `#pf-resume-host` on Help for resume CTA.

**Files:** `docs/help.html`, `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/help.html` from `0a710a2` (or prior commit on main).

**Route risk:** Low — additive copy/link only.

---

### 2026-07-23 — Manual audit run

**Routes:** `audit_routes.py` → 0 errors / 0 warnings (24 pages). Loop still alive (5m cadence).

**Gaps**
1. Courses + Start Here lacked `#pf-resume-host` (resume CTA never appeared there).
2. No in-body Standards links on those entry pages (nav only).

**Fixes**
- Added resume host + Standards note/CTA on `courses.html` and `start-here.html`.
- Prior Help Standards FAQ retained (uncommitted with this batch).

**Files:** `docs/courses.html`, `docs/start-here.html`, `docs/help.html`, `docs/AUDIT-LOG.md`

**Revert tip:** restore those three HTML files from `0a710a2`.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #2)

**Routes:** 0 errors / 0 warnings.

**Gap:** Beginner course pages + certificate lacked `#pf-resume-host`.

**Fix:** Added resume host to `python-course.html`, `csharp-course.html`, `ai-course.html`, `certificate.html`.

**Revert tip:** restore those files from `0a710a2`.

**Route risk:** Low.

---

### 2026-07-23 — Manual audit run #2

**Routes:** 0 errors / 0 warnings.

**Gaps**
1. Quiz viewer did not record last quiz; lesson/quiz/support/account lacked resume hosts.
2. Homepage had no Standards body CTA.

**Fixes**
- `quiz-viewer.html`: `#pf-resume-host` + `PF.setLastQuiz` on load
- Resume hosts: `course-viewer.html`, `support.html`, `account.html`
- Homepage Standards section → `standards.html`

**Revert tip:** restore listed files from `0a710a2` / prior good SHA.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #3)

**Routes:** 0 errors / 0 warnings.

**Gap:** All 9 advanced course pages + `promo.html` lacked `#pf-resume-host`.

**Fix:** Added resume host under `<main>` on those 10 pages.

**Revert tip:** restore `docs/*-advanced-course.html` and `docs/promo.html` from `0a710a2`.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #4)

**Routes:** 0 errors / 0 warnings.

**Gaps**
1. `setLastQuiz` stored data but resume banner never offered quiz resume.
2. Module 4 Functions lacked exam-board “design before code” / subroutine framing.

**Fixes**
- `docs/site.js`: resume banner prefers newer last quiz; otherwise offers Last quiz link; export `getLastQuiz`.
- Cache-bust assets to `?v=ux11` across HTML pages.
- Python Module 4: pseudocode subroutine design block (OCR/AQA/Edexcel alignment).

**Revert tip:** restore `docs/site.js`, HTML cache versions, and `python-beginner-workbook/module-04-functions/README.md` from prior commit.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #5)

**Routes:** 0 errors / 0 warnings.

**Gaps**
1. C# Module 4 lacked matching subroutine design framing.
2. Robust-programs gap (OCR 2.3) still thin on Python Task Tracker.

**Fixes**
- C# Module 4: “Design before you code (subroutines)” block.
- Python Module 7: Robust programs checkpoint before checklist.
- `STANDARDS-ALIGNMENT.md`: status note updated for 2.3.

**Revert tip:** restore those three files from prior commit / `0a710a2` where applicable.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #6)

**Routes:** 0 errors / 0 warnings.

**Gaps**
1. C# Task Tracker lacked matching robust-programs checkpoint.
2. Python/C# course pages had no Standards body CTA.
3. Route auditor omitted `promo.html`.

**Fixes**
- C# Module 7: robust programs checkpoint.
- `python-course.html` / `csharp-course.html`: Standards note + button.
- `scripts/audit_routes.py`: add `promo.html` to primary routes.

**Revert tip:** restore those files from prior commit.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #7)

**Routes:** 0 errors / 0 warnings.

**Gaps**
1. Help “Reset progress” left resume keys (`pf-last-lesson` / `pf-last-quiz`), so Continue banners could linger.
2. AI course page had no Standards / foundations cross-link.

**Fixes**
- `resetAllProgress` clears last lesson/quiz and remounts resume banner; cache `site.js?v=ux12`.
- `ai-course.html`: Standards + Python cross-links.

**Revert tip:** restore `docs/site.js` and `docs/ai-course.html` from prior commit.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #8)

**Routes:** 0 errors / 0 warnings.

**Gaps**
1. Help reset copy still omitted resume/Continue memory.
2. Standards page did not state out-of-scope theory (data representation stretch from alignment plan).

**Fixes**
- `help.html`: reset description includes Continue memory.
- `standards.html`: “Out of scope / optional stretch” section; alignment doc note updated.

**Revert tip:** restore `docs/help.html`, `docs/standards.html`, `docs/STANDARDS-ALIGNMENT.md`.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #9)

**Routes:** 0 errors / 0 warnings.

**Gaps**
1. Many pages still on `styles.css?v=ux11` while JS was `ux12` (stale CSS risk for resume/standards styles).
2. Help lacked a dedicated Continue-banner FAQ.

**Fixes**
- Bump stylesheet cache to `?v=ux12` across docs HTML.
- Help card: “How do I continue where I left off?”

**Revert tip:** restore `docs/*.html` cache strings / help card from prior commit.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #10)

**Routes:** 0 errors / 0 warnings. No conflict markers. Cache versions consistent (`ux12`).

**Gaps**
1. Certificate footer lacked Standards link.
2. Route auditor did not require `config.js` (used by shared header/auth).

**Fixes**
- Certificate footer: Standards map link.
- `audit_routes.py`: add `config.js` to primary routes.

**Note:** Large uncommitted audit batch still local (~31 files). Commit/push when ready.

**Revert tip:** restore `docs/certificate.html` and `scripts/audit_routes.py`.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #11)

**Routes:** 0 errors / 0 warnings. `config.js` + `tracks.html` present.

**Gap:** Support footer had Instagram only — weak path back into learning/standards.

**Fix:** Support footer links to Standards map + Help.

**Status:** Engagement/standards pass is in diminishing-returns territory; remaining value is mostly commit of local batch.

**Revert tip:** restore `docs/support.html`.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #12)

**Routes:** 0 errors / 0 warnings.

**Gap:** Promo page footer only linked Support — weak return path after watching ads.

**Fix:** Promo footer adds Courses + Start Here links. Account footer adds Courses + Help.

**Revert tip:** restore `docs/promo.html`.

**Route risk:** Low.

---

### 2026-07-23 — Audit tick (5m loop #13)

**Routes:** 0 errors / 0 warnings.

**Findings:** No new actionable engagement/route gaps. Resume hosts present on 23 content pages; `tracks.html` redirect healthy; primary assets present.

**Changes:** None (verification-only).

**Note:** Local uncommitted audit batch still pending commit/push.

---

### 2026-07-23 — Audit tick (5m loop #14)

**Routes:** 0 errors / 0 warnings (24 HTML pages).

**Findings:** Verification-only — no new actionable gaps. Loop still healthy.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #15)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — site remains healthy; no new fixes.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #16)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — no new actionable gaps.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #17)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — site remains healthy.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #18)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — no new actionable gaps.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #19)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — site remains healthy.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #20)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — no new actionable gaps.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #21)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — site remains healthy while org-grade planning runs in parallel.

**Changes:** None.

---

### 2026-07-23 — Feature: org persona picker (home-first)

**Need:** Learners (mostly at home) choose Schools & colleges, Corporate L&D, or Self-serve / SaaS as primary framing.

**Shipped**
- `PF.PERSONAS` + localStorage `pf-org-persona` in `docs/site.js`
- Picker on Home, Start Here, Account (`#pf-persona-host`)
- Persona-aware Standards note + course matcher tip
- Help FAQ; CSS persona cards; cache `ux13`
- Roadmap canvas updated

**Revert tip:** restore `docs/site.js`, listed HTML, `docs/styles.css` from prior commit.

**Route risk:** Low — additive UI.

---

### 2026-07-23 — Audit tick (5m loop #22)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only after persona + org-grade planning merge. Site healthy.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #23)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — no new actionable gaps.

**Changes:** None.

---

### 2026-07-23 — Audit tick (5m loop #24)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only — site remains healthy.

**Changes:** None.

---

### 2026-07-23 - Audit tick (5m loop #25)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only - 0 route errors.

**Changes:** None.

---

### 2026-07-23 - Audit tick (5m loop #26)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only - no new actionable gaps.

**Changes:** None.

---

### 2026-07-23 - Audit tick (5m loop #27)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only - no new actionable gaps.

**Changes:** None.

---

### 2026-07-23 - Audit tick (5m loop #28)

**Routes:** 0 errors / 0 warnings.

**Findings:** Verification-only - no new actionable gaps.

**Changes:** None.

---

### 2026-08-02 — Full sitewide audit

**Routes:** 0 errors / 0 warnings (auditor now includes privacy, teams, verify, all advanced hubs).

**Gaps found**
1. Guest progress soft-gate clarified: stored until refused (banner still asks for a clear choice).
2. Signed-in Reset/Deny could be undone by merge-sync restoring remote progress.
3. Privacy page consent left the sticky banner up; privacy assets still on `ux29`.
4. Mark-complete / persona could appear to succeed when persistence was blocked (after refuse).
5. Consent list CSS missing; footers inconsistent; advanced hubs thinner than beginners.
6. Mobile nav stayed open after navigate; empty quizzes still rendered.

**Fixes**
- Guest persistence continues until `denied`; dismiss notice from Privacy; push empty cloud progress on reset.
- Honest blocked-persist messaging when the learner has refused on-device storage.
- Consent banner layout CSS; shared footer essential links; polished advanced course hubs.
- Escape/link close for mobile nav; empty-quiz guard; tutorial panel a11y; cache `?v=ux32` / `ux33`.

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, advanced HTML hubs, `docs/privacy.html`, viewers, and `scripts/audit_routes.py` from pre-audit commit.

**Route risk:** Low.

---

### 2026-08-10 — Weekly audit + UX modernization (ux40)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed: sitewide UX chrome from 3 Aug (`SITE_MAINTAINED_LABEL`, relative resume times, compact header, back-to-top, reading progress, scroll reveals, toasts, course-tile chips) was absent after premium/DevOps content landed on main.
2. Privacy had no “Last reviewed” stamp; LICENSE still said 2025.
3. Help lacked topic filter; Courses lacked live tile filter; Start Here lacked jump CTAs; playground had no keyboard tip.
4. Quiz / lesson completion feedback was status-text only — easy to miss.

**Changes**
- Restored UX chrome in `docs/site.js` + `docs/styles.css` with maintenance stamp **10 August 2026**.
- Relative resume times; footer © meta; compact sticky header; reading progress; back-to-top; scroll reveals; soft toasts; course-tile progress chips (including donor short titles).
- Help topic filter; Courses tile filter; `/` quick-find shortcut; playground Ctrl/Cmd+Enter hint; Start Here jump CTAs.
- Lesson-complete + quiz result toasts; Teams audit relative times; privacy reviewed **10 August 2026**; LICENSE → 2026.
- Path-node alive pulse; focus-visible polish; cache `?v=ux40`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/*.html` (cache + page UX), `LICENSE`, `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux40 commit; or `git checkout HEAD~1 -- docs/ LICENSE` if this is the tip commit.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-08-24 — Weekly audit + UX modernization (ux41)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome (`SITE_MAINTAINED_LABEL`, relative resume times, compact header, back-to-top, reading progress, reveals, toasts, filters) was absent on `main` after later content merges — restored from the prior ux40 work.
2. Maintenance stamp and privacy “Last reviewed” were still **10 August 2026**.
3. Module lists lacked a clear “up next” cue; tutorials had no live filter; lesson/quiz pages had no one-click share link; no sitewide keyboard-help overlay.

**Changes**
- Restored ux40 chrome, then refreshed maintenance stamp to **24 August 2026**; privacy reviewed same day.
- **Up next** badge on the first incomplete module; sticky mini-resume chip when the banner scrolls away.
- Lesson **reading-time** estimate; **Copy link** on lesson/quiz action rows; keyboard shortcuts sheet via **`?`**.
- Tutorials live filter (`/` focus); external-link affordance; cache `?v=ux41`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/*.html` (cache + page UX), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux41 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-08-31 — Weekly audit + UX modernization (ux42 → ux43)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from the ux41 branch (`cursor/user-experience-modernization-eadd`).
2. Maintenance stamp and privacy “Last reviewed” were still **24 August 2026**.
3. Course tiles showed text progress only; lesson pages lacked focus reading, keyboard module hops, and scroll-place memory; Courses had filter but no progress sort.

**Changes**
- Restored ux41 chrome, then refreshed maintenance stamp to **31 August 2026**; privacy reviewed same day.
- Course-tile **progress rings** + **In progress first** sort on Courses.
- Lesson **Focus mode** (`f`), **`[` / `]`** prev/next module keys, **scroll-place restore**, richer welcome-back resume copy.
- Hardened `getCompletions()` so object-shaped localStorage cannot break site boot; isolated boot steps so one enhancer failure no longer blanks the rest of the chrome.
- Cache `?v=ux43`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/courses.html`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux42 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-09-07 — Weekly audit + UX modernization (ux44)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome (`SITE_MAINTAINED_LABEL`, relative resume times, compact header, back-to-top, reading progress, reveals, toasts, filters, focus mode, progress rings) was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-5b0d` (ux43).
2. Maintenance stamp and privacy “Last reviewed” were still **31 August 2026**.
3. Course hubs lacked a persistent “modules left / continue” rail; quizzes had no number-key answering; homepage had no momentum summary after progress existed.

**Changes**
- Restored ux43 chrome, then refreshed maintenance stamp to **7 September 2026**; privacy reviewed same day (LICENSE already 2026).
- **Course hub progress rail** with meter + Continue CTA; **`n`** opens Up next.
- Quiz **1–4 / A–D** answer keys + **Enter** to check; on-page keyboard tip.
- **Learning momentum** chip on Home when progress exists; mark-complete celebration; soft press feedback; print-friendly lesson styles.
- Cache `?v=ux44`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux44 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-09-14 — Weekly audit + UX modernization (ux45)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-e04f` (ux44 stack).
2. Maintenance stamp and privacy “Last reviewed” were still **7 September 2026**.
3. Momentum lacked streak feedback; module lists had no j/k navigation; hub rails had no time estimate; matcher/playground lacked tactile feedback.

**Changes**
- Restored ux44 chrome, then refreshed maintenance stamp to **14 September 2026**; privacy reviewed same day (LICENSE already 2026).
- **Study streak** from activity days (shown in momentum when ≥1 day).
- Course hub rail **ETA** (~12 min/module); **j/k** module focus + **Enter** to open.
- Playground run pulse, matcher selected/reveal feel, path-complete toast, soft page-ready entrance, Esc dismisses toast.
- Cache `?v=ux45`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux45 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-09-21 — Weekly audit + UX modernization (ux46)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-260a` (ux45 stack).
2. Maintenance stamp and privacy “Last reviewed” were still **14 September 2026**.
3. Resume lacked time-of-day greeting; quizzes had no answered-progress strip; lesson reading bar had no % readout; course tiles lacked a “last opened” cue; no `g` chord navigation.

**Changes**
- Restored ux45 chrome, then refreshed maintenance stamp to **21 September 2026**; privacy reviewed same day (LICENSE already 2026).
- **Daypart greeting** on resume (“Good morning/afternoon/evening”).
- **Quiz progress strip** (answered count + jump dots); lesson **reading %** label.
- Course tile **Last opened** badge; hub **Claim certificate** when complete; Courses empty-filter clear control.
- **`g` then `h`/`c`/`s`/`a`** chord navigation + shortcuts sheet update; soft primary CTA hover.
- Cache `?v=ux46`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux46 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-09-28 — Weekly audit + UX modernization (ux47)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-b591` (ux46 stack).
2. Maintenance stamp and privacy “Last reviewed” were still **21 September 2026**.
3. Resume greeting lacked Monday/weekend nuance; go-chords missed Tutorials/Help; lessons had no session timer or near-end complete nudge; mark-complete lacked a clear “saved” flash.

**Changes**
- Restored ux46 chrome, then refreshed maintenance stamp to **28 September 2026**; privacy reviewed same day (LICENSE already 2026).
- **Week/weekend-aware resume greetings**; resume primary CTA soft pulse.
- **Study session chip** on lesson/quiz pages; **near-end finish nudge**; **Saved** flash on mark-complete.
- Go chords **`t`/`e`** → Tutorials / Help; **Esc** disarms chord; smooth **in-page anchors**; breadcrumb underline motion.
- Cache `?v=ux47`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux47 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-10-05 — Weekly audit + UX modernization (ux48)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-89f3` (ux47 stack).
2. Maintenance stamp and privacy “Last reviewed” were still **28 September 2026**.
3. Learners lacked streak milestone feedback, offline awareness, a keyboard resume chord, and tab-title reading progress on long lessons.

**Changes**
- Restored ux47 chrome, then refreshed maintenance stamp to **5 October 2026**; privacy reviewed same day (LICENSE already 2026).
- **New-month / October** resume greetings; **streak milestone** toasts (3 / 7 / 14 / 30 days).
- **Offline connectivity banner** + back-online toast; lesson **idle presence** nudge; document **title reading %**.
- Go chord **`r`** → resume last lesson/quiz; go-armed hint lists chords; shortcuts sheet updated.
- Cache `?v=ux48`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux48 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-10-12 — Weekly audit + UX modernization (ux49)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-4d48` (ux48 stack).
2. Maintenance stamp and privacy “Last reviewed” were still **5 October 2026**.
3. Long lessons lacked an on-page outline and remaining-time cue; back-to-top had no keyboard path; mid-month resume greeting was missing.

**Changes**
- Restored ux48 chrome, then refreshed maintenance stamp to **12 October 2026**; privacy reviewed same day (LICENSE already 2026).
- **Mid-month momentum** resume greeting (days 10–16).
- Lesson **remaining read time** in reading meta; **On this lesson** outline with scroll-spy for h2/h3.
- **`b`** back-to-top hotkey + shortcuts sheet; skip-link focus ring polish.
- Cache `?v=ux49`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux49 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-10-19 — Weekly audit + UX modernization (ux50)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-457a` (ux49 stack).
2. Maintenance stamp and privacy “Last reviewed” were still **12 October 2026**.
3. Late-month resume tone was missing; long outlines could crowd the lesson top; outline had no keyboard jump; internal navigations felt cold without prefetch; code copy buttons lacked press feedback; sticky-header hash jumps needed scroll padding.

**Changes**
- Restored ux49 chrome, then refreshed maintenance stamp to **19 October 2026**; privacy reviewed same day (LICENSE already 2026).
- **Late-month push** / **Month-end stretch** resume greetings (days 17–23 / 24+).
- Lesson outline **section count**, **Show less/all** collapse for long outlines, **`o`** outline hotkey with flash focus; shortcuts sheet updated.
- **Internal HTML prefetch** on hover/focus; code-button hover/press polish; `scroll-padding-top` for sticky header.
- Cache `?v=ux50`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux50 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-10-26 — Weekly audit + UX modernization (ux51)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-c853` (ux50 stack: `2520a8c`…`6ef110b`).
2. Maintenance stamp and privacy “Last reviewed” were still **19 October 2026**.
3. Outline lacked scroll-progress feedback; go-chord had no top jump; quiz keyboard answers could leave the active question off-screen; late-October resume tone was generic.

**Changes**
- Restored ux50 chrome, then refreshed maintenance stamp to **26 October 2026**; privacy reviewed same day (LICENSE already 2026).
- **Closing October strong** resume greeting (26–31 Oct mornings).
- Lesson outline **reached progress** (“N of M reached”) + **passed-section** ticks; auto-collapse after section jump on narrow screens.
- **`g` then `g`** jumps to page top (with back-to-top hotkey flash); shortcuts sheet updated.
- Quiz keyboard answers **scroll the keyed question into view** with a soft focus ring.
- Cache `?v=ux51`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux51 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-11-02 — Weekly audit + UX modernization (ux52)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/user-experience-modernization-9858` (ux51 stack: `3a93044`…`75f444b`).
2. Maintenance stamp and privacy “Last reviewed” were still **26 October 2026**.
3. Outline lacked a visual progress meter and section-to-section keys; quiz had no “next unanswered” jump; course “Last opened” badge lacked relative time; November resume tone was generic.

**Changes**
- Restored ux51 chrome, then refreshed maintenance stamp to **2 November 2026**; privacy reviewed same day (LICENSE already 2026).
- **Fresh November start** / **Steady November pace** resume greetings.
- Lesson outline **progress meter**; **`,` / `.`** previous/next section keys with soft jump flash.
- Quiz **`u`** jumps to the next unanswered question (toast when all answered).
- Course tiles show **Last opened · relative time**.
- Shortcuts sheet updated; cache `?v=ux52`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux52 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-11-09 — Weekly audit + UX modernization (ux53)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-modernization-and-ui-ux-8af3` (ux52 stack: `7bf40e8`…`13d3ced`).
2. Maintenance stamp and privacy “Last reviewed” were still **2 November 2026**.
3. Mid-November resume tone was generic; module list had no dedicated jump key; course filter reset on every visit; hash deep-links did not sync the lesson outline; internal navigations felt abrupt.

**Changes**
- Restored ux52 chrome, then refreshed maintenance stamp to **9 November 2026**; privacy reviewed same day (LICENSE already 2026).
- **Mid-November focus** resume greeting (8–15 Nov mornings).
- **`m`** jumps to the module list with a soft flash; shortcuts sheet updated.
- Courses filter **persists for the browser tab** (sessionStorage) with a brief restore cue.
- Hash targets **expand/sync the lesson outline** and flash the matching section link.
- Soft **page-leave fade** on same-origin HTML navigations (respects reduced motion).
- Cache `?v=ux53`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux53 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-11-16 — Weekly audit + UX modernization (ux54)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-audit-and-experience-3e5d` (ux53 stack: `fa8f3c4`…`78de22c`).
2. Maintenance stamp and privacy “Last reviewed” were still **9 November 2026**.
3. Late-November resume tone was generic; lesson content had no dedicated jump key; section deep-links required the address bar; quiz review after check left wrong answers off-screen; keyboard shortcuts stayed easy to miss; Courses hub scroll reset on return.

**Changes**
- Restored ux53 chrome, then refreshed maintenance stamp to **16 November 2026**; privacy reviewed same day (LICENSE already 2026).
- **Late-November push** / **Closing November strong** resume greetings.
- **`l`** jumps to lesson content with a soft flash; shortcuts sheet updated.
- Lesson headings gain a soft **`#` copy-link** control (outline labels stay clean).
- Quiz check **scrolls to the first incorrect** answer for review.
- One-time **shortcuts whisper** tip per tab (respects reduced motion).
- Courses hub **remembers scroll** for the browser tab.
- Cache `?v=ux54`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux54 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

### 2026-11-23 — Weekly audit + UX modernization (ux55)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-modernization-and-ui-ux-b189` (ux54 stack: `0df31fd`…`b4db4d8`).
2. Maintenance stamp and privacy “Last reviewed” were still **16 November 2026**.
3. Closing-November mornings needed a December horizon handoff; Help/Tutorials filters reset every visit; quiz pages had no jump key or scroll memory; page link copy required the mouse; Help empty-filter had no clear control.

**Changes**
- Restored ux54 chrome, then refreshed maintenance stamp to **23 November 2026**; privacy reviewed same day (LICENSE already 2026).
- **Closing November strong** (23–26) plus **December on the horizon** / **Fresh December start** / **Steady December pace** resume greetings.
- **`q`** jumps to the quiz block; **`y`** copies the page link; shortcuts sheet updated.
- Help + Tutorials filters **persist for the browser tab** with a brief restore cue; Help empty state gains a clear button.
- Quiz pages **remember scroll** for the browser tab.
- Learner-facing markdown footers refreshed to **November 2026**.
- Cache `?v=ux55`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/help.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`, root markdown footers

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux55 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-11-30 — Weekly audit + UX modernization (ux56)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-maintenance-and-ui-9235` (ux55 stack: `9ad1700`…`efc6271`).
2. Maintenance stamp and privacy “Last reviewed” were still **23 November 2026**.
3. Final November mornings needed a wrap-up tone; December lacked mid/late-month greetings; code samples outside the course viewer had no copy control; Standards/Start Here scroll reset on return; Privacy/Standards lacked go-chords; homepage playground needed a quick jump key.

**Changes**
- Restored ux55 chrome, then refreshed maintenance stamp to **30 November 2026**; privacy reviewed same day (LICENSE already 2026).
- **November wrap-up** plus December **Mid / Late / Closing / Year-end** resume greetings; longer-break welcome (“Glad you're back”).
- Shared **Copy** controls on page code samples (toast + copied state); selection highlight polish.
- **`p`** jumps to the homepage playground; go-chords **`g p`** Privacy and **`g d`** Standards; shortcuts sheet updated.
- Standards + Start Here **scroll memory** for the browser tab.
- Cache `?v=ux56`; PLACEHOLDERS footer refreshed.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`, `PLACEHOLDERS-TO-FILL.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux56 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-12-07 — Weekly audit + UX modernization (ux57)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-maintenance-and-ui-ux-1130` (ux56 stack through `58a82b1`).
2. Maintenance stamp and privacy “Last reviewed” were still **30 November 2026**; learner markdown footers still said November 2026.
3. Early-December afternoons/evenings and Monday mid-day lacked seasonal resume tone; Help/Tutorials/Certificate/Account/Support scrolled back to the top on return; outline collapse preference reset after hydrate; Certificate/Verify lacked go-chords; course tiles needed a clearer press/hover feel.

**Changes**
- Restored ux56 chrome, then refreshed maintenance stamp to **7 December 2026**; privacy reviewed same day (LICENSE already 2026).
- Early-December **afternoon/evening** greetings, Monday **Week underway**, and late-December **January on the horizon**; outline collapse preference persists in the tab; go-chords **`g z`** Certificate and **`g v`** Verify.
- Scroll memory for Help, Tutorials, Certificate, Account, and Support; course-tile hover/press polish; go-armed hint lists `p d z v`.
- Language/progress **`.pill`** text uses paper-lift on ink for clearer contrast on lesson heroes.
- Cache `?v=ux57`; PLACEHOLDERS + root markdown footers → December 2026.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`, `PLACEHOLDERS-TO-FILL.md`, `README.md`, `START-HERE.md`, `HOW-TO-USE.md`, `COURSE-LINKS.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux57 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-12-14 — Weekly audit + UX modernization (ux58)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-maintenance-and-ui-ux-1207` (ux57 tip `40cc2ed`).
2. Maintenance stamp and privacy “Last reviewed” were still **7 December 2026**.
3. Mid-December afternoons/evenings and Mondays lacked seasonal resume tone; Privacy/Verify/Teams/Promo scrolled to the top on return; Support lacked a go-chord; resume banner needed a quick jump key; lesson end had no soft completion cue; course-viewer injected footers sat flush to the viewport edge.

**Changes**
- Restored ux57 chrome, then refreshed maintenance stamp to **14 December 2026**; privacy reviewed same day (LICENSE already 2026).
- Mid-December **Monday / afternoon / evening** resume greetings; go-chord **`g u`** Support; **`w`** jumps to the resume banner/sticky chip with flash.
- Scroll memory for Privacy, Verify, Teams, and Promo; lesson reading **bottom-reached** toast (once per lesson per tab).
- Align injected `main.container + .footer` into the reading lane.
- Cache `?v=ux58`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux58 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-12-21 — Weekly audit + UX modernization (ux59)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-maintenance-and-ui-ux-1214` (ux58 tip `e8a684e`).
2. Maintenance stamp and privacy “Last reviewed” were still **14 December 2026**.
3. Late-December Mondays/afternoons/evenings and the shortest day lacked seasonal resume tone; Home and course hubs scrolled to the top on return; Teams lacked a go-chord; course matcher forgot the last pick; year-end learning lacked a soft wrap-up cue; hero brand and path nodes needed lighter motion polish.

**Changes**
- Restored ux58 chrome, then refreshed maintenance stamp to **21 December 2026**; privacy reviewed same day (LICENSE already 2026).
- Late-December **Monday / afternoon / evening**, **Shortest-day focus**, Closing December afternoon/evening, and Year-end afternoon/evening resume greetings.
- Scroll memory for **Home** and **course hubs** (`*-course.html`); go-chord **`g b`** Teams; matcher pick **persists for the browser tab** with a restore cue.
- Once-per-tab **year-wrap** toast when learners have completions in late December.
- Soft brand-mark sheen (reduced-motion safe) and path-node hover lift; learner-facing markdown footers refreshed to **December 2026**.
- Cache `?v=ux59`.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`, root markdown footers

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux59 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

---

### 2026-12-28 — Weekly audit + UX modernization (ux60)

**Routes:** 0 errors / 0 warnings (`python3 scripts/audit_routes.py`).
**Curriculum:** lint passed (`python3 scripts/curriculum_lint.py`).

**Findings**
1. Merge hazard confirmed again: weekly UX chrome was absent on `main` after later content merges — restored from `cursor/site-maintenance-and-ui-ux-1221` (ux59 tip `27f47fb`).
2. Maintenance stamp and privacy “Last reviewed” were still **21 December 2026**.
3. Year-end Mondays / New Year’s Eve / early January lacked seasonal resume tone; active filters needed a keyboard clear; scroll memory restored silently; Promo lacked a go-chord; year-wrap toast ignored days left in December.

**Changes**
- Restored ux59 chrome, then refreshed maintenance stamp to **28 December 2026**; privacy reviewed same day (LICENSE already 2026).
- **Year-end Monday**, New Year’s Eve (morning/afternoon/evening), and **Fresh / Mid / Steady January** resume greetings.
- **Esc** clears an active Courses/Help/Tutorials filter (when no sheet/toast/focus-mode is open) with a brief flash + toast.
- Once-per-tab **“Restored your place”** whisper after scroll memory restores mid-page (toast fallback under reduced motion).
- Go-chord **`g o`** Promo; year-wrap toast adds **days left in 2026** from 28 December onward.
- Sticky resume chip uses the short action label (full greeting in `title`) so long seasonal greetings no longer clip mid-word.
- Cache `?v=ux60`; PLACEHOLDERS + Notion-Hub footer refreshed.

**Files touched**
- `docs/site.js`, `docs/styles.css`, `docs/privacy.html`, `docs/*.html` (cache), `docs/AUDIT-LOG.md`, `PLACEHOLDERS-TO-FILL.md`, `Notion-Hub/README.md`

**Revert tip:** restore `docs/site.js`, `docs/styles.css`, and listed HTML from the pre-ux60 commit on this branch.

**Route risk:** Low — additive chrome; existing hrefs preserved.

