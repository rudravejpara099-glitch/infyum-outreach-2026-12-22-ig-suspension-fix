# 0015: Guided start, Chrome extension first, reply rate this week

Date: 2026-12-26 · Status: owner's decision

## Context
The owner wants the session to lead the user (the plan, what to do first, what is needed, here we go), the Claude in Chrome extension to be a clear part of the setup because nothing works without it, and the reply rate of this week in the Sheet.

## Decision
- The setup opens with the whole plan and what is needed, then goes through 7 numbered steps, one at a time (2, 2.1). Step 1 is the Claude in Chrome extension.
- Every later chat opens with today's plan (3). It is not a question and asks for no approval.
- At the end of every run Claude writes the reply rate of the last 7 days in `reply_rate_week` in its own `Team` row and in the `Activity Log` (6). It adds that column header once if it is missing.

## Our own choices
- "This week" is the last 7 days, not Monday to Sunday.
- It is a value Claude writes, not a formula, so it changes no existing formula and needs no manual edit of the Sheet.
- It does not decide the daily level. That still uses people who replied or already got their follow-up, because a fresh message had no time to be answered.
