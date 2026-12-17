---
name: catch-up
description: 'Trigger this if the user says ''catch up'' or ''catch me up''.'
disable-model-invocation: true
---

# Catch Up

Get the user back into flow on an existing session with minimal cognitive load,
or wrap it up if the work is no longer needed.

A "catch up" request authorizes inspecting the current workspace to refresh
session context and cleaning up session-started temporary resources if the work
is dropped.

## 1. Check if the work is still needed

Inspect the current workspace, relevant files, and session history to verify
what changed since the last interaction:

- Was the task already completed or solved elsewhere?
- Does the problem still exist (not fixed, removed, or obsoleted by newer
  changes)?
- Is it still relevant enough to deserve the user's attention?

Choose **DROP** only when the evidence is clear. Choose **CONTINUE** when the
work is still needed or when dropping is a borderline call.

## 2A. DROP — clean up and report

1. **Clean up:** Stop session-started processes and temporary resources (dev
   servers, watchers, tunnels, preview processes, temp databases/files)
   strictly by recorded handle (task ID, PID after checking its command line,
   or exact resource name) — never by port, process name, or pattern. Leave
   shared data, unhandled items, and user-owned edits untouched and note them.
2. **Report:** Post a brief plain-English note explaining why the work is no
   longer needed, what was cleaned up, and anything left untouched.

## 2B. CONTINUE — refresh context and summarize

1. **Bring session up to date:**
   - Re-read the relevant files and check for workspace changes since the
     session paused (changed APIs, invariants, or deleted/moved paths).
   - If the goal still holds but the previous approach no longer fits, do not
     force changes — note the smallest credible adjustment in the summary.
   - Leave user-owned in-progress edits untouched.
   - Run focused checks or tests for the touched area if needed to verify
     current status.
2. **Summarize in plain English:** Keep it simple so the user can scan it in
   15 seconds (no raw logs or line-by-line play-by-play):
   - **What this is:** one sentence on the goal or problem and why it still
     matters.
   - **Where it's at:** what's done, what changed since last time, and current
     status.
   - **What's left:** 1–3 bullets on actual blockers or remaining work.
   - **Next step:** one concrete action or single decision, recommendation
     first.
