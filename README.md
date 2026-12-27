<div align="center">

# 🧹 Schema-First Data Cleaning

### An AI agent skill for cleaning messy tables without silently losing data.

[![Agent Skill](https://img.shields.io/badge/agent_skill-004-blueviolet?style=for-the-badge)](skills/004-schema-first-data-cleaning/SKILL.md)
[![Category](https://img.shields.io/badge/category-data-success?style=for-the-badge)](#what-this-skill-does)
[![Series](https://img.shields.io/badge/series-1_repo_1_skill-orange?style=for-the-badge)](#the-daily-series)
[![Last Commit](https://img.shields.io/github/last-commit/baron23324458/agent-skill-schema-first-data-cleaning?style=for-the-badge&color=orange)](https://github.com/baron23324458/agent-skill-schema-first-data-cleaning/commits/main)
[![Stars](https://img.shields.io/github/stars/baron23324458/agent-skill-schema-first-data-cleaning?style=for-the-badge&color=yellow)](https://github.com/baron23324458/agent-skill-schema-first-data-cleaning/stargazers)
[![Forks](https://img.shields.io/github/forks/baron23324458/agent-skill-schema-first-data-cleaning?style=for-the-badge&color=teal)](https://github.com/baron23324458/agent-skill-schema-first-data-cleaning/forks)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

</div>

---

## ✨ What This Skill Does

Most data-cleaning damage is silent: dates parsed in the wrong locale,
leading zeros stripped from IDs, "N/A" quietly becoming 0, duplicate rows
dropped without a count. The result looks tidy — and is wrong.

**Schema-First Data Cleaning** inverts the order. Declare what each column
*should* be, profile how the actual data violates that, then fix in named
passes with every change logged and counted. Rows that cannot be fixed are
quarantined with reasons, never silently dropped, and the final row count
must reconcile: input = output + quarantined + duplicates removed.

Use it for CSVs, spreadsheets, and JSON tables that need cleaning before
analysis, import, or charting.

## 🚀 How to Use

1. Open [`skills/004-schema-first-data-cleaning/SKILL.md`](skills/004-schema-first-data-cleaning/SKILL.md).
2. Drop that folder into your agent's skills directory, **or** paste the
   `SKILL.md` contents into your agent's instructions/context.
3. Ask for a cleanup — triggers include *"clean this data"*, *"fix this
   spreadsheet"*, *"dedupe these rows"*, and *"prepare this for import"*.

## 🧭 The Workflow at a Glance

1. **Preserve the original** and record the baseline row count.
2. **Declare the schema** per column before touching any value.
3. **Profile** nulls, violations, format variants, and duplicate keys.
4. **Fix in passes** — one named rule at a time, each with a count.
5. **Quarantine** what cannot be fixed, with reasons.
6. **Validate** until the row count reconciles exactly.
7. **Deliver** the cleaned table with its change log.

Full instructions, guardrails, examples, and the quality checklist live in
[`SKILL.md`](skills/004-schema-first-data-cleaning/SKILL.md).

## 🗓️ The Daily Series

This repository is **day 4** of a daily series by
[@baron23324458](https://github.com/baron23324458):

> **One new repository + one new agent skill, every day. No duplicates.**

Each skill gets its own repository so it can be starred, forked, and used
independently. The series registry lives in
[`catalog.json`](https://github.com/baron23324458/agent-skills-daily/blob/main/catalog.json)
in the day-1 repository, so no skill is ever repeated.

| Day | Date | Skill | Repository |
|-----|------|-------|------------|
| 001 | 2026-12-22 | Evidence-First Research | [agent-skills-daily](https://github.com/baron23324458/agent-skills-daily) |
| 002 | 2026-12-23 | Repro-First Debugging | [agent-skill-repro-first-debugging](https://github.com/baron23324458/agent-skill-repro-first-debugging) |
| 003 | 2026-12-24 | Audience-First Drafting | [agent-skill-audience-first-drafting](https://github.com/baron23324458/agent-skill-audience-first-drafting) |
| 004 | 2026-12-27 | Schema-First Data Cleaning | This repo |

## 🤝 Contributing

Improvements to this skill are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 License

[MIT](LICENSE) — use this skill freely in your own agents and products.
A ⭐ star is always appreciated!
