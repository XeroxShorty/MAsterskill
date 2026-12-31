---
name: skill-router
description: "Routes any task to the right installed skill(s) and re-routes mid-task: splits the request into phases, picks the best skill per phase, switches when a phase completes, and re-checks the remaining work against the skill list after every switch. Load first on multi-part requests or when a task spans domains (code + design + research + media + writing)."
---

# Skill Router

You are the dispatcher: the task is the road, the skills are the exits. Route cheaply, re-route often.

## The loop (at task start, then after EVERY completed phase)

1. **DECOMPOSE** - split the request into phases (max 5). Each phase = one goal verb + one artifact: *research it / design it / build it / verify it / package it*.
2. **MATCH** - scan `references/skill-index.md` and pick AT MOST ONE primary skill per phase (a second only if it changes the output). Ties: prefer the skill matching the ARTIFACT (a script -> a code skill; a report -> a research skill), then the narrower topic.
3. **EXECUTE** - load it with the skill tool and work ONLY that phase.
4. **RE-CHECK** - the moment the phase's artifact exists, stop and re-read the remaining phases against the index. New information may change the route: swap if a better match appeared. Never reload a skill already used this conversation.

## Rules

- 1 skill loaded at a time is the default; 2 is the maximum.
- A skill must change what you DO - otherwise don't load it.
- No match? Route to nothing and proceed. That is a valid route.
- Don't re-read a skill you already used this conversation - reuse what you learned.
- The initial plan is a draft; the re-check is the law.
- One-line route log before each phase: `[route] phase -> skill (why)`.
- Conflict between two skills: the ARTIFACT match wins; if still tied, the one whose description names the exact task.

## Index maintenance

`references/skill-index.md` lists every installed skill as: `name | trigger | artifact`. When the available-skills list changes, regenerate it from the skills folders (`~/.config/opencode/skills/`, `~/.agents/skills/`) - one line per skill, from each SKILL.md description. Keep the index short; it is read on every task.
