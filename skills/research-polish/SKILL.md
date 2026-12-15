---
name: research-polish
description: Use after a deep dive or research session (often a topic-deep-dive-brief doc) when Dana wants to keep what she learned, adds her own take, or says "save this to my research notes". Turns the research plus her reactions into a short research note in the Field-Notes repo that keeps her view separate from the source material, carries sourced numbers forward, and drafts teachable moments for TikTok.
---

# Research Polish

Turn a piece of research (usually a 5–10 page brief Claude wrote with the `topic-deep-dive-brief` skill) and Dana's reaction to it into a one-page note that she can reread in a minute and teach from.

The hard part is honesty about authorship. A brief is Claude's research; the note is Dana's learning. If the two blur, the repo ends up full of "Dana's views" she never held, and videos built on them. So this skill keeps three things visibly separate: **what the research found**, **what Dana thinks**, and **what's still open**.

## Inputs
- The research: a brief doc (Claude Docs link or file), a set of sources, or research done earlier in the chat.
- Dana's take: a dictation, comments, or answers in chat. If she hasn't given one, ask two short questions before writing: *What surprised you?* and *What do you think it means, for you or for the people you'd teach?* Don't write a "My take" section without her answer.

## Steps

1. **Read the research and Dana's take.** Note which numbers and claims she reacted to; those are the ones worth keeping.

2. **Keep the raw take.** Paste Dana's dictation or comments, unedited, into the collapsed "Raw take" block at the bottom.

3. **Write the note** at `research/<ai|tech|business>/<topic-slug>.md` from `templates/research.md`, keeping its header exactly:
   - `type: research`, `subject` (`ai | tech | business | m&a`), `brief:` link to the full brief, `date` = today, `video: none`, `status: draft` unless Dana says it's done.
   - **The topic in one line.**
   - **What the research found:** 5–8 bullets, the findings that matter most, in plain language. These come from the brief and its sources.
   - **Key numbers:** at most 6, each with its source and "as of" date, copied from the brief exactly. If the brief has no source or date for a number, leave the number out. A number without a source can't go into a video.
   - **My take:** Dana's view, from her own words only: what surprised her, what she thinks it means, what changed in her thinking.
   - **Teachable moments:** 1–3 bullets as `**Hook:** … — **Idea:** …`, favoring ideas tied to her take; that's the angle no one else has.
   - **Open questions:** what the research couldn't answer or where sources disagreed.
   - **Sources:** the brief, then the 3–5 primary sources that carry the key findings.

4. **Pick the folder by the main subject.** `ai`, `tech` or `business`. M&A topics go in `business` with `subject: m&a` in the header.

5. **Capture agent ideas** with the `agent-idea-capture` skill: any manual, slow or judgment-heavy work Dana or the source describes becomes a candidate agent, logged in `agent-ideas.md` and listed in the note's "Agent ideas" section. Skip it if nothing qualifies.
6. **Commit** with the message `Research: <Topic> (<YYYY-MM-DD>)`.

7. **Reply** with: Dana's take as written (so she can correct it), the teachable moments, any numbers you dropped for lack of a source, and any agent ideas you logged. If the note is marked `done`, offer to make a video from it with the **video-producer** agent (Little-Panda-Studio).

## Example
Brief: *"Custom AI chips: hyperscalers designing their own silicon…"* Dana's take: *"didn't realize google's been doing TPUs for 10 years, makes nvidia's lead feel less permanent. people think chips are only nvidia."*

Becomes, in part:
- **What the research found:** "The largest cloud providers design their own AI chips to cut cost and dependence on a single supplier." (from the brief)
- **My take:** "I hadn't realized Google has been building its own AI chips for about a decade. It makes Nvidia's lead feel less permanent than I'd assumed."
- **Teachable moments:** "**Hook:** Nvidia isn't the only one making AI chips. — **Idea:** why the big clouds build their own, and what that means for Nvidia's lead."

The "about a decade" stays only if the brief gives a sourced date for it.

## Rules
- **Never put words in Dana's mouth.** "My take" is hers or it's empty.
- **Numbers need a source and a date** to be kept.
- **Paraphrase sources.** At most one short quote, under 15 words.
- **One page.** If it's running long, cut findings, not Dana's take.
