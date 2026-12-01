# Podcast Polish

**What it does:** turns a quick spoken reflection on a podcast episode (usually M&A Science) into an episode note, and captures the agent ideas it suggests.

**Design choices**
- **Episode facts come from the episode page**, not from memory.
- **Agent ideas from practitioners**, captured with the shared [`agent-idea-capture`](../agent-idea-capture/SKILL.md) skill into one deduplicated backlog, [`agent-ideas.md`](../../agent-ideas.md).
- **Raw dictation is kept**, collapsed at the bottom of the note.
- **Teachable moments** at the end are what [Little Panda Studio](https://github.com/BossDragon1120/Little-Panda-Studio) turns into videos.
