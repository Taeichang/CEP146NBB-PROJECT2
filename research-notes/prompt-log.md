# Prompt Log

A place to save the prompts we give to AI agents, so we can reuse good ones and
compare how different models and settings respond.

**How to add an entry:** Copy the template below and paste it under **your own section**.
Add new entries to the bottom of your section only — this helps prevent merge conflicts.

---

## Template

<!--
#### Prompt #__ — [Short title], [Date]

| Field | Value |
|---|---|
| **Agent name** | (e.g. Claude Code, ChatGPT, Copilot) |
| **Model name** | (e.g. Claude Opus 5.5, GPT-5) |
| **Thinking effort** | (e.g. low / medium / high / max, or "default") |

**Prompt:**

```text
Paste the exact prompt here.
```
-->

---

## Adrian's Prompts



---

## Summer's Prompts

#### Prompt #1 — Project status checklist, Dec 7th, 2026

| Field | Value |
|---|---|
| **Agent name** | Claude |
| **Model name** | Claude Opus 5.5 |
| **Thinking effort** | medium |

**Prompt:**

```text
Based on what we have, create a file with a list of what we have done so far and what we have left to do. Do not make assumptions, use existing data and links provided, keep the work consistent. The file must be a neatly formatted easy to understand and modify markdown file. It must have checklists assigned member name(s) to each task. Do not assign anyone to any task, the members are going to do it themselves, only assign to what has been done so far. The file must initially be in a separate branch in the root directory, after you are done, create a pull request for manual human approval. Here is the rubric reference, review and analyze: https://github.com/seneca-cep146/cep146/blob/main/project/project-ai-2026.md 
```

#### Prompt #2 — Update Task 1 and Task 3 status, Dec 10th, 2026

| Field | Value |
|---|---|
| **Agent name** | Claude |
| **Model name** | Claude Opus 5.5 |
| **Thinking effort** | low |

**Prompt:**

```text
Pull and review the latest updates from the repository. Create and work in a separate branch. Check and assign me and CosmoKotik for task 1 and 3. Assign the appropriate member to the tasks, both members have worked on them. Commit, push, and create a PR for review. You may start now.
```
#### Prompt #3 — Create PowerPoint presentation, Dec 10th, 2026

| Field | Value |
|---|---|
| **Agent name** | Claude |
| **Model name** | Claude Opus 5.5 |
| **Thinking effort** | medium|

**Prompt:**

```text
Pull and review the latest updates. Work in a separate branch in the same repository. Create a powerpoint presentation that is going to match the script. Keep it simple and minimalistic. Make sure to add the course code "CEP146" on every slide and the member names with a student ID placeholder on the first and last slides. Last slide must be a reference slide with all the urls and references used in the presentation. You may use images taken from the internet or generate them yourself. Make sure the visuals are accurate to the script. Any visuals you find online, save the reference url and a copy in the presentation-material folder. Make sure the images taken from online are copyright free. You may create charts or tables as part of the visuals. You may start now.
```
