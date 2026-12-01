# Podcast Whisper

**What it does:** turns a quick spoken reflection on a podcast episode (usually M&A Science) into an episode note, and captures the agent ideas it suggests.

**Design choices**
- **Episode facts come from the episode page**, not from memory.
- **Agent ideas in a fixed shape:** pain → agent (inputs → output) → who uses it. Ideas Claude suggests rather than me are marked *(suggested)*.
- **One backlog, no duplicates.** A repeat idea gets another source, not another row in [`agent-ideas.md`](../../agent-ideas.md).
- **Raw dictation is kept**, collapsed at the bottom of the note.
- **Teachable moments** at the end are what [Little Panda Studio](https://github.com/BossDragon1120/Little-Panda-Studio) turns into videos.
