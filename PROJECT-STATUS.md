# Project Status — AI Current Event Project (Project 2)

A single checklist of what our team has finished and what is still left to do, organized around the
[project requirements and rubric](https://github.com/seneca-cep146/cep146/blob/main/project/project-ai-2026.md).

**Topic:** Canada's National AI Strategy, "AI for All" (launched June 4, 2026) — see [`research-notes/research-notes.md`](research-notes/research-notes.md)
**Last updated:** December 11, 2026 (status of `main` at commit `d6bcd0f`, "Completed Part B")

---

## How to Use This File

- `[x]` = done · `[ ]` = still to do
- **Done** tasks list who did the work, with a link to the Issue or Pull Request as evidence.
- **To-do** tasks show `👤 Unassigned`. When you take a task, replace `Unassigned` with your name and GitHub username, e.g. `👤 Summer (@Taeichang)`.
- When you finish a task, change `[ ]` to `[x]` and add the Issue or PR link.
- The **Label** column matches the labels already in this repository, so each task can become an Issue with the same label.

### Team Members

| Name | GitHub username |
|---|---|
| Summer | [@Taeichang](https://github.com/Taeichang) |
| Adrian | [@CosmoKotik](https://github.com/CosmoKotik) |

---

## Progress at a Glance

| Rubric category (2% each) | Status |
|---|---|
| A. Content & Presentation | 🟢 Done — research, scripts, slides, and a public 3:00 video are finished. Only Summer narrates; the single-presenter approval from Professor Wong is reported in Discussion [#4](https://github.com/Taeichang/CEP146NBB-PROJECT2/discussions/4) but not yet shown in writing |
| B. GitHub Usage & Collaboration | 🟡 Mostly done — README complete and Issues, branches, PRs, and Discussions used. Open: peer response to another group, formal PR reviews, Issues for the late tasks, and Issue #7 checkboxes |
| C. AI Evaluation Setup | 🟢 Done — two different models, with full prompts and full responses in [`ai-model-1.md`](ai-evaluation/ai-model-1.md) (Claude Opus 5.5) and [`ai-model-2.md`](ai-evaluation/ai-model-2.md) (GPT-6 via Codex) |
| D. AI Grading Reflection (A1–A5) | 🟢 Written — all five sections filled in on `main` (commit `2678531`) |
| E. AI Research Reflection (B1–B4) | 🟢 Written — all four sections filled in on `main` (commit `d6bcd0f`) |

### AI Grades Received

| Category (25 pts each) | Model 1 — Claude Opus 5.5 | Model 2 — GPT-6 (Codex) |
|---|---|---|
| Content & Presentation | 20 | 21 |
| GitHub Collaboration | 20 | 22 |
| AI Evaluation Setup | 11 | 24 |
| Reflection Quality | 3 | 0 |
| **Total** | **54 / 100** | **67 / 100** |

Both models graded the project **before** the reflection was written, and Claude graded before the second evaluation existed. The reflection explains this gap in A3.

---

## ✅ Done So Far

### Repository Setup — label: `setup`

- [x] **Create the repository** (Dec 2, 2026)
  👤 Summer (@Taeichang)
- [x] **Set up folder structure and add `README.md`, `SOURCES.md`, and `reflection.md` templates** — Issue [#1](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/1), PR [#2](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/2)
  👤 Summer (@Taeichang) — reviewed, approved, and merged by Adrian (@CosmoKotik)
- [x] **Add AI usage log template** (`research-notes/ai-usage-log.md`) — Issue [#5](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/5), PR [#6](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/6)
  👤 Summer (@Taeichang) — reviewed, approved, and merged by Adrian (@CosmoKotik)
- [x] **Add prompt log template** (`research-notes/prompt-log.md`) — PR [#9](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/9)
  👤 Adrian (@CosmoKotik)
- [x] **Create repository labels** (`setup`, `planning`, `research`, `script`, `slides`, `video`, `docs`, `ai-evaluation`, `reflection`, `peer-response`)

### Topic Selection — label: `planning`

- [x] **Topic proposal** — Discussion #3 (referenced in Issue [#10](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/10))
- [x] **Topic decided: Canada's "AI for All"** — Discussion #8 (referenced in Issue [#10](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/10))
- [x] **Confirm the event is within the last 6–12 months** — June 4, 2026 to December 4, 2026 is 6 months (recorded in `research-notes.md`)
  👤 Adrian (@CosmoKotik)

### Research — label: `research`

- [x] **Research plan written and approved** — Issue [#10](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/10)
  👤 Adrian (@CosmoKotik) — approved by Adrian and Summer (@Taeichang)
- [x] **Research notes: background, timeline, key facts, people, social impact, viewpoints, future outlook** — Issue [#7](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/7), PR [#11](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/11)
  👤 Adrian (@CosmoKotik) — merged by Summer (@Taeichang)
- [x] **`SOURCES.md` with numbered sources (APA 7)** — 22 sources in PR [#11](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/11), now 35 after the research review
  👤 Adrian (@CosmoKotik)
- [x] **AI usage log entries #1–#3** (Adrian's section of `ai-usage-log.md`) — PR [#11](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/11)
  👤 Adrian (@CosmoKotik)

### Research Review — label: `research`

Completed December 10, 2026 — Issue [#15](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/15), PR [#16](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/16)

- [x] **Review, expand, and proofread `research-notes/research-notes.md`**
  👤 Adrian (@CosmoKotik)
- [x] **Resolve the original questions and document the findings in Section 9 of `research-notes.md`** (spending figure, six pillars vs. three principles, 11,300 participants, consultation dates, Angus Reid 68% figure, *The Walrus* commentary)
  👤 Adrian (@CosmoKotik)
- [x] **Add new sources to `SOURCES.md` as they are used**
  👤 Adrian (@CosmoKotik)
- [x] **Review open PR [#12](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/12)** — Summer flagged the merge conflict (Dec 7); Adrian merged `main` into the branch and merged the PR (Dec 8)
  👤 Summer (@Taeichang), Adrian (@CosmoKotik)

### Script and Discussion Question — label: `script`

Completed December 10, 2026 — Issue [#17](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/17), PR [#19](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/19)

- [x] **Write medium- and fast-paced video scripts** — [medium](presentation-materials/voiceover-script-medium.md) and [fast](presentation-materials/voiceover-script-fast.md)
  👤 Adrian (@CosmoKotik) drafted; Summer (@Taeichang) owns and reads the voiceover
- [x] **Check that both scripts fit 2:30–3:00** — about 2:41 at 145 wpm and 2:44 at 175 wpm, including an eight-second hold on the closing question
  👤 Adrian (@CosmoKotik)
- [x] **Write one discussion question** about AI in hiring, and **post it for feedback** — Discussion [#18](https://github.com/Taeichang/CEP146NBB-PROJECT2/discussions/18)
  👤 Adrian (@CosmoKotik) — Summer confirmed it works and used it on the final slide, in the video, and in the README

### Slides and Visuals — label: `slides`

Completed December 10, 2026 — PR [#22](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/22) (merged by Adrian)

- [x] **Create the slides** — [`ai-for-all-slides.pptx`](presentation-materials/ai-for-all-slides.pptx) and [`ai-for-all-slides.pdf`](presentation-materials/ai-for-all-slides.pdf) (10 pages), with icons in `presentation-materials/images/`
  👤 Summer (@Taeichang)
- [x] **Credit every image and icon** — [`image-credits.md`](presentation-materials/image-credits.md)
  👤 Summer (@Taeichang)
- [x] **End the slides with the discussion question** (slide 9, held on screen at the end of the video)
  👤 Summer (@Taeichang)

### Video — label: `video`

Completed December 10, 2026

- [x] **Record the video with a real voice (no AI-generated voices)** — narrated by Summer from the fast script
  👤 Summer (@Taeichang)
- [x] **Edit to 2:30–3:00** — final length 3:00
  👤 Summer (@Taeichang)
- [x] **End the video with the discussion question**
  👤 Summer (@Taeichang)
- [x] **Upload to YouTube as PUBLIC** — <https://youtu.be/ucVgg44kkjs> (both AI evaluators opened it signed out)
  👤 Summer (@Taeichang)

### README — label: `docs`

Completed December 10, 2026 — PR [#23](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/23) (approved and merged by Adrian)

- [x] Team member names, student numbers, and GitHub usernames
- [x] Topic summary and six key findings with source numbers
- [x] Public YouTube link, slides, and script
- [x] Discussion question
- [x] Links to both AI evaluation files and `reflection.md`
- [x] Sources (`SOURCES.md`) and image credits
- [x] Repository structure table

👤 Summer (@Taeichang)

### AI Evaluation — label: `ai-evaluation`

Completed December 11, 2026

- [x] **Write our own grading prompt** with the repository link, the video link, and the full rubric (the same prompt was used for both models)
  👤 Summer (@Taeichang), Adrian (@CosmoKotik)
- [x] **Model 1 — Claude Opus 5.5:** full prompt and full response in [`ai-evaluation/ai-model-1.md`](ai-evaluation/ai-model-1.md) — PR [#24](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/24), reviewed `main` at `f179474`, score 54/100
  👤 Summer (@Taeichang) opened the PR; merged by Adrian (@CosmoKotik)
- [x] **Model 2 — GPT-6 via Codex:** full prompt and full response in [`ai-evaluation/ai-model-2.md`](ai-evaluation/ai-model-2.md) — PR [#25](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/25) (merged by Summer), moved from the Model 1 file to Model 2 in PR [#27](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/27) (merged by Adrian); reviewed `main` at `c764cd1`, score 67/100. PR [#26](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/26) (a revert) was closed without merging.
  👤 Adrian (@CosmoKotik) opened the PRs

### Reflection (`reflection.md`) — label: `reflection`

Completed December 11, 2026 — committed directly to `main` (commits `2678531` and `d6bcd0f`)

- [x] **Part A — AI Grading Reflection:** A1 Model 1 summary, A2 Model 2 summary, A3 comparison, A4 whether we agree with the grade, A5 what we would do differently
  👤 Adrian (@CosmoKotik)
- [x] **Part B — AI Research Reflection:** B1 how we used AI, B2 what worked (the $2.7B vs. $2.3B source check), B3 what didn't (the "three pillars" mistake), B4 overall reflection
  👤 Adrian (@CosmoKotik)

### AI Usage Records — labels: `research`, `reflection`

- [x] **AI usage log** — Adrian's Entries #1–#5 (latest Dec 10) and Summer's Entries #1–#3 (latest Dec 10) in [`ai-usage-log.md`](research-notes/ai-usage-log.md)
- [x] **Summer's prompts** — Prompts #1–#3 in [`prompt-log.md`](research-notes/prompt-log.md)

---

## 📝 Still To Do

Everything required for submission now exists on `main`. What is left are fixes both AI models pointed out and the final submission. Items marked ⭐ affect the grade most.

### 1. Reflection Follow-Ups — label: `reflection`

- [ ] **Have the other member read and approve `reflection.md`** — both parts were committed straight to `main` without a PR or review. A PR from a branch (or at least a comment from Summer) would show both members agreed with it.
  👤 Unassigned
- [ ] **Make the Model 2 name match** — `reflection.md` (A2, B1) calls it "GPT-6.2-sol", but `ai-model-2.md` calls it "GPT-6". Use the same name in both.
  👤 Unassigned
- [ ] *(Optional)* **Fix the typo in commit message "Completep Part A"** — cannot be changed without rewriting history on `main`, so leave it.

### 2. GitHub Collaboration — labels: `planning`, `peer-response`

- [ ] ⭐ **Reply to at least one other group's discussion question** — no evidence of this yet (both AI evaluations noted it). Add the link here when done.
  👤 Unassigned
- [ ] **Add formal PR reviews** — PRs [#22](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/22), [#24](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/24), [#25](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/25), and [#27](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/27) were merged with no "Approve" review; only [#23](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/23) has one (both AI models deducted for this). For any further change, open a PR and have the other member approve it before merging.
  👤 Summer (@Taeichang), Adrian (@CosmoKotik)
- [ ] **Open Issues for the late tasks** — slides, video, README, AI evaluation, and reflection have no Issue. Opening and closing them with links to the PRs above would record the work.
  👤 Unassigned
- [ ] **Tick the task checkboxes in Issue [#7](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/7)** — the Issue is closed, but all eight items are still unchecked (checked December 11, 2026).
  👤 Unassigned
- [ ] **Show the single-presenter approval in writing** — Discussion [#4](https://github.com/Taeichang/CEP146NBB-PROJECT2/discussions/4) says Professor Wong allowed one narrator if contributions are documented. Both models took 2 points off because they couldn't verify it. Quote or link the approval in Discussion #4 or the README.
  👤 Summer (@Taeichang)

### 3. AI Usage Records — labels: `research`, `reflection`

- [ ] **Fill in "Adrian's Prompts" in `prompt-log.md`** — the section is still empty. The prompts appear only inside Adrian's AI usage log entries (Entry #4 quotes the Task 2 prompt in full) and in the two evaluation files.
  👤 Adrian (@CosmoKotik)
- [ ] **Log the AI work done after December 10** — no log entries yet for the two AI evaluations, the reflection help, or this status update.
  👤 Summer (@Taeichang), Adrian (@CosmoKotik)

### 4. Small Clean-Ups (optional) — label: `docs`

- [ ] **`media-assets/` is empty** (only `.gitkeep`) — either move the slide icons there or remove it from the README structure table. The reflection (A5) decided this is cosmetic and not worth changing.
- [ ] *(Only if applicable)* **Code examples or AI tool demos** — not used; the suggested `/code-demos/` folder was not created.

### 5. Final Submission

- [ ] **Final check:**
  - [x] Video is public — <https://youtu.be/ucVgg44kkjs>
  - [x] README is complete
  - [x] `/ai-evaluation/` has both models with full prompts and responses
  - [x] `reflection.md` is in the root and filled in
  - [ ] Peer response to another group posted
  👤 Unassigned
- [ ] ⭐ **Submit the GitHub repository URL to the course portal** before the deadline
  👤 Unassigned
