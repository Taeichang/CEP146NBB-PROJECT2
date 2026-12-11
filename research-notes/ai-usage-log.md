# AI Usage Log

A record of every time we used AI during research, writing, fact-checking, and editing.
We will use these entries as real examples in `reflection.md` (sections B2 and B3).

**How to add an entry:** Copy the template below and paste it under **your own section**.
Add new entries to the bottom of your section only — this helps prevent merge conflicts.

---

## Template

<!--
#### Entry #__ — [Name], [Date]
- **AI tool:**
- **What I asked:**
- **What the AI answered:** (brief summary)
- **Accuracy:** ✅ Correct / ⚠️ Partly correct / ❌ Incorrect
- **How I verified it:** (source used for comparison)
- **Notes:**
-->

---

## Adrian's Entries

#### Entry #1 — Adrian, December 4, 2026
- **AI tool:** Claude (Opus 5.5) in Claude Code, using web search and page fetching
- **What I asked:** Find our chosen topic in the GitHub Discussions, read the main reference link, and write a research plan.
- **What the AI answered:** Found the topic in Discussion #8 (Canada's "AI for All", June 4, 2026) and wrote the plan in issue #10. The plan said our proposal was wrong to describe "six pillars" because the PM's release lists three.
- **Accuracy:** ⚠️ Partly correct
- **How I verified it:** Compared against ISED's strategy document and Minister Solomon's June 5, 2026 release, which both list **six** pillars (grouped under three priorities). Our original "six pillars" was right; the AI's correction was wrong because it only read one source.
- **Notes:** Good example for reflection B3. The AI drew a conclusion from a single source. Checking the official strategy document fixed it.

