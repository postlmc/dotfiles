---
name: pending
description: Run through every open decision and approval for this agent or repo, one question dialog at a time, then carry out what was approved. Use when the user types /pending, or asks to go through open decisions, pending approvals, or everything that is waiting on them.
---

# Pending

Clear everything that waits on the user, one question at a time.

## Step 1: Gather

Collect every open item from:

- `TODO*.md` and `HANDOFF*.md` in the current folder and in each repo its owner owns. Find the repos
  the way `repo-status` does: from the folder's `AGENTS.md` or `CLAUDE.md`, never by searching the
  disk. Skip `_cruft/`.
- Questions already put to the user in this session that have no answer yet.
- Work held for an approval, including uncommitted and unpushed changes of your own.

Ask only for the agent this session runs as. Leave out items that another agent owns, such as a row
with that agent in an owner column or an item with its `@name`: that agent asks about them in its
own series.

Leave out items the user parked, unless what they wait for has happened. Leave out items recorded as
deliberate, and items already settled in the Current section of `DECISIONS.md`.

## Step 2: Sort

Do these without asking, and report them at the end: anything a standing rule, an approved plan or
an earlier answer already covers.

Ask only about:

- a choice that no rule settles
- a permanent deletion that can't be undone
- secrets, such as revoking one or naming the password manager item that holds it
- creating or publishing a repo
- a change that risks an outage
- anything else that the rules in force say needs the user's approval

Check the facts before you ask: is the file still in use, does the branch still exist, is the item
still open? Drop an item that the check settles.

Order: secrets and urgent items first, then list order. Commits and pushes come last, with one
question per commit. Put the diff in the question, or its key lines if the diff is too long.

If nothing is left to ask, say so and stop.

## Step 3: Ask

Say how many questions there are. Then send one `AskUserQuestion` call per item, with one question
in it, and wait for the answer before the next. Put everything the user needs to answer in the
question itself. Never point to earlier text, a label such as "(a)", or a file the user would have
to open:

- the item number and count, such as "3 of 9"
- the path or target
- what you would do, and why in one sentence
- what can't be undone, if anything

Put the recommended choice first and mark it "(Recommended)". Give at most two actions plus:

- **Skip:** don't do it, and close the item.
- **Defer:** leave it open for later.
- **Back:** from the second question on, ask the previous question again. The new answer replaces
  the old one. Ask again any later question that the new answer changes, and keep the other answers.

The dialog holds four choices. If that isn't enough, leave out Skip and say in the question that the
user can type "skip". A typed "back" always works too, also with a number, such as "back to 2".

Carry out nothing during the series, so going back is always safe.

If the user types their own answer, take it into account before the next question. It may change or
settle later items. If it is a question, answer it, then ask the item again.

After the last question, ask one review question that lists every item with its answer. Give two
choices: **Carry out**, and **Change an answer**, which asks for the item number, asks that question
again and then shows the review again. Leave the review out if there was only one question.

If the user presses Esc or says stop, end the series without the review. Items not answered stay
open, and the answers already given still count.

## Step 4: Record

- A choice, or a declined option: a dated entry in the folder's `DECISIONS.md`, under Current. Move
  an entry it replaces to Superseded.
- Deferred: the item stays in, or goes into, `TODO.md`.
- A plain approval needs no entry. Remove the item from its TODO once it is done.

If the folder has no `DECISIONS.md`, follow the repo's own convention, or ask where decisions go.

## Step 5: Carry Out

Do what was approved, and only that. If a step turns out to differ from what the question said, stop
that step and tell the user. After a stop, ask before you start on the approved items.

Finish with a short report: what was done, what failed, what is still open. If the folder's rules
name an agent that collects status, send it one line as well.
