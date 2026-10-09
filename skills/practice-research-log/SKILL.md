---
name: practice-research-log
description: Create, validate, and summarize evidence-based practice research logs when a team member finishes a work session, prepares for a weekly meeting or stage gate, or submits a pull request. Use only with user-provided facts and evidence; never invent hours, outputs, experiments, decisions, or links.
---

# Practice Research Log

## Purpose

Turn verified work facts into a personal Markdown log and the corresponding weekly summary, blocker list, evidence-link check, and human-confirmation list. The skill supports P1-P6 individually; it does not replace a member's own judgment or sign-off.

## Non-negotiable rules

- Never invent planned or actual effort, completed work, experiments, results, decisions, risks, commits, issues, or evidence links.
- If a required field is missing, write `待补充` or `待核验`; do not infer it.
- Keep planned effort, actual effort, and remaining effort separate.
- Distinguish facts, decisions, hypotheses, observations, and unverified claims.
- Before writing into the repository, show the generated draft and request explicit confirmation from the member.
- P6 may audit, index, remind, and report missing fields, but must not write or approve another member's personal log.
- Never put real consultation records, names, contact details, medical records, identifiable audio/video, API keys, server credentials, or unauthorized data into the log.

## Inputs

Collect only what is needed:

- member ID: P1-P6;
- date and time zone;
- task or Issue ID and task title;
- work content;
- planned effort in planning units, plus actual effort if recorded;
- status: not started, in progress, blocked, review, completed, or paused;
- output files and their relative repository paths;
- evidence links: commit, pull request, Issue, document, experiment artifact, or meeting record;
- problems and decisions;
- risks and whether assistance is needed;
- next step and owner;
- manual confirmation status: pending or confirmed.

## Workflow

1. Identify the member, date, task, and requested output level: session log, weekly summary, stage review, or PR evidence pack.
2. Check the inputs for missing evidence and inconsistent status. Mark missing fields instead of filling them.
3. Draft the appropriate Markdown using the templates in `references/templates.md`.
4. Generate four companion views when requested: personal log, weekly summary, blocker list, and manual confirmation list.
5. Validate evidence links only by checking whether the supplied link or path was actually provided and is syntactically recognizable. Do not claim that a link is valid unless access was verified.
6. Present the draft in chat or a temporary working area. Ask the member to confirm or correct it.
7. After confirmation, write the approved log under the repository path `records/worklogs/<member>/<YYYY-MM-DD>.md`.
8. Update the weekly index only after the member log exists. P6 audits the index; P6 does not create or rewrite the member's content.

## Output contract

Every generated record must contain:

- source provenance: who provided the facts and when;
- task and effort information;
- concrete outputs and evidence links;
- blockers, decisions, and risks;
- next action and downstream consumer;
- `待补充` and `待核验` markers;
- a manual confirmation line.

## References

- `references/templates.md`: daily, weekly, experiment, meeting, decision, and risk templates.
- `references/agent-prompts.md`: copyable P1-P6 agent prompts and the common confirmation gate.
