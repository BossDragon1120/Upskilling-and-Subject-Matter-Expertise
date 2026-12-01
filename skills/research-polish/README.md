# Research Polish

**What it does:** turns a deep-dive brief (usually from [`topic-deep-dive-brief`](../topic-deep-dive-brief/SKILL.md)) plus my reaction to it into a one-page research note I can reread in a minute and teach from.

**Design choices**
- **Three things kept separate:** what the research found, what I think, and what's still open. A brief is Claude's research; the note is my learning, and the two never blur.
- **No take, no "My take".** If I haven't said what I think, the skill asks two short questions instead of writing one for me.
- **Numbers need a source and a date** to be carried into the note, so anything that reaches a video can be checked.
- **Ends with teachable moments**, favoring my own angle, for the [topic-picker](https://github.com/BossDragon1120/Little-Panda-Studio/blob/main/agents/topic-picker.md) agent.
