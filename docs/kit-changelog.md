# Phase 1 kit changelog

Every change to `phase1/GUIDE-FOR-CLAUDE.md`, newest first. Added by `npm run kit:lock`; do not edit by hand.

## 2026-12-26.2

Someone already set up skips the setup in a new chat; safety check steps get their own names; Gmail sign-in is asked for in step 3

## 2026-12-26.1

Setup opens with the plan and leads through 7 steps, Claude in Chrome first; every chat opens with today's plan; reply rate this week goes in the Sheet

## 2026-12-25.1

Claude watches the prospect's current story once after the follow, to write about something new; still no likes, comments or reactions

## 2026-12-24.8

Clearer safety gate wording; the welcome says the Gmail sign-in is needed

## 2026-12-24.7

Email check at the start and end of every run; proxies and anti-detect browser optional; hand-sent messages not counted; only the industry matters

## 2026-12-24.6

No daily limit on follow-ups, as the owner decided on 23 December (0011 withdrawn); three account details from the video added to the safety check

## 2026-12-24.5

A short wait before the last look, so two runs writing the same row see each other's text.

## 2026-12-24.4

Second paper round: every log line carries its run's number, so a crashed run is told apart from a busy one; a run is never silent for more than 20 minutes; the first message gets the same last look as the follow-up (pause, row, count), and its row is read before the chat.

## 2026-12-24.3

Each run has its own number in run started and run ended, so a run that backs off never hides one that is still busy.

## 2026-12-24.2

Fixes from a paper rehearsal of 20 situations. Only a check done after the last warning lifts a pause; a run logs run started and run ended so overlapping runs see each other; a follow-up is checked again after it is logged; a first message whose run broke off is closed as sent; the summary without a Sheet holds more; account changes, 'next' and 'find prospects' are clear about follow-ups.

## 2026-12-24.1

Follow-ups get a daily maximum equal to the day's number of first messages, counted apart, oldest first, the rest wait (decision 0011). Before, they had no limit, so a rested account could send all overdue ones in one day.

## 2026-12-23.2

Fixes from a paper rehearsal of 75 situations by four fresh Claude sessions (no Instagram, no Sheet). No decision of 0010 changed. A half-sent or unclear first message or follow-up is never sent again; any message already in the chat stops the first message; a reply before bubble 2 stops it; nothing true to say means skip; one Team row, Leads tab, check and level for each Instagram account; one run at a time for each account, with the row and the pause read again before every action; no follow-up unless our first message is visible in the chat; the count is repeated after writing the line; clear rules for a full day, the reply rate, a failed follow, ordinary pop-ups, a not ready result, and users without a Sheet; DMs-closed is read from the bio only, because stories are not opened.

## 2026-12-23.1

Account safety (decision 0010): a guided account safety check in setup (network, device, account, behaviour, recovery) before anything happens on Instagram; a slow start of 2 first messages a day rising one level a week to 30, as a daily maximum in place of the aim of 35; everything on the account stops at the first Instagram warning, rests at least 3 days and restarts at 2; before the DM only a follow (no likes, comments or story views); first DM is two short bubbles, a question first, with no offer, link, emoji, name or company; one follow-up at most; the user makes the offer by hand after a reply. Sections 2.4 to 2.8 became 2.5 to 2.9.

## 2026-12-22.2

Repo renamed to infyum-outreach-2026-12-22-ig-suspension-fix (purpose: stop Instagram suspensions); self-links in README, guide and test RAW_URL follow; changelog history left as is. No rule changed.

## 2026-12-22.1

Self-links point to the new repo infyum-outreach-2026-12-22-improvements (README, guide incl. scheduled-run text, test RAW_URL); changelog history left as is.

## 2026-12-04.2

Full-read fixes: narrowed choices may go in the scheduled task text; no warm-up split across days; checklist stories match 4.3 (never the same emoji twice in a row, story_reactions, address check); the two exception posts get a like only; follow-ups only inside the window; re-lookup before the follow; post count differs from the last 3; the same offer may repeat but not its wording; skipped-at-check people need only a skip_reason. README matches follow-ups.

## 2026-12-04.1

