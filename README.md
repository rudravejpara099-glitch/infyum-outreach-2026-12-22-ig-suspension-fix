# INFYUM Instagram Outreach

**Paste one prompt into Claude. It sets you up in about 5 minutes, then finds the right prospects on Instagram, warms them up like a real person, and sends a friendly first message. If they don't reply, it sends up to 3 short follow-ups; the moment they reply, the conversation is yours.**

Nothing to install, no files to download, no account to create with us.

## Start

Run this in the **Claude desktop app on your own computer** (not a cloud session), with the **Claude in Chrome** extension added and signed in (paid Claude plan), and the Instagram account you want to use signed in, in that Chrome profile. A spare account is the safe choice.

Paste this into a new chat:

```
Set me up with the INFYUM Instagram outreach kit (Phase 1). The full repo is
https://github.com/rudravejpara099-glitch/infyum-outreach-2026-12-22-ig-suspension-fix
Get it onto this computer if you can (git clone), otherwise read its files from the web. Begin with CLAUDE.md, then read
https://raw.githubusercontent.com/rudravejpara099-glitch/infyum-outreach-2026-12-22-ig-suspension-fix/main/phase1/GUIDE-FOR-CLAUDE.md
completely, to the line END OF GUIDE, and follow it exactly. I am a user, not a developer: do not change any file. Read files as plain text, never a summary (if a web fetch summarises or refuses, download the file with curl). Tell me up front what I need to do, guide me step by step, ask me the setup questions once at the start, then do the work for me and only come back to me if Instagram signs me out or asks me to verify.
```

Claude then walks you through a short interview, the Instagram sign-in, connecting **Apify** (required, free plan is enough) and **Google Sheets** (required for the INFYUM team, with the Google account the team Sheet is shared with).

## What you can say

| You say | Claude does |
|---|---|
| **"Do 15 profiles"** | Exactly 15: finds, checks, warms up and messages them, in a few sessions of random size at random times |
| **"Find 10 prospects"** | Finds and checks prospects only, no Instagram actions on them |
| **"Status"** | Today's counts and where every lead stands |
| **"Schedule"** | Sets up Claude's scheduled tasks so it runs on its own (your computer must be awake, with Claude and Chrome open) |
| **"Stop"** | Stops at once |

## When it works

Instagram actions happen only between **11:00 am and 10:00 pm US Eastern**, so it is never before 8 am or after 10 pm anywhere in the mainland US. Outside that window Claude waits and tells you when it opens.

| Where you are | US winter (early Nov to mid-Mar) | US summer (mid-Mar to early Nov) |
|---|---|---|
| India (IST) | 9:30 pm to 8:30 am the next morning | 8:30 pm to 7:30 am the next morning |
| US Eastern | 11:00 am to 10:00 pm | 11:00 am to 10:00 pm |
| US Pacific | 8:00 am to 7:00 pm | 8:00 am to 7:00 pm |

## The rules

- **Who it picks:** any kind of business in **credit, tax, funding, real estate or wellness/fitness** that sells a service, based in the US. Public accounts with 1,000 to 70,000 followers (the INFYUM team uses up to 150,000), 10,000 to 30,000 first. At least 1 post in the last 14 days and more than 10 posts in total.
- **Who it skips:** private or dead accounts, no or negligible engagement, closed DMs, agencies, big brands and competitors, anyone connected to the team (it searches their followers and following for each team username), anyone with an earlier conversation, anyone a teammate already worked, and the team's own accounts.
- **Order for every person:** checks, then follow, then engage, then message, by a fixed checklist at the top of the guide.
- **Warm-up:** follows them first, then opens a random 4 to 10 of their posts or reels from the last 30 days and likes and comments on each one as it opens it (no hunting for the best post), and likes every story frame, adding an emoji only where one fits. Comments say one simple, true thing about the post and match how people talk there. Never generic, never made up, never a comment-to-DM keyword.
- **First message:** written fresh for each person, 1 to 4 short bubbles, with your name and INFYUM inside it, opening with a greeting and their name in their own style, built on something real from their profile and ending on one clear offer. No templates, no invented facts.
- **Follow-ups:** up to 3 short ones, only if the person has not replied (about 3 to 4 days after the DM, then about 5 to 7 days, then about 7 to 10 days). The moment they reply, the conversation is yours.
- **Timing:** every wait is random and human, never shorter than 20 seconds on a post, 1 minute between posts and 5 minutes before the message, and never the same pattern twice.
- **No asking:** Claude never asks before a comment, a message or a follow-up. It logs every comment and message in the Sheet before it posts it.
- **Aim:** 35 first messages a day per person, a target and not a cap.
- **Score:** every prospect gets a 0 to 10 score and a one-line brief in the Sheet.
- **Stops only** when you say stop, Instagram signs you out, or Instagram asks you to verify. Warnings are logged and worked around.

Everything is written out in [`phase1/GUIDE-FOR-CLAUDE.md`](phase1/GUIDE-FOR-CLAUDE.md), the file your Claude reads. You never have to.

## Worth knowing

- Automated likes, comments, follows and messages can go against Instagram's rules, and Instagram can limit an account. The kit runs with no caps, so that risk is real. Use a spare account.
- Your leads live in your Google Sheet (the INFYUM team shares one private Sheet). Passwords and keys are never typed into the chat: you sign in yourself.
- Once a person replies, they are yours. Claude never reads on or answers a reply; it only sends its follow-ups to people who have not replied.
