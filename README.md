# INFYUM Instagram Outreach

**Paste one prompt into Claude. It sets you up in about 10 minutes, checks that your Instagram account is safe to use, then finds the right prospects, follows them, and sends each one a short, friendly question. If they don't reply, it sends one short follow-up; the moment they reply, the conversation is yours.**

One thing to add: the **Claude in Chrome** extension from Anthropic. No files to download, no account to create with us.

## Start

Run this in the **Claude desktop app on your own computer** (not a cloud session), with the **Claude in Chrome** extension added and signed in (paid Claude plan), and the Instagram account you want to use signed in, in that Chrome profile, together with the Gmail that gets its emails. Use your main or an older account, not a new one.

Paste this into a new chat:

```
Set me up with the INFYUM Instagram outreach kit (Phase 1). The full repo is
https://github.com/rudravejpara099-glitch/infyum-outreach-2026-12-22-ig-suspension-fix
Get it onto this computer if you can (git clone), otherwise read its files from the web. Begin with CLAUDE.md, then read
https://raw.githubusercontent.com/rudravejpara099-glitch/infyum-outreach-2026-12-22-ig-suspension-fix/main/phase1/GUIDE-FOR-CLAUDE.md
completely, to the line END OF GUIDE, and follow it exactly. I am a user, not a developer: do not change any file. Read files as plain text, never a summary (if a web fetch summarises or refuses, download the file with curl). Tell me up front what I need to do, guide me step by step, ask me the setup questions once at the start, then do the work for me and only come back to me if my account is not safe to use, or if Instagram shows a warning, signs me out or asks me to verify.
```

Claude first shows you the whole plan and what it needs from you, then takes you through 7 steps, one at a time: the Claude in Chrome extension, a short interview, the Instagram and Gmail sign-in, the account safety check, connecting **Apify** (required, free plan is enough) and **Google Sheets** (required for the INFYUM team, with the Google account the team Sheet is shared with), and the first run. In every later chat it opens with today's plan.

**The next day:** say "go" in the same chat, or open a new chat and paste the same text again. Claude finds you in the Sheet and skips the setup.

## What you can say

| You say | Claude does |
|---|---|
| **"Go"** | Today's number of people: finds, checks, follows and messages them, in sessions of random size at random times |
| **"Do 3 profiles"** | Exactly 3, but never more than today's number |
| **"Safety check"** | Checks your account again, or helps you restart after a warning |
| **"Find 10 prospects"** | Finds and checks prospects only, no Instagram actions on them |
| **"Status"** | Today's counts, the reply rate this week and where every lead stands |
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

- **Who it picks:** any kind of business in **credit, tax, funding, real estate or wellness/fitness**, based in the US. Only the industry matters, not the business model. Public accounts with 1,000 to 70,000 followers (the INFYUM team uses up to 150,000), 10,000 to 30,000 first. At least 1 post in the last 14 days and more than 10 posts in total.
- **Who it skips:** private or dead accounts, no or negligible engagement, closed DMs, big brands and competitors (marketing, web and funnel agencies), anyone connected to the team (it searches their followers and following for each team username), anyone with an earlier conversation, anyone a teammate already worked, and the team's own accounts.
- **Account safety check first:** at most 3 Instagram accounts on one internet connection and on one computer, one Chrome profile per account, a real and complete profile with at least 9 posts, and two-factor login. A new account gets 3 weeks of normal use by hand first. For more than 3 accounts, a proxy and an anti-detect browser are optional; you set them up yourself. Nothing happens on Instagram until the account is ready.
- **Slow start:** 2 first messages a day, then 4, 6, 10, 15, 20, 25 and 30, one step up after 7 full days. Above 30 only when more than 15% reply. The day's number is a maximum. Messages you send by hand are not counted.
- **Stops at the first Instagram warning:** the account rests for at least 3 days, you find and fix the cause together, and it starts again at 2 a day.
- **Email check, twice in every run:** at the start and at the end Claude looks in your Gmail for a warning from Instagram. It only reads mail from Instagram, and stops if it finds one.
- **Order for every person:** checks, then follow, then a wait, then the message, by a fixed checklist at the top of the guide.
- **Only a follow before the message:** no likes, no comments, no reactions. Claude watches their current story once, if there is one, and reads their recent posts, so that the message is about something new and true.
- **First message:** two short bubbles, written fresh for each person: something real about them and one easy question, then one thing you noticed that could work better for them. No offer, link, emoji, name or company. No templates, no invented facts.
- **Follow-up:** one short one, only if the person has not replied after 3 to 4 days. Never a second. They have no daily limit of their own; the oldest go first. The moment they reply, the conversation is yours, and you make the offer by hand.
- **Timing:** every wait is random and human, never shorter than 1 minute between people and 5 minutes between the follow and the message, and never the same pattern twice.
- **No asking:** Claude never asks before a message or a follow-up. It logs every message in the Sheet before it sends it.
- **Reply rate this week:** at the end of every run Claude writes it in your row on the `Team` tab, for example `9% (2 of 22)`: of the people first messaged in the last 7 days, how many replied. Put `yes` in `replied` when you see a reply, or it is not counted.
- **Score:** every prospect gets a 0 to 10 score and a one-line brief in the Sheet.
- **Stops** when you say stop, Instagram shows a warning, signs you out or asks you to verify, or the day's number is reached.

Everything is written out in [`phase1/GUIDE-FOR-CLAUDE.md`](phase1/GUIDE-FOR-CLAUDE.md), the file your Claude reads. You never have to.

## Worth knowing

- Automated follows and messages can go against Instagram's rules, and Instagram can limit an account. The safety check, the slow start and stopping at the first warning lower that risk. They cannot make it zero.
- If you made a scheduled task before 23 December 2026, delete it and let Claude make a new one: the old one has the old rules in it.
- Your leads live in your Google Sheet (the INFYUM team shares one private Sheet). Passwords and keys are never typed into the chat: you sign in yourself.
- Once a person replies, they are yours. Claude never reads on or answers a reply; it only sends its one follow-up to people who have not replied.
