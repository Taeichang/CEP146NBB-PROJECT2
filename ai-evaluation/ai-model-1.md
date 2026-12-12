# AI Evaluation — Model 1

| Field | Value |
|---|---|
| **AI model** | Claude Opus 5.5 (`claude-opus-5-5`), Anthropic |
| **Interface** | Claude (claude.ai), with GitHub access, web search, and a browser to view the YouTube video |
| **Evaluation date** | December 11, 2026 |
| **Repository state reviewed** | `main` at commit `f179474` (Merge pull request #23, December 10, 2026) |
| **Evaluation branch** | `evaluation/instructor-ai-model-1` |

---

## Part 1 — Full Prompt

```text
You are a college instructor independently evaluating a student group project for CEP146, an introductory computer science course about artificial intelligence.
Pull the latest updates from the repository and create a separate branch within the same repository for your evaluation.
Thoroughly review the repository, project materials, commit history, issues, pull requests, discussions, and YouTube presentation. Evaluate the project objectively using the provided grading rubric. Be fair, critical, and constructive, supporting your scores with specific evidence rather than assumptions.
GitHub Repository: https://github.com/Taeichang/CEP146NBB-PROJECT2/tree/main
YouTube Video: https://youtu.be/ucVgg44kkjs

Grading Rubric
Each category is worth 25 points, for a total of 100 points.
1. Content & Presentation (25 points)
    •    Is the AI topic recent (within the last 6–12 months)?
    •    Is the information accurate and explained in simple, clear language?
    •    Is the video well-organized and within the 2:30–3:00 minute time limit?
    •    Does the group explain why the AI topic matters to society?
    •    Does the video end with a thoughtful discussion question?
    •    Do all team members participate in the video?
2. GitHub Collaboration (25 points)
    •    Is the repository organized and easy to navigate?
    •    Did all team members make meaningful contributions and commits?
    •    Were GitHub Issues, branches, and pull requests used appropriately?
    •    Does the README contain all required information (team names, topic summary, YouTube link, discussion question, and sources)?
    •    Is the Discussion board used for team communication or peer responses?
3. AI Evaluation Setup (25 points)
    •    Did the group submit the project to two different AI models?
    •    Are the full evaluation prompts saved and visible in the repository?
    •    Is the grading rubric included in the prompts?
    •    Are the complete AI responses saved alongside their respective prompts?
    •    Are the prompts specific, thoughtful, and appropriate for the evaluation?
4. Reflection Quality (25 points)
    •    Does the reflection compare the two AI grading results?
    •    Does the group clearly explain whether they agree with the suggested grades?
    •    Does the group reflect on how AI helped or did not help during their research?
    •    Is the reflection honest, specific, and supported by real examples?

Evaluation Requirements
Provide:
    •    A score out of 25 for each category, with clear justification.
    •    An overall suggested grade out of 100.
    •    2–3 specific strengths of the project.
    •    2–3 specific areas for improvement.
    •    Additional constructive feedback where appropriate.
Do not invent evidence or assume that missing requirements have been completed. Clearly distinguish between incomplete work and information you cannot verify. Recognize that this evaluation is part of the AI evaluation process itself and that the second evaluation and final reflection may still be in progress.
Save this complete prompt and your full, unabridged evaluation in ai-evaluation/ai-model-1.md, including your model name and evaluation date.
Do not modify any other project files. Commit your evaluation, push the separate branch, and create a pull request for review. Do not merge it into the main branch.
You may begin now.
```

---

## Part 2 — Full Evaluation (unabridged)

### Summary of scores

| Category | Score | Status |
|---|---|---|
| 1. Content & Presentation | **20 / 25** | Complete |
| 2. GitHub Collaboration | **20 / 25** | Mostly complete |
| 3. AI Evaluation Setup | **11 / 25** | In progress (provisional) |
| 4. Reflection Quality | **3 / 25** | Not yet written (provisional) |
| **Overall suggested grade** | **54 / 100** | Provisional — see "What the grade would look like when finished" |

The low total is driven almost entirely by work that is **not finished yet** (Categories 3 and 4), not by the quality of the work that is finished. The research, video, and GitHub process are strong. If the second AI evaluation and the reflection are completed at the same standard as the rest of the project, this project should land in the high 80s to low 90s.

### What I reviewed and how

- **Repository files on `main`** (commit `f179474`): `README.md`, `PROJECT-STATUS.md`, `SOURCES.md`, `reflection.md`, `ai-evaluation/ai-model-1.md`, `ai-evaluation/ai-model-2.md`, `research-notes/research-notes.md`, `research-notes/ai-usage-log.md`, `research-notes/prompt-log.md`, both voiceover scripts, `image-credits.md`, and the 10-page slide PDF.
- **Commit history:** all 38 commits (`git log --all`).
- **Issues and pull requests:** 6 Issues (#1, #5, #7, #10, #15, #17) and 13 pull requests (#2, #6, #9, #11, #12, #13, #14, #16, #19, #20, #21, #22, #23), including reviews, comments, assignees, labels, and who merged each PR.
- **Discussions:** #3 (topic proposal), #4 (task plan), #8 (final topic), #18 (draft discussion question), including all replies.
- **YouTube video:** I opened the video page, read its metadata (title "AI for All", channel KirbyAteMario, public, uploaded December 10, 2026, duration 179.5 seconds), read the full auto-generated transcript, and looked at frames at 0:02, 0:40, 1:40, 2:50, and 2:58.
- **Fact-checking:** I spot-checked several key figures against primary sources using web search (see Category 1).

**Limits of this review (cannot verify):**
- I worked from YouTube's auto-generated transcript and still frames. I could not listen to the audio, so I cannot confirm *who* is speaking or whether more than one voice is heard. The transcript reads as one continuous narration.
- The claim in Discussion #4 that Professor Wong approved a single presenter is a student statement. I cannot verify it.
- I can only see this repository. I cannot check whether the team replied to another group's discussion question in another repository.

---

### Category 1 — Content & Presentation: 20 / 25

**Recency — fully met.** The topic is Canada's national AI strategy, *AI for All*, launched by Prime Minister Mark Carney on June 4, 2026. That is about six months before the video upload (December 10, 2026), inside the 6–12 month window. The research notes record this recency check explicitly.

**Accuracy — strong.** The research is the strongest part of this project. Every factual sentence in the notes and both scripts carries a numbered citation that maps to `SOURCES.md` (35 sources, mostly primary government sources). I spot-checked the main claims and they hold up:

- June 4, 2026 launch in Toronto, six pillars, three guiding principles (trust, opportunity, control) — consistent with the Prime Minister's release and ISED's overview.
- 60% business adoption target by 2034 and up to 250,000 jobs — consistent with the official release.
- "About 19%" of businesses used AI to produce goods or deliver services in the past 12 months — confirmed: Statistics Canada reported 19.2% for the second quarter of 2026.
- 68% would oppose a large AI data centre within a few blocks of home — confirmed in the Angus Reid Institute survey (May 7–11, 2026, n = 1,803).
- The team also handled a genuine source conflict well: the research notes separate Budget 2026's "$2.7 billion on a cash basis" from *The Globe and Mail*'s "more than $2.3 billion in new spending" and attribute each.

One nuance worth fixing: the government itself describes the starting point as "about 12%" adoption (the 2025 Statistics Canada figure), while the video compares the newer 19% figure to the 60% target. The 19% figure is correct and more recent, but a viewer who has read news coverage ("from 12% to 60%") may be confused. One short phrase — "up from 12% a year earlier" — would make the comparison clearer and actually strengthen the point.

**Simple, clear language — partly met.** The opening hook ("AI might help you practise a new skill in class. Later, an employer might use it to screen your job application.") is excellent and speaks directly to students. However, the video uses the **fast** script (455 words at about 175 words per minute) and packs in roughly a dozen statistics in three minutes: 19%, 60%, 2034, 250,000, 2031, $2.7 billion, $200 million, 90,000, 11,300, 68%, plus two bill topics. Some terms are not explained for a general audience, for example "on a cash basis", "the six pillars" (shown on screen but not explained aloud), and "a certification program for trustworthy AI products". The team's own medium-paced script (370 words) was clearer and easier to follow; choosing the denser version cost some clarity.

**Organization and time — met.** Duration is 2:59 (179.5 seconds), inside the 2:30–3:00 limit, though with no margin. The structure is logical: hook → the strategy → adoption numbers → funding → youth and workers → public concerns → regulation → closing question. The slides are clean, consistent ("CEP146" on every slide, sources cited on each slide, a reference slide at the end). One small issue: in the video, the adoption statistics (0:05–0:34) come *before* the strategy is introduced (0:34), so the viewer hears the strategy's targets before hearing what the strategy is. The slide PDF and the script put the launch first, which is the clearer order.

**Why it matters to society — fully met.** The video connects the strategy to jobs and work placements for young people, AI hiring discrimination, workplace surveillance, privacy, and the energy and water use of data centres, and gives evidence for public concern (consultation participants and the Angus Reid survey). This is done well and with evidence rather than opinion.

**Discussion question — fully met, a highlight.** "If AI screened you out of a job, would a rule written specifically for hiring or a broader law like the European Union's AI Act give you a fairer chance to challenge the decision?" It is concrete, personal to the audience, connected to the content (targeted bills versus the EU AI Act), and genuinely open — both answers can be defended. It is held on screen at the end. It was also drafted in Discussion #18 and approved by the other member.

**All members participate — not met as written.** The video is slides with one narration. The README, video description, title slide, and reference slide credit both members, and Discussion #4 states Professor Wong allowed a single presenter if contributions are documented. I cannot verify that permission, and I cannot confirm voices from the audio. Under the rubric as written, Adrian does not visibly or audibly participate. If the instructor did grant the exception, this deduction should be removed.

**Score reasoning:** Recency, societal impact, accuracy, and the discussion question are excellent. Deductions: −2 for information density and unexplained terms (clarity), −1 for the opening order, −2 for single-member participation (pending verification of the instructor's exception).

---

### Category 2 — GitHub Collaboration: 20 / 25

**Repository organization — mostly met.** The folder layout (`research-notes/`, `presentation-materials/`, `ai-evaluation/`, `media-assets/`) is clear, and the README has a "Repository Structure" table with links. Two problems reduce navigability:
- `PROJECT-STATUS.md` is **out of date and contradicts the repository.** It was last updated December 10 but still says "`README.md` currently contains only the project title", lists slides and video as not started, and marks the slides tasks "Unassigned", even though PRs #22 and #23 completed them. A reader who trusts this file will get the wrong picture.
- `media-assets/` is empty (only `.gitkeep`) while the slide images live in `presentation-materials/images/`. The README describes `media-assets/` as "Other media files", which is accurate but means one folder does nothing.

**Meaningful contributions from all members — met, with a caveat.** Both members contributed substantially and in clearly divided roles:
- Summer (@Taeichang): repository setup, templates, Discussions #3/#4/#8, project status checklist, slides, image credits, README, video recording and narration (per README and Discussion #18). 11 non-merge commits.
- Adrian (@CosmoKotik): research plan, research notes, `SOURCES.md`, the fact-check review, both scripts, discussion question; reviewed and merged most PRs. 13 non-merge commits plus most merges.

The caveat: many commits on both sides were produced by AI agents (Codex for Adrian's research review and scripts; Claude for Summer's status file and slides). The team disclosed this openly in `ai-usage-log.md`, which is the right thing to do, and the human members did direct, verify, and edit the work (for example, Summer re-exported the PDF after editing student IDs, and Adrian caught the AI's wrong "three pillars" correction). Whether AI-produced commits count fully as "meaningful contributions" is a course-policy question; I have not deducted for it, but the reflection should address it.

**Issues, branches, and pull requests — mostly met.** Use is well above the typical introductory level: labels for every task type, named feature branches (`research/7-research-notes`, `slides/ai-for-all-presentation`), every change merged through a PR, a written research plan approved in Issue #10 by both members before work started, and a merge conflict on PR #12 discussed in comments and resolved. Gaps:
- **Reviews are one-directional.** Adrian approved Summer's PRs #2, #6, #13, and #23. Summer never submitted a formal review on Adrian's PRs; the "reviews" on #16 and #19 were posted by Adrian on his own PRs ("Author verification"), which is not peer review. PRs #9, #11, #14, #20, #21, and #22 were merged with no review at all; #22 (the slides) was merged 17 minutes after it was opened.
- **Late work skipped Issues.** Early tasks had Issues (#1, #5, #7, #10, #15, #17), but the slides, video, and README — arguably the most important deliverables — have no Issue. `PROJECT-STATUS.md` itself lists "Open an Issue for each remaining task" as unfinished.
- Issue #7 was closed with its whole task list unchecked (the team flagged this themselves in `PROJECT-STATUS.md`).

**README — fully met.** It contains team names with student IDs and GitHub accounts, a topic summary, key findings with citations, a working public YouTube link, the discussion question, links to sources (`SOURCES.md`, APA 7) and image credits, links to the AI evaluation files and reflection, and a structure table. This is a model README.

**Discussions — met for team communication; peer response not evident.** Discussions were used for real decisions: a structured topic proposal with five researched options (#3), a task plan with ground rules (#4), the final topic announcement (#8), and feedback on the discussion question (#18). That is excellent. Some exchanges are brief ("Okay, let's go with option 2."). I found no evidence in this repository of responses to other groups' discussion questions; `PROJECT-STATUS.md` lists it as still to do. I cannot check other repositories, so I treat this as unverified rather than missing.

**Score reasoning:** −2 for one-directional and missing PR reviews, −1 for no Issues on the final deliverables, −2 for the outdated `PROJECT-STATUS.md` / empty folder and the unverified peer response.

---

### Category 3 — AI Evaluation Setup: 11 / 25 (provisional)

**State of `main` at the time of review:** `ai-evaluation/ai-model-1.md` and `ai-evaluation/ai-model-2.md` are both **empty files**. On `main` alone, none of the five criteria is met.

**Counting this evaluation (as instructed, since it is part of the process):**

| Criterion | Status |
|---|---|
| Submitted to two different AI models | **Partly.** Model 1 = this evaluation (Claude Opus 5.5). Model 2 has not been done. |
| Full prompts saved and visible | **Partly.** The full Model 1 prompt is saved in this file (once this PR is merged). Model 2 prompt does not exist yet. |
| Rubric included in the prompts | **Met for Model 1.** All four categories and every criterion are in the prompt. |
| Complete responses saved with prompts | **Partly.** This full response is saved with its prompt. Model 2 missing. |
| Prompts specific, thoughtful, appropriate | **Met for Model 1.** See below. |

**Prompt quality (Model 1) — strong.** The prompt gives the AI a role, both links, the full rubric, and an explicit required output (scores per category, total, strengths, improvements). Its best features are the instructions *not* to invent evidence, to separate incomplete work from unverifiable information, and to acknowledge that the evaluation is in progress — these directly reduce the risk of an AI inflating or guessing a grade. It also limits what the AI may change ("Do not modify any other project files", "Do not merge"), which is responsible use of an agent with write access. One weakness: the rubric in this prompt is a 25-points-per-category version, while `PROJECT-STATUS.md` describes the course rubric as five categories (A–E) at 2% each, with the reflection split into AI Grading (A1–A5) and AI Research (B1–B4). If the official rubric differs, the prompt should use the official one word for word, otherwise the two AI grades cannot be compared with the instructor's grade.

**Important for Model 2:** to make the comparison in the reflection meaningful, give Model 2 the **same** prompt and rubric (changing only the file name), and run it on the same commit. Record the model name, version, interface, and date as this file does.

**Score reasoning:** 11 = credit for a high-quality, rubric-complete prompt and one complete saved response, with no credit yet for the second model or its prompt/response.

---

### Category 4 — Reflection Quality: 3 / 25 (provisional)

`reflection.md` on `main` is an **empty template**: every field under A1–A5 and B1–B4 is blank. None of the four criteria is met yet, and this is expected because the reflection depends on both AI evaluations.

I gave 3 points for preparation that clearly supports a strong reflection:
- The template's structure maps directly to the rubric (compare models, agree/disagree, what worked, what did not, specific example).
- `research-notes/ai-usage-log.md` already contains eight honest, specific, dated examples with accuracy ratings and verification methods — for example, Adrian's Entry #1 (the AI wrongly "corrected" six pillars to three after reading only one source), Summer's Entry #2 (an AI-built file based on an outdated `main` would have deleted Adrian's Task 4 changes), and Adrian's Entry #4 (Codex found and correctly attributed the $2.7B vs. $2.3B discrepancy). These are exactly the kind of real examples the rubric asks for.

The log is raw material, not the reflection. No points beyond preparation can be given until the reflection is written.

---

### Strengths

1. **Research rigour and source discipline.** Thirty-five numbered sources, mostly primary (government releases, LEGISinfo, Statistics Canada, the strategy PDF), with a citation on every factual sentence and an explicit record of how conflicting figures were resolved. The key numbers I checked are correct. This is well above what is expected in an introductory course.
2. **Transparent, verified use of AI.** The AI usage log and prompt log record the tool, the prompt, the accuracy, how it was checked, and what went wrong — including cases where the AI was wrong and the students caught it. This is the habit the course is trying to build.
3. **A strong, audience-centred framing and discussion question.** The video opens and closes on the same concrete scenario (AI screening a student's job application), which makes a policy topic personal and gives the closing question real weight.

### Areas for improvement

1. **Finish the AI evaluation and the reflection.** Run Model 2 with the same prompt and rubric on the same commit, save the full prompt and response in `ai-model-2.md`, then write every section of `reflection.md`, using the examples already in the AI usage log. These two items are worth up to about 37 more points.
2. **Make collaboration two-way and keep tracking current.** Summer should formally review Adrian's PRs (and the reverse), avoid merging PRs without a review, open Issues for remaining work, and update `PROJECT-STATUS.md` so it matches the repository (README, slides, and video are done). Reply to at least one other group's discussion question if required.
3. **Make the video easier to follow and include both members.** Use the medium script or cut a few statistics, explain terms such as "cash basis" and the six pillars in plain words, introduce the strategy before its targets, and mention that adoption rose from 12% to 19%. If the single-presenter exception was not formally granted, have Adrian narrate part of the video (for example, the research or regulation section).

### Additional constructive feedback

- **Address AI authorship directly in the reflection (B4).** Much of the repository was produced by AI agents under your direction. Explain what each of you decided, checked, or changed by hand. This turns a possible weakness into evidence of good judgment.
- **Get the instructor exception in writing.** If Professor Wong allowed one presenter, link or quote that approval (for example, in Discussion #4 or the README) so a grader can verify it.
- **Compare this grade critically in A4.** Do not simply accept it. For example, you may argue that Category 2 should be higher because your PR and Discussion process is far beyond typical, or that the participation deduction should be removed. Disagreeing with evidence is part of the assignment.
- **Small fixes:** tick the boxes in Issue #7; either use `media-assets/` or remove it from the README table; consider adding chapters or a short description with sources to the YouTube video.

### What the grade would look like when finished

This is a projection, not a grade. If Model 2 and the reflection are completed to the same standard as the research, and the GitHub housekeeping above is done:

| Category | Now | Likely when complete |
|---|---|---|
| 1. Content & Presentation | 20 | 20 (22–23 if the instructor exception is confirmed) |
| 2. GitHub Collaboration | 20 | 22–23 |
| 3. AI Evaluation Setup | 11 | 22–24 |
| 4. Reflection Quality | 3 | 20–24 |
| **Total** | **54** | **about 84–94** |

### Sources used to fact-check

- Prime Minister of Canada, June 4, 2026 launch release — https://www.pm.gc.ca/en/news/news-releases/2026/06/04/prime-minister-carney-launches-ai-all-canadas-new-national-artificial
- ISED, *Overview of Canada's National AI Strategy: AI for All* — https://ised-isde.canada.ca/site/ised/en/artificial-intelligence-ecosystem/overview-canadas-national-artificial-intelligence-strategy
- Statistics Canada, *The Daily*, May 27, 2026 — https://www150.statcan.gc.ca/n1/daily-quotidien/260527/dq260527a-eng.htm
- Angus Reid Institute, June 2026 AI policy and data centre survey — https://angusreid.org/wp-content/uploads/2026/06/2026.06.01_AI_Policy_data_centres.pdf
