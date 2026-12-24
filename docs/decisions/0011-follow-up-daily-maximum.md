# 0011: Follow-ups have a daily maximum

Date: 2026-12-24 · Status: chosen by Claude after the owner left the choice to it

## Context
Follow-ups had no limit of their own (0010). After a rest, an account restarting at 2 first messages a day could send every overdue follow-up on the same day, for example 40.

## Decision
- At most as many follow-ups a day as the day's number of first messages (4.5). They are counted apart: at 2 a day, up to 2 first messages and up to 2 follow-ups.
- Oldest first message first; the rest wait. Unused room is not carried over.

## Changes
0010: a follow-up still does not count toward the day's number, but is no longer unlimited.

## Not from the video
This is our own choice.

## Consequences
After a rest a long list can take many days to clear, and some follow-ups go out later than 3 to 4 days.