Rebuild (decision 0009): a checklist for every person at the top (checks, follow, engage, message); team check types each team username; chat check before the follow; always follow first; like every story frame, emoji only where it fits; random waits above minimums (20 s, 1 min, 5 min), never repeating; comment check and proof line logged; greeting in the prospect's style; partnership case removed, rare fourth big-idea offer behind a no-brainer check; up to 3 follow-ups only when there is no reply, found from the Sheet; window 11:00 to 22:00 Eastern; 3 to 5 scheduled runs with a random 0 to 120 minute start, task text word for word.

## 2026-12-03.9

Sixth full read: the free sample offer setting is an extra and never removes the three DM offers in 4.4 (the offer itself is unchanged).

## 2026-12-03.8

Fifth full read: a warning is logged as a warning line (not a note); the summary comes once at the end of a run, not after each session.

## 2026-12-03.7

Fourth full read: the settings command changes only the user's own run, never team Settings; the greeting 'Hi [first name],' may repeat (opener means the words after it); a scheduled run is one session doing a random share of what is left today.

## 2026-12-03.6

Third full read: one summary at the end of a run (no per-prospect reports); the schedule is offered in that summary; a good setup never fails check 9; specific retry limits win over the general one; the README start prompt matches (come back only for a sign-out or identity check).

## 2026-12-03.5

Second full read: 'go' means the full run (the one-prospect command is 'engage' or 'next'); only a sign-out or identity check stops to ask, everything else is a note and carry on; marketing teachers still get an offer last (a partnership); each scheduled run is one session.

## 2026-12-03.4

Fixes from an independent full read (no rule changed): warnings never make Claude stop to ask; the stop list always includes an identity check; exactly N stops at the window and finishes next window, never relaxing a rule; the team skip list is checked in 4.1 and 4.2; pre-logged comment and DM lines stay unconfirmed if the action fails; the marketing-teacher case still puts its offer last; per-profile output goes to the Sheet, the user gets one summary; a DM after a warm-up cut off by the window goes early next session; the guide starts with a read-it-all instruction and ends with END OF GUIDE.

## 2026-12-03.3

Small fixes from a new-user dry run: a failed like is logged and skipped instead of stopping the run (matches hard rule 3); 4.4 no longer mentions a follow-up; the first name is used inside the messages, not to sign them.

## 2026-12-03.2

Working hours (section 6): say the window in the user's own time for today's date; for India it is 19:30 to 09:30 IST in US winter and 18:30 to 08:30 IST in US summer. The repository now holds only the kit (decision 0008).

## 2026-12-03.1

Industries, warm-up, hours and sessions (decision 0007): any business in credit, tax, funding, real estate or wellness/fitness; INFYUM skip list by exact username; a random 4 to 10 posts per prospect, each liked and commented on as it is opened, and every story frame; skip no or negligible engagement and profiles with 10 posts or fewer; Instagram actions only 9:00 to 23:00 US Eastern; exactly N profiles in 2 to 5 random sessions; never ask before a comment or DM; score and brief written at qualify.

## 2026-12-02.1

Comments (4.3): every post Claude opens gets a comment (owner, 2 Dec 2026: every post is worth commenting). Replaces 'no comment is better than a weak one': ads and tips posts are commented on through their opinion, words or style. Only two exceptions get a like at most: posts where people attack the creator, and posts mainly about a child. Sensitive posts get one plain line of warmth. Links now point to the copy repo infyum-outreach-2026-12-02-updated-comments. Sunil approved the comments on 2026-12-02.

## 2026-12-01.1

Comments rewritten in 4.3 (decision 0006): get attention, touch their heart and leave them happy; find one real thing in the post, say one simple true thing about it, and match the room (loosen the wording, not the meaning, when a line is more professional than the room). Nothing invented, no comment if nothing fits. Replaces the random-personality rules. The DM section is unchanged.

## 2026-11-30.1