#### Entry #2 — Adrian, December 4, 2026
- **AI tool:** Claude (Opus 5.5) in Claude Code, using web search and page fetching
- **What I asked:** Research the background, timeline, key facts, people, social impact, criticism and future outlook, using only facts with sources, and draft `research-notes.md` and `SOURCES.md`.
- **What the AI answered:** Gathered 22 sources (government releases, the strategy PDF, LEGISinfo, news and expert commentary) and drafted the notes with a citation for every fact.
- **Accuracy:** ⚠️ Partly correct (needs Summer's review)
- **How I verified it:** Key figures (targets, funding amounts, dates) were cross-checked between at least two sources where possible, e.g. the strategy PDF and Baker McKenzie for the $500M, $700M, $50M and $200M amounts. Items that did not match or could not be confirmed were moved to "Open Questions" in the notes.
- **Notes:** The AI found several small mismatches between sources: "over 11,000" vs "over 11,300" consultation participants; February 2 vs February 5, 2026 for the consultation summary; the reported "$2.3 billion" total does not appear on the official pages. One law firm page also gave a different introduction date for Bill C-27 than expected, so that date was left out.

#### Entry #3 — Adrian, December 4, 2026
- **AI tool:** Claude (Opus 5.5) in Claude Code
- **What I asked:** Check the AI's own draft for claims that were not backed by a source.
- **What the AI answered:** It removed an unsourced job title for Michael Geist and a general claim that "supporters see it as a long-needed plan", replacing it with a cited industry reaction.
- **Accuracy:** ✅ Correct
- **How I verified it:** Checked that every remaining sentence in the notes has a numbered citation that appears in `SOURCES.md`.
- **Notes:** Even when told to use only sourced facts, the AI added small unsourced details in its first draft.

#### Entry #4 — Adrian, December 10, 2026

- **AI tool:** OpenAI Codex, using web search, Git, and the GitHub CLI.
- **What I asked:** “Review the repository and the research files. Create and work in a separate repository. Review PROJECT-STATUS.md and start working on task 2. Research Review. Make sure everything in the research is accurate, and contains real information. Complete every step from task 2, assign me to the task, and update the progress as you move.  Do not touch ai-usage-log.md. Commit and push often, at the end create a PR review. Start immediately.”
- **What the AI answered:** Codex fact-checked and proofread the research notes, resolved all six open questions, and updated `SOURCES.md` and `PROJECT-STATUS.md`. It assigned me [Issue #15](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/15), pushed four commits to a separate fork, and opened [draft PR #16](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/16). It posted its verification as a review comment and requested Summer’s review.
- **Accuracy:** ✅ The key corrections were supported by the cited sources. Summer’s review is pending.
- **How I verified it:** Codex checked all 35 citations against `SOURCES.md`. It confirmed the consultation summary was online by February 2 using the [House committee transcript](https://www.ourcommons.ca/documentviewer/en/45-1/SRSR/meeting-22/evidence) and checked the 68% data centre opposition figure against the [original Angus Reid Institute survey](https://angusreid.org/ai-regulation-canada/).
- **Notes:** Good example for reflection B2. Codex found that [Budget 2026](https://budget.canada.ca/2026/report-rapport/chap5-en.html) describes $2.7 billion in initial cash-basis investment, while [The Globe and Mail’s launch coverage](https://cfa.ca/ottawas-ai-strategy-includes-more-than-2-3-billion-for-training-adoption-and-startups/) reported more than $2.3 billion in new spending. The revised notes label and attribute each figure.

#### Entry #5 — Adrian, December 10, 2026

- **AI tool:** OpenAI Codex, using Git and the GitHub CLI.
- **What I asked:** “Create and work in a separate repository. Start working on task 4 from PROJECT-STATUS.md. Create a separate file for the script and make sure the information is accurate and taken from the research file. Ensure the script is roughly 2:30-3:00 minutes long assuming a medium pace voiceover. Create another script for a fast paced voiceover with a bit more details. Assign me to the task and update the progress as you move. Do not touch ai-usage-log.md. Commit and push often, at the end create a PR review. Start immediately.”
- **What the AI answered:** Codex worked in a separate clone of my fork and drafted two scripts from the verified research notes. It estimated the medium script at **2:41** at 145 words per minute and the more detailed fast script at **2:44** at 175 words per minute. It assigned me [Issue #17](https://github.com/Taeichang/CEP146NBB-PROJECT2/issues/17), updated `PROJECT-STATUS.md`, posted the shared closing question in [Discussion #18](https://github.com/Taeichang/CEP146NBB-PROJECT2/discussions/18), and opened [draft PR #19](https://github.com/Taeichang/CEP146NBB-PROJECT2/pull/19) for Summer’s review.
- **Accuracy:** ✅ Codex checked the script claims against the research notes. The runtimes are estimates based on word count and speaking pace.
- **How I verified it:** Codex matched the scripts’ citations to `research-notes.md` and `SOURCES.md`. It checked that the adoption and jobs figures were described as government targets and that both scripts ended with the exact question posted in Discussions.
- **Notes:** The medium script has 370 spoken words and the fast script has 455. Both estimates include eight seconds to display the closing question. After my follow-up on Issue #17, Codex reassigned it to Summer and updated both scripts so she reads the full voiceover.

---

## Summer's Entries

#### Entry #1 — Summer, December 7, 2026
- **AI tool:** Claude (Opus 5.5) on claude.ai, connected to our GitHub repository
- **What I asked:** Create a markdown checklist of what we have done and what is left, based only on existing data and the project rubric. Assign names only to completed tasks, put the file on a separate branch, and open a pull request for human approval. (Full prompt: `prompt-log.md`, Summer's Prompt #1.)
- **What the AI answered:** It read the repository files, commit history, Issues, Pull Requests, and the rubric, then wrote `PROJECT-STATUS.md`. It also flagged two open items: PR #12 comes from an already-merged branch and may conflict with `main`, and Issue #7's task list was left unchecked.
- **Accuracy:** ⚠️ Partly correct
- **How I verified it:** Opened PR #12 on GitHub and confirmed it shows a merge conflict in `research-notes/ai-usage-log.md`. [ ] Still to check: the completed tasks and links in `PROJECT-STATUS.md` against each Issue and PR page.
- **Notes:** The AI could not finish the whole task. GitHub refused its push (403 error), so it could not push the branch or open the pull request. I committed, pushed, and opened PR #13 myself. It also could not open our GitHub Discussions, so the Discussion #3 and #8 entries in the checklist only use what Issue #10 says about them, with no author names. Good example for reflection B3: the AI was honest about what it could not access instead of guessing.

#### Entry #2 — Summer, December 10, 2026
- **AI tool:** Claude (Opus 5.5) on claude.ai, connected to our GitHub repository
- **What I asked:** Pull and review the latest updates, work in a separate branch, update Task 1 and Task 3 in `PROJECT-STATUS.md`, assign the members who worked on each task, then commit, push, and open a PR. (Full prompt: `prompt-log.md`, Summer's Prompt #2.)
- **What the AI answered:** It reviewed the new commits, Issues, and PRs, then updated Task 1 and Task 3 on the `docs/task-1-3-status` branch. It marked the PR #12 review (Summer and Adrian) and Summer's log entry and prompt (PR #14) as done. It left three items unchecked because the repository showed they were not finished: Issue #7's checkboxes are still empty, the "Adrian's Prompts" section of `prompt-log.md` is still empty, and AI logging is ongoing.
- **Accuracy:** ⚠️ Partly correct
- **How I verified it:** Ran `git log --oneline b12ffdd..main -- PROJECT-STATUS.md` and found three newer commits from Adrian (Task 4 updates). The AI then rebuilt the file on the latest `main` (`ee6870f`). I checked with `git diff --stat` that only `PROJECT-STATUS.md` changed and that Adrian's Task 4 changes were kept.
- **Notes:** The AI could not finish the whole task again. GitHub refused its push (403 error), so I committed, pushed, and opened PR #20 myself. Its first version of the file was based on an older `main`, and replacing the file with it would have deleted Adrian's Task 4 updates. Checking the commit history before replacing the file caught this. Good example for reflection B3: always check for newer changes before overwriting a shared file. Good example for B2: the AI did not mark tasks as done without evidence, even though I asked it to check them.

#### Entry #3 — Summer, December 10, 2026
- **AI tool:** Claude (Opus 5.5) on claude.ai, using the built-in PowerPoint (pptx) skill
- **What I asked:** Pull the latest updates, work in a separate branch, and create a simple, minimalistic PowerPoint that matches the script, with "CEP146" on every slide, member names with student ID placeholders on the first and last slides, a reference slide with every URL used, and credited, copyright-free visuals saved in `presentation-materials/`. (Full prompt: `prompt-log.md`, Summer's Prompt #3.)
- **What the AI answered:** It built a 10-slide deck (`presentation-materials/ai-for-all-slides.pptx`, plus a PDF copy) that follows `voiceover-script-fast.md` paragraph by paragraph, with the matching script lines in each slide's speaker notes. It made all visuals itself instead of using internet photos: open-source Lucide icons (ISC License) and two native PowerPoint charts built from our cited data (19% vs. 60% business AI adoption; 68% data centre opposition). It saved a copy of every icon in `presentation-materials/images/` and listed each reference URL and license in `presentation-materials/image-credits.md`. Each slide cites its sources with the same numbers as `SOURCES.md`.
- **Accuracy:** ⚠️ Needs my review
- **How I verified it:** Opened the deck in PowerPoint and reviewed every slide against the script. I added our full names and student IDs on the first and last slides, then re-exported `ai-for-all-slides.pdf` from PowerPoint so the PDF matches the edited deck.
- **Notes:** The deck matches the **fast** script. Slides 4, 5, and 7 include figures that only the fast script reads aloud (19% adoption, $2.7B, $200M, the supercomputer, 11,300+ participants, 68%), so they would need changes if we record the medium script. The AI added two details that are in our research notes but not in the script: the bill numbers (C-36, C-34) on slide 8 and the full names of the six pillars on slide 3. The reference slide uses 8 pt text so all 14 references fit on one slide. I filled in the student IDs myself, so the slides no longer have placeholders.
