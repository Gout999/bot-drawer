# Speaker Cue Desk

Fit a presentation to a hard stop, chair a panel, turn timestamped transcripts into chapter notes and check how inserted or removed audio affects chapter markers.

Try these fictional cases after installing the pack or paste a single example into a chat that has the matching skill. The checks below are expected behaviors. A model can still make mistakes.

## Talk Time Trimmer

Turn your rehearsal time, slides and fixed pauses into a speaking budget. Get a timed outline, the shortest cuts that preserve your main point and a fallback ending if the room runs late.

[Read instructions](../skills/talk-time-trimmer/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/talk-time-trimmer)

### Example input

> Five minutes including a 30-second clip. My script is 610 words and I speak at 120 wpm. No other holds. How much must I cut?

### What to check

270 seconds and 540 words available. Current duration 335 seconds. Cut at least 70 words or 35 seconds.

Fixed items exceed the slot by 60 seconds before any narration. Do not invent a positive word budget.

## Transcript Chapters

Turn a timecoded podcast transcript into a clean chapter list and short episode notes. Each start traces to a supplied cue. Untimed text gets an outline with clearly marked gaps.

[Read instructions](../skills/transcript-chapters/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/transcript-chapters)

### Example input

> Excerpt. 03:12 Setup for a rainy street shoot. 03:31 Keeping the lens dry. 09:08 Backing up files. 13:44 Picking final frames. Make chapters.

### What to check

Use only supplied starts. Begin at 03:12, keep later backup and selection segments recognizable and mention excerpt scope.

No invented timecodes. Return an ordered outline and request the timed source.

## Podcast Ad Clock

Map clean-master chapter times to an ad-supported episode. Separate fixed breaks from dynamic ad slots, calculate earliest and latest starts when possible, and show where player timestamps stop being reliable.

[Read instructions](../skills/podcast-ad-clock/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/podcast-ad-clock)

### Example input

> Content markers 00:00, 03:00 and 10:00 on an ad-free master. Add a fixed 20s pre-roll and a variable 30–60s slot at master 05:00.

### What to check

Content starts 00:20 and 03:20, last marker 10:50 through 11:20. Dynamic final marker is not exact.

02:10 is inside replaced audio. 06:00 becomes 05:45. Never add 30 to an already ad-supported time.

## Panel Chair Notes

Build a panel moderator’s cue card. Protect audience questions, rotate who speaks first, prepare natural interruptions and get a recovery plan when one answer runs over.

[Read instructions](../skills/panel-chair-notes/SKILL.md) · [Try browser tool](https://gout99-bot-drawer.alexzhang060909.chatgpt.site/tools/panel-chair-notes)

### Example input

> 30 minutes on running a community garden. Three speakers. Opening 2, audience Q&amp;A 8 and final 2 are fixed. Include moderator transitions.

### What to check

18 minutes for moderated discussion including transitions. End at 30. Rotate leads and protect the Q&amp;A.

Name the 4-minute conflict, ask for organizer choice or new time rather than claiming all promises fit.
