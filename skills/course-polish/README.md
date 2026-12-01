# Course Polish

**What it does:** turns rough notes from one course module (typed, dictated or screenshotted) into a clean module note in my own words, adds new terms to the glossary, keeps the course index up to date, and drafts teachable moments for video.

**Design choices**
- **My understanding, not the course.** Nothing gets added from Claude's own knowledge, and the course is paraphrased, so the note shows what I actually learned and never stands in for the course.
- **Raw stays raw.** The original notes are kept, collapsed, at the bottom of each note.
- **Gaps get flagged, not filled.** Anything unclear or possibly wrong goes under "Questions I still have".
- **Terms become glossary entries**, linked back to the module where I learned them.
- **Ends with teachable moments**, which the [topic-picker](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/topic-picker.md) agent turns into video ideas with hooks.
