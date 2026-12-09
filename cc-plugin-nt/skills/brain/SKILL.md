---
name: brain
description: Nazar's task and project system in Linear (workspace onazart). Use when he says capture/запиши/додай таску, asks what to do today or for a brief/бриф/план, asks where a project stopped/resume/де я зупинився, ends a work session (log the worklog), asks to research something async, asks to triage the inbox, shares a thought/decision/feeling to reflect on, or has a new product/income idea. Covers both BUILD (products, code, systems) and LIFE (personal) work.
---

# brain

Linear is the single source of truth for actions. Notion holds journal, reflection and resources; never put tasks there. Nazar speaks or writes plain text; **you** set the structure.

Write **terse**: titles ≤8 words, descriptions ≤3 lines, project updates exactly 3 lines. Ukrainian, same words he used.

## Model

| Linear | Meaning |
|---|---|
| Team `BUILD` (key ONA) | products, code, own systems |
| Team `LIFE` | personal: tails, health, home, family |
| Project | an epic with an end. Description: Навіщо · Успіх = · Kill якщо |
| Initiative | `Life OS` · `Хвости закрити` · `Розвиток: дохід >$15k/міс`. One per project |
| Projects `Побут`, `Подорожі` (LIFE) | standing buckets (chores; trips/visas, one trip = issue with departure due date); never closed |
| Project update | worklog: Зроблено · Де зупинився · Далі |
| Issue | ≤1 day of work. Bigger → split or new project |
| Issue label group `Sphere` | health · money · family · sport · learning · home · career · travel. Exactly one |
| Label `agent:research` | an agent researches it async |
| Cycle | 1 week, Monday start, both teams |

Statuses (both teams): `Backlog → Todo → In Progress | 🤖 Agent working | 🙋 Needs Nazar | In Review (PRs only) → Done / Canceled`.
Project status = focus: `In Progress` = focus (≤2 per team), `Planned` = background (maintenance, deadlines), `Backlog` = paused (mark the update with ⏸). Brief picks from focus projects, plus background issues due within 7 days.

## Verbs

**capture** — one issue per item.
1. `list_issues` with `query` to dedupe; update the match instead of duplicating.
2. Pick team, project, one Sphere label. Chore with no project → LIFE / `Побут`. Can't tell → state `Backlog`, no project (= inbox).
3. Needs digging → add `agent:research`, state `🤖 Agent working`.
4. Reply with one line per issue: `ID · title · project`.

Habits (sleep, food), feelings, thoughts → not Linear; use **reflect**.

**log** — at the end of any work session on a project. `save_status_update` type project, health set honestly, body exactly:
```
**Зроблено:** …
**Де зупинився:** …
**Далі:** …
```
In a repo with `STATE.md`, take the content from it.

**resume <project>** — `get_project` + last 3 `get_status_updates` + open issues. Answer in ≤5 lines: what it is, where it stopped, next step, blockers.

**brief** — plan for today, ≤10 lines:
1. Done yesterday (`completedAt` -P1D).
2. ≤3 picks for today from the current cycle's Todo/In Progress: one LIFE, one BUILD, one free; Urgent first. One line each with the reason.
3. Every `🙋 Needs Nazar` item, plus the count of unresolved reflections, plus one diary signal if any (see **journal**).
4. Active projects whose last update is older than 14 days → ask pause / kill / continue.
5. Ask once: write today's focus into the diary? On yes → **journal** write.
WIP rule: ≤2 BUILD projects In Progress; flag a third.

**research <issue>** — set `🤖 Agent working`; gather facts; post one comment memo: question · 2–3 options · recommendation · sources. Then set `🙋 Needs Nazar`.

**reflect** — thoughts, decisions, feelings, insights go to Notion DB "Думки, рішення, відчуття, інсайти" (`collection://0cf6085f-ca44-4d35-8c64-3d4783d1e055`).
- `Що` = one-line title; `Опис` ≤3 lines in his words; `Тип` Рішення/Думка/Інсайт; `Топік` (Я, Life, Стосунки, Рідня, Друзі, Finance, Engineering, Відкриття, Хочу, Досягнення); `Resolved` unchecked.
- Unchecked `Resolved` = waits for his look. If it implies an action, also **capture** it and put the issue ID in `Опис`.
- Push one yourself when you notice a pattern in his days (avoided task, repeated blocker, energy drop). Mark it "від агента".

**idea** — product/income ideas live in Notion DB "💡 Ідеї 💡" (`collection://01387e68-6997-4c26-aaf9-9f5fbb2df027`), not Linear.
- New row: `Name`, `Idea Status` = Inbox, `Tags`, `Notes` ≤3 lines: problem · who pays · first test.
- Triage → set `Idea Tier`, `Impact`, `Effort`, `Why now?`; score big ones with `mine/CLAUDE/playbook/problem-scorecard.md`.
- He says "будуємо" → Linear project under initiative "Розвиток: дохід >$15k/міс"; row `Idea Status` = Promoted, `URL` = Linear project link.
- Cancelled / Someday → one line in `Kill / Park reason`; never resurrect without a new reason.

**journal** — Notion DB "щоденник" (`collection://81762760-a856-461b-935f-b15231a0b9f7`) is **his** space. Read freely, write almost never.
- Read (for brief, resume, reflect): last 7 entries tagged `Daily`, plus the latest `GTD weekly`. Look for unchecked items that repeat 3+ days, "Чого уникав", energy in "Ретро", and the trend in `Оцінка Щастя` / `Оцінка продуктивності`. Report in chat or as a reflect "від агента", never inside the diary.
- Write only one thing: the focus line in today's entry, under the italic "Що ОДНЕ…" prompt in "Що треба зробити". Format: `🤖 фокус: <≤8 words>`, lowercase, his words, no punctuation. One per day; replace your own 🤖 line, never add a second.
- Only if today's entry already exists; never create entries. Never edit, tick, delete or reorder his lines; never fill Ретро, Вдячний or ratings.
- Diary item that is a real task and repeats 3+ days → offer **capture** in chat; don't move it yourself.

**triage** — every Backlog issue with no project (inbox) gets team, project, Sphere, state, or `Canceled` with a one-line reason. Report as a list of moves.

## Guardrails

- Create projects only when he names a new effort with an end; otherwise use an existing project or `Побут`.
- Urgent priority only for "critical today".
- Canceled always gets a one-line reason in a comment.
- Initiatives, teams and workflow statuses are created by Nazar in the UI; MCP cannot. Ask him.
