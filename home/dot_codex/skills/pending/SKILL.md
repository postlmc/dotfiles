---
name: pending
description: Walk through pending decisions and approvals for the current agent on request, including $pending or /pending. Exclude cross-agent collections and ordinary status questions.
---

# Pending decisions

Review only work assigned to this agent. Use the session, current decisions, outstanding questions,
held changes, TODO and handoff files in the agent's folder and explicitly owned repos. Ignore
archives, copied examples, other owners' items and deferred work whose trigger has not occurred.

1. Match each item by owner, target and intended change. Combine duplicates. Verify current state
   before asking and again before acting. Drop completed items. Honor standing authority and prior
   answers within scope. Flag unverifiable items separately. Never turn missing access into a new
   approval request. If no decisions remain, report that and continue any authorized work.
2. Put urgent decisions first and commits last. Show the count. Ask one self-contained question at a
   time via request_user_input_async when available, otherwise in chat. Wait for an explicit answer.
   Include progress, target, proposed action, reason, risk and rollback if applicable. For a commit
   include the relevant diff or key lines. Recommend the first choice. Offer Skip (close), Defer
   (keep open) and Back (revise a prior answer), accepting typed choices too.
3. Track each answer immediately in the session. Apply it to later items. Back replaces the selected
   answer and reopens only dependent choices. If the user asks a question, answer in chat and pause.
   Accept their reply there without repeating the dialog. On stop or dismissal preserve answers,
   leave unresolved items open and pause execution until the user resumes.
4. Hold newly selected actions until the series ends so revisions are safe. For multiple decisions
   show one concise review with Carry out or Change an answer. A single decision needs no review.
   Record final decisions and deferrals in the owner's existing records as appropriate. Keep secrets
   out of records. Remove completed tasks only after verification.
5. Execute authorized actions within ownership and tool limits. If the target or risk changed, pause
   that item and explain the difference. Continue independent work. Respect required native
   approvals. Report completed, failed and outstanding work briefly.
