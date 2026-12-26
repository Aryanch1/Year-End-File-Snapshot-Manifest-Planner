---
name: Year End File Snapshot Manifest Planner
description: "Creates a dated snapshot manifest of important files at year end so 2027 starts with a known good archive. Trigger with /year-end-file-snapshot-manifest-planner, or in plain words such as use Year End File Snapshot Manifest Planner for this. Help trigger: /year-end-file-snapshot-manifest-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Year End File Snapshot Manifest Planner

Author: Aryanmouli Cherupalli

Theme: Year-End Wrap-Up and 2027 Planning

Creates a dated snapshot manifest of important files at year end so 2027 starts with a known good archive.

## How to trigger this skill

**Command style**

- `/year-end-file-snapshot-manifest-planner`
- `/year-end-file-snapshot-manifest-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Year End File Snapshot Manifest Planner for this"
- "Creates a dated snapshot manifest of important files at year end so 2027 starts with a known good archive."
- "Run /year-end-file-snapshot-manifest-planner on my details"

**Help style** - hear what this skill does without running it:

- `/year-end-file-snapshot-manifest-planner help`
- "What does /year-end-file-snapshot-manifest-planner do?"
- "What does this skill do?"
- "Explain the Year End File Snapshot Manifest Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. folders that matter
2. where backups live
3. retention needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List critical folders and their sizes and dates.
2. Record which copy is the archive of record.
3. Flag files with only one copy as at risk.
4. Write the manifest with date, locations, and restore steps.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
YEAR END FILE SNAPSHOT MANIFEST PLANNER RESULT
Manifest: <...>
Archive of record: <...>
At risk files: <...>
Restore steps: <...>
```

## Honesty rules

- Never delete originals during archiving; snapshot first, cleanup is a separate decision.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Folders: projects 40 GB on laptop only, photos backed up to cloud, finance folder on external drive.

Output:

```
YEAR END FILE SNAPSHOT MANIFEST PLANNER RESULT
Manifest: Three folders listed with size, date, and location.
Archive of record: Photos cloud copy is archive of record.
At risk files: Projects folder has one copy, flagged at risk.
Restore steps: Restore steps written per folder in the manifest.
```
