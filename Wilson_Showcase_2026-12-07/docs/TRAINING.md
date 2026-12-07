# Wilson — Training and Learning (planned)

The training section is a natural extension of Wilson’s bot/artifact pipeline.

The idea: the user asks for a course or a learning plan; the agent delegates
research, structure and material preparation to bots; the user studies with the
agent and builds projects through the PC bridge.

Status: **planned**. The building blocks exist; the course product does not.

---

## 1. User story

> “I want to learn applied AI for home automation in four weeks. Build me a course,
> prepare the materials, and study with me.”

Wilson:

1. Clarifies the goal, level, time budget and preferred format.
2. Delegates research to a research bot.
3. Delegates structure to a curriculum bot.
4. Delegates lesson drafts and exercises to a writer bot.
5. Delegates review to a critic bot.
6. Assembles a course: modules, lessons, exercises, projects, sources.
7. Schedules study sessions and checks progress.
8. Uses the PC bridge for hands-on projects.
9. Optionally produces video scripts or slides.

---

## 2. Why Wilson can do this

| Building block | What exists |
|---|---|
| Task board | Agent tasks with schedules, reports and approvals |
| Bots | Delegation, groups, durable runs and artifacts |
| Artifacts | Research reports, specs, code reviews, price analyses |
| PC bridge | Sessions, bots, artifacts, calls |
| Memory | Owner-approved preferences and progress |
| Honest reporting | “Not verified” sections, sources, failures |

The missing pieces are a course schema, a lesson player, progress tracking and a
video pipeline. The hard infrastructure — delegation, artifacts, tasks, memory — is
already there.

---

## 3. Course pipeline

```mermaid
flowchart LR
    Ask[User asks for a course] --> Plan[Curriculum plan]
    Plan --> Research[Research bot]
    Research --> Structure[Curriculum bot]
    Structure --> Write[Lesson writer]
    Write --> Review[Critic / fact-check]
    Review --> Course[Course artifact]
    Course --> Study[Study sessions]
    Study --> Project[PC bridge project]
    Project --> Feedback[Progress + adaptation]
    Feedback --> Plan
```

---

## 4. What a course artifact contains

- goal and prerequisites;
- modules and lessons;
- learning outcomes;
- exercises and checkpoints;
- sources and further reading;
- a project brief;
- estimated time;
- “what is not covered” / honest gaps.

The same artifact system that produces a market report can produce a course.

---

## 5. Video and slides

Planned options:

- lesson scripts → slides → video;
- screen recordings with the agent as narrator;
- generated diagrams and examples;
- a “study with me” mode on the tablet.

Video generation is not shipped. The first version should be text + exercises +
sources, then slides, then video.

---

## 6. Study with the agent

- The agent asks questions, not just answers.
- It tracks what the user has completed.
- It adapts the next session to the user’s progress.
- It can open the PC bridge for a real project.
- It records “what was verified” and “what is still unclear”.

---

## 7. Risks and quality

- Hallucinated facts → require sources and a review step.
- Course bloat → a fixed schema and time budget.
- Passive reading → exercises and projects.
- Privacy → learning data stays local unless the user opts in.
- Overpromising → “course” is an artifact, not a degree.

---

## 8. Roadmap

| Step | Status |
|---|---|
| Course schema and artifact format | Planned |
| Research → curriculum → lesson pipeline | Planned |
| Study sessions and progress | Planned |
| PC bridge project work | Planned |
| Slides / video pipeline | Later |
| Multi-user learning profiles | Later |

The training section is not a separate product. It is the bot/artifact pipeline
applied to learning — which is exactly why it fits Wilson.