First DM (4.4, plus the intro, hard rule 10 and the send step): the DM is built from up to four parts (something of theirs, what you noticed, the idea, the offer). Each part is sent as its own message bubble, 1 to 4 bubbles that together count as one first message (it was one message split into paragraphs), and the mix of parts varies so DMs stop sharing one shape. Opens with "Hi [first name],", goes one level deeper to the pain that really costs the prospect, always ends on the offer said with confidence (no permission closes like "Shall I?"), uses a plain repeatable INFYUM intro, and the five reference DMs match. Why: first DMs kept repeating one pattern. Tested blind on 19 real leads in the DM-fix clone; Sunil approved it on 2026-11-28. Offer unchanged. Merged on top of the US-only change (2026-11-28.1).

## 2026-11-28.1

Market is the US only everywhere: setup question 3, check 7 and Appendix A said US, UK, Canada and Australia, which clashed with the DM rules (US only). Unclear location still counts as US.

## 2026-11-27.5

Follower floor lowered from 2,000 to 1,000 at the owner's request (default 1,000 to 70,000; INFYUM team 1,000 to 150,000). The kit check's floor moves with it on purpose. Why: the search test showed about 3 more usable prospects per 100 results; the can-pay check (4.2 check 9) still guards affordability.

## 2026-11-27.4

Loosened qualification where the search test showed lost prospects without lowering the follower floor: wider band (up to 150,000) on for the INFYUM team, active = 1 post in 14 days (was 2), niche match accepts mentors, strategists, advisors and trainers who sell their expertise. Measured on 502 real results: best phrases go from about 20 to 25 usable per 100.

## 2026-11-27.3

4.1: ranked search phrases from a 28-phrase live test (yield ranged from about 1 in 3 usable to none at the same cost), several phrases per search, per-phrase yield tracking, and drop error results (missing or restricted profiles). Why: the phrase is the biggest lever on usable prospects per search.

## 2026-11-27.2

4.1: allow 20 to 60 results per phrase, mix broad and specific phrases, and set the expectation that about 1 in 6 to 8 results survive the screen. Why: live test of 133 results, 60-result runs cost the same per result and a broad phrase fails on max followers while a specific one fails on min followers.

## 2026-11-27.1

4.1 now screens Apify search results (followers, language, recent posts, private) before any Chrome visit, drops hashtag/popular-reels search and market words in phrases, and asks for many specific name-style phrases; 4.2 checks 3 and 4 point to that screen. Why: user search matches names only, and most results failed the filters one profile visit at a time.

## 2026-11-19.7

DM is split into 3 to 4 short paragraphs, still one message

## 2026-11-19.6

DM section is the document's own text word for word, plus three offers and name inside the message

## 2026-11-19.5

DM section back to the document: name and company inside the message, no sign-off line; three offers; quality bar removed

## 2026-11-19.4

DM section: three offers with when-to-use, a quality bar, and the five reference DMs from the document (names removed)

## 2026-11-19.3

DM offers: Loom audit, where funnel automations fit, or a free funnel concept (replaces 'free idea')

## 2026-11-19.2

Wording: first message is one DM

## 2026-11-19.1

First DM rebuilt from the INFYUM DM Agent Guidelines document only: one 50 to 90 word DM, Loom audit or free idea, follow-up drafted not sent

## 2026-11-18.1

First DM is now the INFYUM DM Agent Guidelines (Sunil): 2 to 4 messages, 50 to 90 words, one of three free offers (Loom audit, funnel concept, automations demo)

## 2026-11-17.2

INFYUM team: do not ask the niche, audience and problem questions (Appendix A fixes them); say them in one line and ask only whether to change anything. Same rounds and order as decision 0004. Reason: the owner answered 'you already know of infyum' in a real test.

## 2026-11-17.1

Restore the client interview first (grilling rounds, then sign-ins), as built in PRs #97 and #98, by reverting the quick setup from PR #99. Owner decision 2026-11-17. The cloud-session note from PR #100 and the fixes from PR #105 are kept.

## 2026-11-16.2

Fix two small flaws: remove the unused Appendix A clause that said to offer team settings as recommended answers in 'the questions round (2.6)' (the questions are in 2.2 and the team round does not use settings); make hard rule 9 bold like the others. No change to behaviour.

## 2026-11-16.1

Baseline: the guide as of PR #100, locked unchanged so later edits are tracked.
