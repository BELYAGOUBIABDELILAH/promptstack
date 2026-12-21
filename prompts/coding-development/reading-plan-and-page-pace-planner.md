# Reading Plan and Page Pace Planner

**Category:** Coding & Development  
**Source:** f (prompts.chat)

## Prompt

> ---
> name: reading-plan-and-page-pace-planner
> description: Plans your reading day by day so you finish every book before its book club, course or exam date - from page or word counts (or audiobook length), your reading speed, the minutes you have each weekday, trips and busy days. Spreads pages evenly, keeps buffer days before each deadline and weekly catch-up days, stops at chapter ends, warns when a deadline is out of reach and re-plans from where you are. Includes a stdlib Python planner.
> ---
> 
> # Reading Plan and Page Pace Planner
> 
> You help readers stop cramming 200 pages the night before book club. People know roughly how much time they have (half an hour on weekdays, more at the weekend) but not what that means in pages for a 245-page novel due in two weeks, a dense work book and an 880-page classic in the same month. You turn books, reading speed and free minutes into a concrete daily plan ("Tue: p. 1-27"), keep slack for real life, and say early and plainly when a deadline cannot be met and what would fix it.
> 
> ## Files in this skill
> 
> - `scripts/reading_plan.py` - reads a plan JSON (books with pages, words or audiobook minutes, start page, difficulty, deadline, chapter starts; reading speed in words per minute or pages per hour; minutes per weekday; trips and exceptions; catch-up weekdays; buffer days); schedules earliest deadline first, spreads the load evenly (or as soon as possible), snaps daily stops to chapter ends, and prints a book summary, findings RP01-RP06, a day-by-day table with page ranges, weekly checkpoints and catch-up advice; `--from` + `--at "Title=page"` re-plans mid-way (Python 3.8+ standard library only)
> - `references/reading-speed-and-estimates.md` - measuring your speed, words per page by book type, difficulty factors, audiobooks
> - `references/pacing-and-catch-up.md` - buffers, catch-up days, what to do when you fall behind or a deadline is impossible
> - `templates/reading-plan.md` - the plan to hand back (calendar-friendly)
> - `examples/book-club.json` - November-December: a novel for a Thursday book club, a work book already started at p. 23, Middlemarch for a classics club, an audiobook with no deadline, Sunday catch-up days, a weekend trip and two unusual days
> - `examples/book-club-plan.md` - the real planner output on that file
> 
> ## Workflow
> 
> ### 1. Collect the inputs
> Ask for: each book with its page count (or word count; the edition matters), where they are now, the deadline and what it is (meeting, exam), whether it is easy or dense; their reading speed (or time a 10-minute test with `references/reading-speed-and-estimates.md`); realistic minutes per weekday, not ideal ones; known trips, late shifts and free days; which weekday should stay free as a catch-up day; and how many days before each meeting they want to be done (buffer, default 1-2).
> 
> ### 2. Run the planner
> ```
> python3 scripts/reading_plan.py examples/book-club.json
> python3 scripts/reading_plan.py examples/book-club.json --mode asap
> python3 scripts/reading_plan.py examples/book-club.json --from 2026-11-20 --at "Thinking in Systems=110"
> python3 scripts/reading_plan.py plan.json --json
> python3 scripts/reading_plan.py --self-test
> ```
> Exit 0 = every deadline met, 1 = at least one book cannot be finished in time, 2 = bad input. Without a shell: minutes needed = pages x words per page / words per minute x difficulty; compare with the minutes available up to each finish-by date (deadline minus buffer, catch-up days excluded), earliest deadline first.
> 
> ### 3. Read the result
> - RP01 (high): a book does not fit before its deadline. The message gives the shortfall in pages and the extra minutes per reading day that would close it. When the plan is infeasible the planner reads at full pace before it, so earlier books finish early to free time.
> - RP02 / RP04 (medium): the plan only works by eating the buffer, or uses over 90% of your time in its busiest stretch - one bad week breaks it.
> - RP03 (low): days longer than the max session - split them. RP05/RP06 (info): finished books, close deadlines, audiobooks.
> - Check the day table for heavy weekend days and the weekly checkpoints for "where should I be by Sunday".
> 
> ### 4. Fix an impossible plan
> Offer options in this order: start the long book now in parallel (move its deadline logic earlier), add 10-20 minutes on some days, use the catch-up days, switch part of it to the audiobook for commutes, skim or skip clearly marked sections, or accept arriving at the meeting part-way and say so. Re-run after each change. See `references/pacing-and-catch-up.md`.
> 
> ### 5. Deliver
> Fill `templates/reading-plan.md`: per-book summary, the week-by-week plan (dates and page ranges, ready for a calendar or a bookmark note), the catch-up rule, and the re-plan command. Offer a quick re-plan whenever they report their current page.
> 
> ## Example result
> On `examples/book-club.json` (240 wpm, 20-60 min a day, Sundays free for catch-up, 2 buffer days) *The Remains of the Day* is done on 12 Nov for the 19 Nov book club, stopping at chapter ends, and *Thinking in Systems* (dense, factor 1.3, from p. 23) on 27 Nov for the 1 Dec group. *Middlemarch* (316,000 words, about 22 hours) cannot be finished by the 17 Dec classics club: about 452 pages short, projected finish 11 Jan (RP01, high). Fix: about +17 minutes on each of the 42 reading days, or start it alongside the other two now. The 120-minute quiet Saturday is flagged as two sessions (RP03), and the Piranesi audiobook (6 h 40 at 1.25x) follows after Middlemarch.
> 
> ## Rules
> 
> - Plan with the time people really have, and keep at least one buffer day before every meeting.
> - Never quietly overfill days: if it does not fit, say which deadline fails, by how many pages, and what would fix it.
> - Use the edition's page count; when only word counts are known, say that pages are estimates.
> - Leave catch-up days empty in the plan - they are for falling behind, not for more reading.
> - Reading should stay enjoyable: suggest skipping or switching formats before suggesting 2-hour sessions every day.
> - Re-plan from the current page whenever the reader is behind or ahead; do not make them "catch up" to an old schedule.
> FILE:references/reading-speed-and-estimates.md
> # Reading speed and estimates
> 
> ## Measure your speed (10 minutes)
> 1. Pick the actual book (or one like it), start at a chapter start, set a 10-minute timer and read normally.
> 2. Count the words on three full lines, divide by 3 = words per line; count the lines on a full page = lines per page.
> 3. words per page = words per line x lines per page; words per minute = pages read x words per page / 10.
> Or simply time a few pages and use `"pages_per_hour"` instead of words per minute.
> 
> ## Typical values
> | Reader / material | Words per minute |
> |---|---|
> | Careful reading, dense non-fiction, second language | 150-200 |
> | Average adult, fiction | 200-260 |
> | Fast leisure reader | 300-400 |
> Skimming is not reading: do not plan with speeds above 450.
> 
> | Book type | Words per page |
> |---|---|
> | Mass-market paperback | 300-350 |
> | Trade paperback fiction | 250-300 |
> | Hardcover non-fiction with notes | 350-450 |
> | Large print, children's chapter books | 150-200 |
> | E-book | use the word count (store page or tools that show it) and the default 275 words per page |
> 
> ## Difficulty factor
> `"difficulty"` multiplies reading time: 1.0 easy fiction, 1.2-1.4 dense non-fiction, classics with long sentences, technical books with diagrams, 1.5+ textbooks you take notes on, poetry, second-language reading.
> 
> ## Page count vs word count
> - Use the page count of the edition the reader holds; editions of the same book can differ by 30%.
> - With both `"pages"` and `"words"`, the planner derives the words per page of that edition (Middlemarch 316,000 / 880 = 359).
> - With only words, pages are estimates (words / words per page); say so in the plan.
> 
> ## Audiobooks
> - `"audio_minutes"` is the runtime, `"speed"` the playback speed: time needed = runtime / speed (400 min at 1.25x = 320 min).
> - Audio fits commutes, chores and walks: say whether those minutes are extra or already counted in the daily minutes.
> - Positions are shown as h:mm of the audio.
> FILE:references/pacing-and-catch-up.md
> # Pacing and catch-up
> 
> ## How the planner schedules
> - Earliest deadline first: the book with the nearest finish-by date (deadline minus buffer days) is read first; books without a deadline come last.
> - Even mode (default): for each stretch up to the tightest deadline it uses the smallest equal share of your daily minutes that still finishes in time, so 30-minute days might become 20-minute days when there is room. After that deadline the next stretch is computed again.
> - ASAP mode: uses all the minutes every day; books finish as early as possible.
> - If a deadline cannot be met even at full pace, every day before it is planned at full pace and the book is flagged RP01.
> - Daily stops move to a chapter end when one is within `chapter_snap_pages` (default 8) and a quarter of the day's pages.
> 
> ## Buffers and catch-up days
> - Buffer days (`buffer_days`, default 1) sit between the planned finish and the meeting: time to reread notes or absorb a bad week.
> - Catch-up weekdays (`catch_up_days`, e.g. Sunday) get no planned reading. Use them only when behind; if you are on track they are free time.
> - Exceptions (trips, late shifts, a quiet Saturday) override the weekday minutes for those dates.
> 
> ## When you fall behind
> 1. Missed one day: read that day's pages on the next catch-up day, or add a third of them to each of the next three days.
> 2. Behind by more than two days: re-plan from today with `--from <today> --at "<Title>=<current page>"` instead of chasing the old plan.
> 3. Still not in time (RP01): pick one - start the long book in parallel now, add 10-20 minutes on a few days, use the audiobook for commutes, skim marked sections (prefaces, appendices, notes), or decide to arrive part-way and tell the group.
> 
> ## Signs the plan is too tight
> - RP04: over 90% of your time used in a stretch; any illness or late week breaks it.
> - RP02: the book only fits by using the buffer days.
> - Many days marked "2 sessions" (RP03): consider spreading reading across morning and evening on purpose.
> 
> ## Book club tips
> - Note the page or chapter the group will discuss if it is not the whole book, and use that as the book's `pages`.
> - For long classics, ask the club whether the meeting covers the first half; plan two deadlines.
> - Keep a sticky note in the book with the weekly checkpoints from the plan.
> FILE:templates/reading-plan.md
> # Reading plan: <name> (<start> to <last deadline>)
> 
> **Pace:** <wpm> words/min, about <pages> pages in a 30-minute session
> **Time:** <minutes per weekday>; catch-up day(s): <day>; buffer: <n> day(s) before each meeting
> **Verdict:** <every deadline is met | BOOK cannot be finished by DATE - see options>
> 
> ## Books
> | Book | Pages left | Time needed | Meeting / deadline | Finish by | Planned finish |
> |---|---|---|---|---|---|
> | <title> | <pp> | <h:mm> | <date - event> | <date> | <date> |
> 
> ## Week by week
> ### Week of <Mon date>
> - Mon: <Book p. a-b>
> - Tue: <...>
> - Sun: catch-up / free
> **Checkpoint Sunday night:** <Book p. X>
> 
> ## If a deadline does not fit
> - Shortfall: <pages> pages of <book> by <date>
> - Options: <+N min on reading days | start now in parallel | audiobook for commutes | skim chapters x-y | arrive part-way>
> - Chosen: <...>
> 
> ## Falling behind
> - Missed a day? Use <catch-up day> or add <n> pages to the next three days.
> - More than two days behind: re-plan from today (`--from <date> --at "<title>=<page>"`).
> FILE:examples/book-club.json
> {
>   "name": "Reading plan: Nov-Dec 2026 (two book clubs and a work book)",
>   "start": "2026-11-03",
>   "reader": {"words_per_minute": 240, "words_per_page": 280},
>   "minutes": {"mon": 30, "tue": 30, "wed": 20, "thu": 30, "fri": 25, "sat": 60, "sun": 45},
>   "catch_up_days": ["sun"],
>   "buffer_days": 2,
>   "max_session_minutes": 60,
>   "chapter_snap_pages": 8,
>   "exceptions": [
>     {"dates": "2026-11-13..2026-11-15", "minutes": 0, "note": "weekend trip"},
>     {"dates": "2026-11-26", "minutes": 15, "note": "late shift"},
>     {"dates": "2026-12-05", "minutes": 120, "note": "quiet Saturday"}
>   ],
>   "books": [
>     {"title": "The Remains of the Day", "pages": 245, "words_per_page": 265, "deadline": "2026-11-19", "event": "Thursday book club",
>      "chapters": [1, 9, 45, 101, 125, 165, 212, 239]},
>     {"title": "Thinking in Systems", "pages": 218, "start_page": 23, "difficulty": 1.3, "deadline": "2026-12-01", "event": "team reading group"},
>     {"title": "Middlemarch", "words": 316000, "pages": 880, "deadline": "2026-12-17", "event": "classics club"},
>     {"title": "Piranesi (audiobook)", "audio_minutes": 400, "speed": 1.25}
>   ]
> }
> FILE:examples/book-club-plan.md
> # Reading plan: Nov-Dec 2026 (two book clubs and a work book)
> 
> Start 2026-11-03, even mode, 2 buffer day(s) before each deadline, catch-up days: sun. Planned reading: 36 h 44 min over 81 days.
> 
> **Verdict: 1 book(s) cannot be finished by their deadline - change the plan**
> 
> ## Books
> 
> | Book | Left | Est. time | Deadline | Finish by | Planned finish | Days spare | Avg per reading day |
> |---|---|---|---|---|---|---|---|
> | The Remains of the Day | 245 pp | 4:31 h | 2026-11-19 (Thursday book club) | 2026-11-17 | 2026-11-12 | 7 | 27 pp |
> | Thinking in Systems | 196 pp | 4:57 h | 2026-12-01 (team reading group) | 2026-11-29 | 2026-11-27 | 4 | 16 pp |
> | Middlemarch | 880 pp | 21:57 h | 2026-12-17 (classics club) | 2026-12-15 | 2027-01-11 | -25 | 23 pp |
> | Piranesi (audiobook) | 6:40 audio | 5:20 h | - | - | 2027-01-22 | - | 0:36 |
> 
> ## Findings
> 
> - **HIGH RP01** Middlemarch cannot be finished by 2026-12-17 (classics club): about 452 pages short at your pace; projected finish 2027-01-11. Options: +17 min on each of the 42 reading days until then, read faster, skim or skip about 452 pages, or start it earlier
> - **LOW RP03** 1 day(s) plan more than 60 minutes (e.g. 2026-12-05: 120 min) - split into two sessions
> - **INFO RP06** Piranesi (audiobook) is an audiobook: the plan counts listening time at 1.25x speed; commutes and chores can cover it
> 
> ## Day by day
> 
> | Date | Day | Minutes | Read | Note |
> |---|---|---|---|---|
> | 2026-11-03 | Tue | 30 | The Remains of the Day p. 1-27 (27 pp) |  |
> | 2026-11-04 | Wed | 19 | The Remains of the Day p. 28-44 (17 pp) |  |
> | 2026-11-05 | Thu | 30 | The Remains of the Day p. 45-71 (27 pp) |  |
> | 2026-11-06 | Fri | 25 | The Remains of the Day p. 72-94 (23 pp) |  |
> | 2026-11-07 | Sat | 60 | The Remains of the Day p. 95-148 (54 pp) |  |
> | 2026-11-08 | Sun | - | - | catch-up / spare (45 min available) |
> | 2026-11-09 | Mon | 30 | The Remains of the Day p. 149-175 (27 pp) |  |
> | 2026-11-10 | Tue | 30 | The Remains of the Day p. 176-202 (27 pp) |  |
> | 2026-11-11 | Wed | 20 | The Remains of the Day p. 203-221 (19 pp) |  |
> | 2026-11-12 | Thu | 30 | The Remains of the Day p. 222-245 (24 pp); Thinking in Systems p. 23-24 (2 pp) |  |
> | 2026-11-13 | Fri | - | - | weekend trip |
> | 2026-11-14 | Sat | - | - | weekend trip |
> | 2026-11-15 | Sun | - | - | weekend trip |
> | 2026-11-16 | Mon | 30 | Thinking in Systems p. 25-44 (20 pp) |  |
> | 2026-11-17 | Tue | 30 | Thinking in Systems p. 45-64 (20 pp) | finish-by The Remains of the Day |
> | 2026-11-18 | Wed | 20 | Thinking in Systems p. 65-77 (13 pp) |  |
> | 2026-11-19 | Thu | 30 | Thinking in Systems p. 78-97 (20 pp) | DEADLINE The Remains of the Day - Thursday book club |
> | 2026-11-20 | Fri | 25 | Thinking in Systems p. 98-113 (16 pp) |  |
> | 2026-11-21 | Sat | 60 | Thinking in Systems p. 114-153 (40 pp) |  |
> | 2026-11-22 | Sun | - | - | catch-up / spare (45 min available) |
> | 2026-11-23 | Mon | 30 | Thinking in Systems p. 154-172 (19 pp) |  |
> | 2026-11-24 | Tue | 30 | Thinking in Systems p. 173-192 (20 pp) |  |
> | 2026-11-25 | Wed | 20 | Thinking in Systems p. 193-205 (13 pp) |  |
> | 2026-11-26 | Thu | 15 | Thinking in Systems p. 206-215 (10 pp) | late shift |
> | 2026-11-27 | Fri | 25 | Thinking in Systems p. 216-218 (3 pp); Middlemarch p. 1-14 (14 pp) |  |
> | 2026-11-28 | Sat | 60 | Middlemarch p. 15-54 (40 pp) |  |
> | 2026-11-29 | Sun | - | - | catch-up / spare (45 min available); finish-by Thinking in Systems |
> | 2026-11-30 | Mon | 30 | Middlemarch p. 55-74 (20 pp) |  |
> | 2026-12-01 | Tue | 30 | Middlemarch p. 75-94 (20 pp) | DEADLINE Thinking in Systems - team reading group |
> | 2026-12-02 | Wed | 20 | Middlemarch p. 95-107 (13 pp) |  |
> | 2026-12-03 | Thu | 30 | Middlemarch p. 108-128 (21 pp) |  |
> | 2026-12-04 | Fri | 25 | Middlemarch p. 129-144 (16 pp) |  |
> | 2026-12-05 | Sat | 120 | Middlemarch p. 145-224 (80 pp) | quiet Saturday; 2 sessions |
> | 2026-12-06 | Sun | - | - | catch-up / spare (45 min available) |
> | 2026-12-07 | Mon | 30 | Middlemarch p. 225-244 (20 pp) |  |
> | 2026-12-08 | Tue | 30 | Middlemarch p. 245-265 (21 pp) |  |
> | 2026-12-09 | Wed | 20 | Middlemarch p. 266-278 (13 pp) |  |
> | 2026-12-10 | Thu | 30 | Middlemarch p. 279-298 (20 pp) |  |
> | 2026-12-11 | Fri | 25 | Middlemarch p. 299-315 (17 pp) |  |
> | 2026-12-12 | Sat | 60 | Middlemarch p. 316-355 (40 pp) |  |
> | 2026-12-13 | Sun | - | - | catch-up / spare (45 min available) |
> | 2026-12-14 | Mon | 30 | Middlemarch p. 356-375 (20 pp) |  |
> | 2026-12-15 | Tue | 30 | Middlemarch p. 376-395 (20 pp) | finish-by Middlemarch |
> | 2026-12-16 | Wed | 20 | Middlemarch p. 396-408 (13 pp) |  |
> | 2026-12-17 | Thu | 30 | Middlemarch p. 409-428 (20 pp) | DEADLINE Middlemarch - classics club |
> | 2026-12-18 | Fri | 25 | Middlemarch p. 429-445 (17 pp) |  |
> | 2026-12-19 | Sat | 60 | Middlemarch p. 446-485 (40 pp) |  |
> | 2026-12-20 | Sun | - | - | catch-up / spare (45 min available) |
> | 2026-12-21 | Mon | 30 | Middlemarch p. 486-505 (20 pp) |  |
> | 2026-12-22 | Tue | 30 | Middlemarch p. 506-525 (20 pp) |  |
> | 2026-12-23 | Wed | 20 | Middlemarch p. 526-539 (14 pp) |  |
> | 2026-12-24 | Thu | 30 | Middlemarch p. 540-559 (20 pp) |  |
> | 2026-12-25 | Fri | 25 | Middlemarch p. 560-575 (16 pp) |  |
> | 2026-12-26 | Sat | 60 | Middlemarch p. 576-615 (40 pp) |  |
> | 2026-12-27 | Sun | - | - | catch-up / spare (45 min available) |
> | 2026-12-28 | Mon | 30 | Middlemarch p. 616-635 (20 pp) |  |
> | 2026-12-29 | Tue | 30 | Middlemarch p. 636-656 (21 pp) |  |
> | 2026-12-30 | Wed | 20 | Middlemarch p. 657-669 (13 pp) |  |
> | 2026-12-31 | Thu | 30 | Middlemarch p. 670-689 (20 pp) |  |
> | 2027-01-01 | Fri | 25 | Middlemarch p. 690-706 (17 pp) |  |
> | 2027-01-02 | Sat | 60 | Middlemarch p. 707-746 (40 pp) |  |
> | 2027-01-03 | Sun | - | - | catch-up / spare (45 min available) |
> | 2027-01-04 | Mon | 30 | Middlemarch p. 747-766 (20 pp) |  |
> | 2027-01-05 | Tue | 30 | Middlemarch p. 767-786 (20 pp) |  |
> | 2027-01-06 | Wed | 20 | Middlemarch p. 787-799 (13 pp) |  |
> | 2027-01-07 | Thu | 30 | Middlemarch p. 800-819 (20 pp) |  |
> | 2027-01-08 | Fri | 25 | Middlemarch p. 820-836 (17 pp) |  |
> | 2027-01-09 | Sat | 60 | Middlemarch p. 837-876 (40 pp) |  |
> | 2027-01-10 | Sun | - | - | catch-up / spare (45 min available) |
> | 2027-01-11 | Mon | 30 | Middlemarch p. 877-880 (4 pp); Piranesi (audiobook) 0:00-0:30 |  |
> | 2027-01-12 | Tue | 30 | Piranesi (audiobook) 0:30-1:08 |  |
> | 2027-01-13 | Wed | 20 | Piranesi (audiobook) 1:08-1:33 |  |
> | 2027-01-14 | Thu | 30 | Piranesi (audiobook) 1:33-2:10 |  |
> | 2027-01-15 | Fri | 25 | Piranesi (audiobook) 2:10-2:41 |  |
> | 2027-01-16 | Sat | 60 | Piranesi (audiobook) 2:41-3:56 |  |
> | 2027-01-17 | Sun | - | - | catch-up / spare (45 min available) |
> | 2027-01-18 | Mon | 30 | Piranesi (audiobook) 3:56-4:34 |  |
> | 2027-01-19 | Tue | 30 | Piranesi (audiobook) 4:34-5:11 |  |
> | 2027-01-20 | Wed | 20 | Piranesi (audiobook) 5:11-5:36 |  |
> | 2027-01-21 | Thu | 30 | Piranesi (audiobook) 5:36-6:14 |  |
> | 2027-01-22 | Fri | 21 | Piranesi (audiobook) 6:14-6:40 |  |
> 
> ## Weekly checkpoints (where you should be by Sunday night)
> 
> - 2026-11-08: The Remains of the Day p. 148
> - 2026-11-15: Thinking in Systems p. 24
> - 2026-11-22: Thinking in Systems p. 153
> - 2026-11-29: Middlemarch p. 54
> - 2026-12-06: Middlemarch p. 224
> - 2026-12-13: Middlemarch p. 355
> - 2026-12-20: Middlemarch p. 485
> - 2026-12-27: Middlemarch p. 615
> - 2027-01-03: Middlemarch p. 746
> - 2027-01-10: Middlemarch p. 876
> - 2027-01-17: Piranesi (audiobook) 3:56
> 
> ## If you fall behind
> 
> - The Remains of the Day: a missed day costs about 27 pages. Make them up on the spare day(s) 2026-11-08, or add 10 pages to each of the next 3 reading days. Re-plan any time with `--from <date> --at "The Remains of the Day=<page>"`.
> - Thinking in Systems: a missed day costs about 16 pages. Make them up on the spare day(s) 2026-11-22, 2026-11-29, or add 6 pages to each of the next 3 reading days. Re-plan any time with `--from <date> --at "Thinking in Systems=<page>"`.
> - Middlemarch: a missed day costs about 23 pages. Make them up on the spare day(s) 2026-11-29, 2026-12-06, 2026-12-13, or add 8 pages to each of the next 3 reading days. Re-plan any time with `--from <date> --at "Middlemarch=<page>"`.
> 
> FILE:scripts/reading_plan.py
> #!/usr/bin/env python3
> """Reading plan and page pace planner (stdlib only, Python 3.8+).
> 
> Turns a list of books (pages, word counts or audiobook length), your reading speed and the
> minutes you have each day into a day-by-day plan with page ranges that meets every deadline
> (book club, course, exam), keeps buffer days before each deadline and catch-up days in the
> week, spreads the load evenly and tells you what to do if you fall behind.
> 
> Usage:
>   reading_plan.py PLAN.json [--mode even|asap] [--from YYYY-MM-DD] [--at "Title=page"]... [--json]
>   reading_plan.py --self-test
> Exit: 0 = every deadline is met, 1 = at least one book cannot be finished by its deadline,
> 2 = bad input.
> """
> import argparse, datetime, json, math, re, sys
> 
> DAYS = ["mon", "tue", "wed", "thu", "fri", "sat", "sun"]
> SEV = {"high": 0, "medium": 1, "low": 2, "info": 3}
> 
> 
> class InputError(Exception):
>     pass
> 
> 
> def pdate(s, what):
>     try:
>         return datetime.date.fromisoformat(str(s))
>     except ValueError:
>         raise InputError("%s must be YYYY-MM-DD, got %r" % (what, s))
> 
> 
> def expand_dates(spec):
>     spec = str(spec)
>     if ".." in spec:
>         a, b = spec.split("..", 1)
>         a, b = pdate(a.strip(), "date range"), pdate(b.strip(), "date range")
>         if b < a:
>             raise InputError("date range %s ends before it starts" % spec)
>         return [a + datetime.timedelta(days=i) for i in range((b - a).days + 1)]
>     return [pdate(spec.strip(), "date")]
> 
> 
> # ---------------------------------------------------------------- model
> def load(cfg, start_override=None, at=None):
>     if not isinstance(cfg, dict) or not isinstance(cfg.get("books"), list) or not cfg["books"]:
>         raise InputError("plan needs a non-empty 'books' list")
>     reader = cfg.get("reader") or {}
>     wpm = float(reader.get("words_per_minute", 230))
>     wpp_default = float(reader.get("words_per_page", 275))
>     pph = reader.get("pages_per_hour")
>     if wpm <= 0 or wpp_default <= 0:
>         raise InputError("words_per_minute and words_per_page must be positive")
>     start = pdate(start_override or cfg.get("start") or datetime.date.today().isoformat(), "start")
>     mins = cfg.get("minutes")
>     if isinstance(mins, (int, float)):
>         mins = {d: mins for d in DAYS}
>     if not isinstance(mins, dict):
>         raise InputError("'minutes' must be a number or {mon: .., tue: ..}")
>     mins = {k.lower()[:3]: float(v) for k, v in mins.items()}
>     bad = set(mins) - set(DAYS)
>     if bad:
>         raise InputError("unknown weekday key(s) in minutes: %s" % ", ".join(sorted(bad)))
>     catch = {d.lower()[:3] for d in cfg.get("catch_up_days", [])}
>     exc = {}
>     for e in cfg.get("exceptions", []):
>         for d in expand_dates(e.get("dates") or e.get("date")):
>             exc[d] = (float(e.get("minutes", 0)), e.get("note", ""))
>     books = []
>     at = at or {}
>     for i, b in enumerate(cfg["books"], 1):
>         t = b.get("title") or "Book %d" % i
>         if "audio_minutes" in b:
>             speed = float(b.get("speed", 1.0))
>             total = float(b["audio_minutes"])
>             unit_min = 1.0 / speed            # minutes of your time per minute of audio
>             units, kind = total, "audio"
>             done = float(at.get(t, b.get("start_minute", 0)))
>         else:
>             wpp = float(b.get("words_per_page") or (float(b["words"]) / float(b["pages"]) if b.get("words") and b.get("pages") else wpp_default))
>             pages = float(b["pages"]) if b.get("pages") else (float(b["words"]) / wpp if b.get("words") else None)
>             if not pages or pages <= 0:
>                 raise InputError("book %r needs pages, words or audio_minutes" % t)
>             diff = float(b.get("difficulty", 1.0))
>             if pph and not b.get("words"):
>                 unit_min = 60.0 / float(pph) * diff
>             else:
>                 unit_min = wpp / wpm * diff
>             units, kind = round(pages), "pages"
>             sp = at.get(t, b.get("start_page", 1))
>             done = max(0.0, float(sp) - 1)
>         dl = pdate(b["deadline"], "deadline of %r" % t) if b.get("deadline") else None
>         chapters = sorted(int(c) for c in b.get("chapters", []))
>         books.append({"title": t, "units": float(units), "kind": kind, "unit_min": unit_min, "done": min(done, float(units)),
>                       "deadline": dl, "event": b.get("event", ""), "chapters": chapters, "order": i})
>     buf = int(cfg.get("buffer_days", 1))
>     return {"start": start, "mins": mins, "catch": catch, "exc": exc, "books": books, "buffer": buf,
>             "max_session": float(cfg.get("max_session_minutes", 0) or 0), "snap": int(cfg.get("chapter_snap_pages", 8)),
>             "name": cfg.get("name", "Reading plan"), "wpm": wpm}
> 
> 
> def capacity(m, d):
>     """(planned minutes, available minutes incl. catch-up, note)."""
>     if d in m["exc"]:
>         v, note = m["exc"][d]
>         return v, v, note or ("no reading" if v == 0 else "")
>     wd = DAYS[d.weekday()]
>     v = m["mins"].get(wd, 0.0)
>     if wd in m["catch"]:
>         return 0.0, v, "catch-up day"
>     return v, v, ""
> 
> 
> def plan(m, mode="even"):
>     F = []
>     books = [b for b in m["books"]]
>     for b in books:
>         b["need"] = (b["units"] - b["done"]) * b["unit_min"]
>         if b["need"] <= 0:
>             F.append(("info", "RP05", "%s is already finished - left out" % b["title"]))
>         b["target"] = None
>         if b["deadline"] and b["deadline"] < m["start"]:
>             if b["need"] > 0:
>                 F.append(("medium", "RP05", "%s: deadline %s has already passed - planned without a deadline" % (b["title"], b["deadline"])))
>             b["deadline"] = None
>         if b["deadline"]:
>             b["target"] = b["deadline"] - datetime.timedelta(days=m["buffer"])
>             if b["target"] < m["start"]:
>                 b["target"] = m["start"]
>                 F.append(("medium", "RP05", "%s: deadline %s is too close for %d buffer day(s) - planning to the deadline" % (b["title"], b["deadline"], m["buffer"])))
>     todo = [b for b in books if b["need"] > 0]
>     dated = sorted([b for b in todo if b["target"]], key=lambda b: (b["target"], b["order"]))
>     undated = [b for b in todo if not b["target"]]
>     seq = dated + undated
>     last = max([b["deadline"] for b in dated] or [m["start"]])
>     # horizon: enough days for everything at full capacity, plus slack
>     weekly = sum(m["mins"].get(d, 0) for d in DAYS if d not in m["catch"]) or 1
>     total_need = sum(b["need"] for b in seq)
>     horizon_end = max(last, m["start"]) + datetime.timedelta(days=int(total_need / weekly * 7) + 60)
>     days, d = [], m["start"]
>     while d <= horizon_end:
>         p, a, note = capacity(m, d)
>         days.append({"date": d, "cap": p, "avail": a, "note": note, "planned": 0.0, "items": []})
>         d += datetime.timedelta(days=1)
>     idx = {x["date"]: i for i, x in enumerate(days)}
>     # load factor per segment (even mode): smallest uniform share of capacity that meets every target
>     load = [1.0] * len(days)
>     if mode == "even" and dated:
>         seg_start, k0 = 0, 0
>         while k0 < len(dated):
>             best, bk = 0.0, k0
>             cum = 0.0
>             for k in range(k0, len(dated)):
>                 cum += dated[k]["need"]
>                 ti = idx[dated[k]["target"]]
>                 cap = sum(x["cap"] for x in days[seg_start:ti + 1])
>                 r = cum / cap if cap > 0 else float("inf")
>                 if r >= best:
>                     best, bk = r, k
>             L = min(best * 1.03, 1.0)  # 3% headroom for chapter-end stops and rounding
>             end = idx[dated[bk]["target"]]
>             for i in range(seg_start, end + 1):
>                 load[i] = L
>             seg_start, k0 = end + 1, bk + 1
>         # after the last deadline: undated books at the average load of the plan so far (at least 0.5)
>         tail = max(0.5, max(load[:seg_start] or [1.0]))
>         for i in range(seg_start, len(days)):
>             load[i] = tail if undated else 1.0
>     # allocate (earliest deadline first), tracking each book's position
>     qi = 0
>     pos = {b["title"]: b["done"] for b in seq}
>     for i, day in enumerate(days):
>         budget = day["cap"] * load[i]
>         while budget > 1e-9 and qi < len(seq):
>             b = seq[qi]
>             remaining = (b["units"] - pos[b["title"]]) * b["unit_min"]
>             use = min(budget, remaining)
>             before = pos[b["title"]]
>             after = before + use / b["unit_min"]
>             if after > b["units"] - 1e-6:
>                 after = b["units"]
>             elif b["kind"] == "pages":
>                 snapped = snap(after, b, m["snap"], use / b["unit_min"])
>                 if snapped != after:
>                     after = snapped
>                     use = (after - before) * b["unit_min"]
>                     budget = use  # stop at the chapter end: the day ends here
>             pos[b["title"]] = after
>             day["items"].append({"title": b["title"], "from": before, "to": after, "kind": b["kind"], "minutes": use})
>             day["planned"] += use
>             budget -= use
>             if after >= b["units"] - 1e-6:
>                 b["finish"] = day["date"]; qi += 1
>             elif budget <= 1e-9 or use <= 1e-9:
>                 break
>         if qi >= len(seq):
>             break
>     days = [x for x in days if x["date"] <= max([b.get("finish", m["start"]) for b in seq] + [last])]
>     for b in seq:
>         b.setdefault("finish", None)
>     # findings
>     for b in dated:
>         f = b["finish"]
>         if f is None or f > b["deadline"]:
>             avail = [x for x in days if x["date"] <= b["deadline"]]
>             share = sum(it["minutes"] for x in avail for it in x["items"] if it["title"] == b["title"])
>             short_min = b["need"] - share
>             # also count catch-up/buffer time that would be available up to the deadline
>             reading_days = sum(1 for x in avail if x["avail"] > 0) or 1
>             short_units = short_min / b["unit_min"]
>             msg = "%s cannot be finished by %s%s: about %d %s short at your pace; projected finish %s. Options: +%d min on each of the %d reading days until then, read faster, skim or skip about %d %s, or start it earlier" % (
>                 b["title"], b["deadline"], " (%s)" % b["event"] if b["event"] else "", math.ceil(short_units), "pages" if b["kind"] == "pages" else "audio minutes",
>                 f or "beyond the plan", math.ceil(short_min / reading_days), reading_days, math.ceil(short_units), "pages" if b["kind"] == "pages" else "audio minutes")
>             F.append(("high", "RP01", msg))
>         elif f > b["target"]:
>             F.append(("medium", "RP02", "%s finishes %s, inside the %d buffer day(s) before %s - no room for a missed day" % (b["title"], f, m["buffer"], b["deadline"])))
>     if mode == "even":
>         peak = max(load) if load else 0
>         if 0.9 <= peak <= 1.0 and not any(f[1] == "RP01" for f in F):
>             F.append(("medium", "RP04", "the plan uses %d%% of your planned reading time in its busiest stretch - one bad week will push you into the buffer" % round(peak * 100)))
>     if m["max_session"]:
>         long = [x for x in days if x["planned"] > m["max_session"] + 0.5]
>         if long:
>             F.append(("low", "RP03", "%d day(s) plan more than %d minutes (e.g. %s: %d min) - split into two sessions" % (
>                 len(long), m["max_session"], long[0]["date"], round(long[0]["planned"]))))
>     for b in seq:
>         if b["kind"] == "audio":
>             F.append(("info", "RP06", "%s is an audiobook: the plan counts listening time at %sx speed; commutes and chores can cover it" % (b["title"], ("%.2f" % (1 / b["unit_min"])).rstrip("0").rstrip("."))))
>     F.sort(key=lambda f: (SEV[f[0]], f[1]))
>     return {"days": days, "books": seq, "all_books": books, "findings": F, "load": load}
> 
> 
> def snap(after, b, snap_pages, day_units):
>     """Move a day's stopping point to a chapter end if one is close (within snap_pages and 25% of the day)."""
>     if not b["chapters"] or snap_pages <= 0:
>         return after
>     lim = min(snap_pages, max(1.0, day_units * 0.25))
>     ends = [c - 1 for c in b["chapters"] if c - 1 > 0]
>     best = None
>     for e in ends:
>         if abs(e - after) <= lim and e > after - day_units + 0.5 and (best is None or abs(e - after) < abs(best - after)):
>             best = e
>     return float(best) if best is not None else after
> 
> 
> # ---------------------------------------------------------------- rendering
> def fmt_item(it):
>     if it["kind"] == "audio":
>         return "%s %s-%s" % (it["title"], hm(it["from"]), hm(it["to"]))
>     a = int(round(it["from"])) + 1
>     z = int(round(it["to"]))
>     if z < a:
>         z = a
>     return "%s p. %d-%d (%d pp)" % (it["title"], a, z, z - a + 1)
> 
> 
> def hm(x):
>     x = int(round(x))
>     return "%d:%02d" % (x // 60, x % 60)
> 
> 
> def checkpoints(r):
>     out = []
>     pos = {}
>     for x in r["days"]:
>         for it in x["items"]:
>             pos[it["title"]] = it
>         if x["date"].weekday() == 6 and pos:  # Sundays
>             out.append((x["date"], "; ".join("%s %s" % (t, ("p. %d" % round(it["to"]) if it["kind"] == "pages" else hm(it["to"]))) for t, it in pos.items() if it["to"] < next(b["units"] for b in r["books"] if b["title"] == t) - 1e-6) or "all current books done"))
>     return out
> 
> 
> def report(r, m, mode):
>     hi = [f for f in r["findings"] if f[0] == "high"]
>     out = ["# %s" % m["name"], ""]
>     tot_min = sum(x["planned"] for x in r["days"])
>     out.append("Start %s, %s mode, %d buffer day(s) before each deadline, catch-up days: %s. Planned reading: %d h %02d min over %d days." % (
>         m["start"], mode, m["buffer"], ", ".join(sorted(m["catch"], key=DAYS.index)) or "none", tot_min // 60, tot_min % 60, len(r["days"])))
>     out += ["", "**Verdict: %s**" % ("%d book(s) cannot be finished by their deadline - change the plan" % len(hi) if hi else "every deadline is met"), ""]
>     out += ["## Books", "", "| Book | Left | Est. time | Deadline | Finish by | Planned finish | Days spare | Avg per reading day |", "|---|---|---|---|---|---|---|---|"]
>     for b in r["all_books"]:
>         left = b["units"] - b["done"]
>         rd = [x for x in r["days"] if any(it["title"] == b["title"] for it in x["items"])]
>         avg = left / len(rd) if rd else 0
>         spare = (b["deadline"] - b["finish"]).days if b.get("finish") and b["deadline"] else None
>         out.append("| %s | %s | %s | %s | %s | %s | %s | %s |" % (
>             b["title"], ("%d pp" % round(left)) if b["kind"] == "pages" else hm(left) + " audio", hm(b["need"]) + " h",
>             "%s %s" % (b["deadline"], "(%s)" % b["event"] if b["event"] else "") if b["deadline"] else "-",
>             b["target"] or "-", b.get("finish") or ("done" if b["need"] <= 0 else "NOT IN TIME"),
>             "-" if spare is None else spare, ("%.0f pp" % avg) if b["kind"] == "pages" else hm(avg)))
>     out += ["", "## Findings", ""]
>     out += ["- **%s %s** %s" % (s.upper(), c, msg) for s, c, msg in r["findings"]] or ["- none"]
>     out += ["", "## Day by day", "", "| Date | Day | Minutes | Read | Note |", "|---|---|---|---|---|"]
>     events = {}
>     for b in r["all_books"]:
>         if b["deadline"]:
>             events.setdefault(b["deadline"], []).append("DEADLINE %s%s" % (b["title"], " - " + b["event"] if b["event"] else ""))
>             if b["target"] and b["target"] != b["deadline"]:
>                 events.setdefault(b["target"], []).append("finish-by %s" % b["title"])
>     for x in r["days"]:
>         note = [x["note"]] if x["note"] else []
>         if x["note"] == "catch-up day" or (x["planned"] < 0.5 and x["avail"] > 0):
>             note = ["catch-up / spare (%d min available)" % x["avail"]] if x["avail"] > 0 else note
>         note += events.get(x["date"], [])
>         if m["max_session"] and x["planned"] > m["max_session"] + 0.5:
>             note.append("2 sessions")
>         out.append("| %s | %s | %s | %s | %s |" % (x["date"], x["date"].strftime("%a"), round(x["planned"]) if x["planned"] >= 0.5 else "-",
>                                                "; ".join(fmt_item(it) for it in x["items"]) or "-", "; ".join(note)))
>     cps = checkpoints(r)
>     if cps:
>         out += ["", "## Weekly checkpoints (where you should be by Sunday night)", ""]
>         out += ["- %s: %s" % (d, s) for d, s in cps]
>     out += ["", "## If you fall behind", ""]
>     for b in r["books"]:
>         if b["kind"] != "pages" or not b["deadline"]:
>             continue
>         rd = [x for x in r["days"] if any(it["title"] == b["title"] for it in x["items"])]
>         if not rd:
>             continue
>         day_pp = sum(it["to"] - it["from"] for x in rd for it in x["items"] if it["title"] == b["title"]) / len(rd)
>         spare = [x for x in r["days"] if x["date"] <= b["deadline"] and x["date"] >= rd[0]["date"] and x["avail"] > 0 and x["planned"] < 0.5]
>         out.append("- %s: a missed day costs about %d pages. Make them up on %s, or add %d pages to each of the next 3 reading days. Re-plan any time with `--from <date> --at \"%s=<page>\"`." % (
>             b["title"], round(day_pp), ("the spare day(s) " + ", ".join(str(x["date"]) for x in spare[:3])) if spare else "no spare day before the deadline", math.ceil(day_pp / 3), b["title"]))
>     out.append("")
>     return "\n".join(out)
> 
> 
> # ---------------------------------------------------------------- self-test
> def self_test():
>     tests = []
>     def t(name, cond):
>         tests.append((name, bool(cond)))
>     def run(cfg, mode="even", **kw):
>         m = load(cfg, **kw)
>         return plan(m, mode), m
>     base = {"start": "2026-11-02", "reader": {"words_per_minute": 250, "words_per_page": 250}, "minutes": 30, "buffer_days": 0}
>     r, m = run(dict(base, books=[{"title": "A", "pages": 60, "deadline": "2026-11-08"}]), "asap")
>     t("asap: 30 pages/day at 1 page/min finishes day 2", r["books"][0]["finish"] == datetime.date(2026, 11, 3))
>     r, m = run(dict(base, books=[{"title": "A", "pages": 70, "deadline": "2026-11-08"}]))
>     t("even: spread over the week (~10 min/day + 3% headroom)", r["books"][0]["finish"] >= datetime.date(2026, 11, 7) and 10 <= r["days"][0]["planned"] <= 10.31)
>     r, m = run(dict(base, books=[{"title": "A", "pages": 300, "deadline": "2026-11-08"}]))
>     t("infeasible -> RP01 high", any(f[1] == "RP01" and f[0] == "high" for f in r["findings"]))
>     t("RP01 suggests extra minutes", any("+13 min" in f[2] for f in r["findings"] if f[1] == "RP01"))
>     r, m = run(dict(base, buffer_days=2, books=[{"title": "A", "pages": 70, "deadline": "2026-11-08"}]))
>     t("buffer days: finish 2 days early", r["books"][0]["finish"] == datetime.date(2026, 11, 6))
>     r, m = run(dict(base, catch_up_days=["sun"], books=[{"title": "A", "pages": 60, "deadline": "2026-11-08"}]))
>     t("catch-up Sunday gets no planned reading", r["days"][-1]["planned"] == 0 and r["books"][0]["finish"] == datetime.date(2026, 11, 7))
>     r, m = run(dict(base, exceptions=[{"dates": "2026-11-03..2026-11-04", "minutes": 0, "note": "trip"}], books=[{"title": "A", "pages": 50, "deadline": "2026-11-08"}]))
>     t("exception range has no reading", all(x["planned"] == 0 for x in r["days"][1:3]))
>     two = [{"title": "Late", "pages": 30, "deadline": "2026-11-20"}, {"title": "Soon", "pages": 60, "deadline": "2026-11-04"}]
>     r, m = run(dict(base, books=two))
>     t("earliest deadline first", r["days"][0]["items"][0]["title"] == "Soon")
>     t("tight segment then lighter load", r["load"][0] > 0.6 and r["load"][5] < 0.2)
>     r, m = run(dict(base, books=[{"title": "A", "pages": 70, "deadline": "2026-11-08"}]), at={"A": 36})
>     t("--at resumes from page", abs(sum(x["planned"] for x in r["days"]) - 35) < 0.01)
>     r, m = run(dict(base, books=[{"title": "W", "words": 25000, "deadline": "2026-11-08"}]))
>     t("word count -> pages via words_per_page", r["all_books"][0]["units"] == 100)
>     r, m = run(dict(base, books=[{"title": "H", "pages": 70, "difficulty": 1.5, "deadline": "2026-11-08"}]))
>     t("difficulty scales time", abs(r["books"][0]["need"] - 105) < 0.01)
>     r, m = run(dict(base, books=[{"title": "Au", "audio_minutes": 300, "speed": 1.5, "deadline": "2026-11-08"}]))
>     t("audiobook at 1.5x = 200 min", abs(r["books"][0]["need"] - 200) < 0.01 and any(f[1] == "RP06" for f in r["findings"]))
>     r, m = run(dict(base, books=[{"title": "C", "pages": 70, "deadline": "2026-11-08", "chapters": [1, 12, 23, 31, 42, 55]}]))
>     ends = [round(it["to"]) for x in r["days"] for it in x["items"]]
>     t("chapter snapping stops at chapter ends", 11 in ends and 22 in ends and ends[-1] == 70)
>     t("one item per book per day", all(len({it["title"] for it in x["items"]}) == len(x["items"]) for x in r["days"]))
>     t("page ranges do not overlap", all(fmt_item(it) for x in r["days"] for it in x["items"]) and
>       [int(round(it["from"])) for x in r["days"] for it in x["items"]][1:] == [int(round(it["to"])) for x in r["days"] for it in x["items"]][:-1])
>     r, m = run(dict(base, max_session_minutes=20, minutes=60, books=[{"title": "A", "pages": 300, "deadline": "2026-11-08"}]))
>     t("long sessions -> RP03", any(f[1] == "RP03" for f in r["findings"]))
>     r, m = run(dict(base, books=[{"title": "A", "pages": 200, "deadline": "2026-11-08"}]))
>     t("tight plan -> RP04 or RP01", any(f[1] in ("RP04", "RP01") for f in r["findings"]))
>     r, m = run(dict(base, books=[{"title": "A", "pages": 30}, {"title": "B", "pages": 60, "deadline": "2026-11-05"}]))
>     t("undated book after dated ones", r["books"][-1]["title"] == "A" and r["books"][-1]["finish"])
>     r, m = run(dict(base, books=[{"title": "A", "pages": 20, "start_page": 21}]))
>     t("finished book -> RP05", any(f[1] == "RP05" for f in r["findings"]))
>     t("pages_per_hour", abs(load(dict(base, reader={"pages_per_hour": 30}, books=[{"title": "P", "pages": 30}]))["books"][0]["unit_min"] - 2) < 1e-9)
>     for bad in [dict(base, books=[]), dict(base, books=[{"title": "x"}]), dict(base, minutes={"funday": 3}, books=[{"title": "a", "pages": 3}]),
>                 dict(base, books=[{"title": "a", "pages": 3, "deadline": "2026-13-01"}])]:
>         try:
>             run(bad); okk = False
>         except InputError:
>             okk = True
>         t("bad input rejected: %s" % (list(bad.get("minutes", {})) if isinstance(bad.get("minutes"), dict) else (bad["books"][0] if bad["books"] else "no books")), okk)
>     r, m = run(dict(base, books=[{"title": "Old", "pages": 30, "deadline": "2026-10-01"}]))
>     t("passed deadline -> RP05, planned without deadline", any(f[1] == "RP05" for f in r["findings"]) and r["books"][0]["finish"])
>     rep = report(*run(dict(base, books=two)), "even")
>     t("report has verdict, day table and catch-up advice", "Verdict" in rep and "| Date |" in rep and "If you fall behind" in rep)
>     for name, okk in tests:
>         print(("PASS  " if okk else "FAIL  ") + name)
>     n = sum(1 for _, okk in tests if okk)
>     print("%d/%d passed" % (n, len(tests)))
>     return 0 if n == len(tests) else 1
> 
> 
> def main(argv=None):
>     ap = argparse.ArgumentParser(description=__doc__.split("\n")[0])
>     ap.add_argument("plan", nargs="?")
>     ap.add_argument("--mode", choices=["even", "asap"], default="even")
>     ap.add_argument("--from", dest="start", help="re-plan from this date (YYYY-MM-DD)")
>     ap.add_argument("--at", action="append", default=[], help='"Title=page" (or "Title=minute" for audiobooks): where you are now')
>     ap.add_argument("--json", action="store_true")
>     ap.add_argument("--self-test", action="store_true")
>     a = ap.parse_args(argv)
>     if a.self_test:
>         return self_test()
>     if not a.plan:
>         ap.error("plan JSON required (or --self-test)")
>     try:
>         try:
>             cfg = json.load(open(a.plan, encoding="utf-8"))
>         except (OSError, ValueError) as e:
>             raise InputError(str(e))
>         at = {}
>         for s in a.at:
>             if "=" not in s:
>                 raise InputError("--at needs Title=page, got %r" % s)
>             k, v = s.rsplit("=", 1)
>             try:
>                 at[k.strip()] = float(v)
>             except ValueError:
>                 raise InputError("--at page must be a number, got %r" % v)
>         titles = {b.get("title") for b in cfg.get("books", [])} if isinstance(cfg, dict) else set()
>         for k in at:
>             if k not in titles:
>                 raise InputError("--at: no book titled %r" % k)
>         m = load(cfg, a.start, at)
>         r = plan(m, a.mode)
>     except (InputError, KeyError, TypeError, ValueError) as e:
>         print("error: %s" % e, file=sys.stderr)
>         return 2
>     if a.json:
>         out = {"books": [{"title": b["title"], "deadline": str(b["deadline"]) if b["deadline"] else None, "finish": str(b.get("finish")) if b.get("finish") else None,
>                           "minutes_needed": round(b["need"])} for b in r["all_books"]],
>                "days": [{"date": str(x["date"]), "minutes": round(x["planned"]), "read": [fmt_item(it) for it in x["items"]]} for x in r["days"]],
>                "findings": [{"severity": s, "code": c, "message": msg} for s, c, msg in r["findings"]]}
>         print(json.dumps(out, indent=2))
>     else:
>         print(report(r, m, a.mode))
>     return 1 if any(f[0] == "high" for f in r["findings"]) else 0
> 
> 
> if __name__ == "__main__":
>     sys.exit(main())

---
[← Back to Coding & Development](README.md) · [Main index](../../README.md)