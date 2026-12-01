---
name: course-polish
description: Use whenever Dana shares notes, a dictation, a transcript excerpt or screenshots from a course, class, lecture, workshop or online module (DeepLearning.AI, Coursera, a YouTube course, a certification), even if she only says "here are my notes from module 3". Turns them into a clean module note in the Learn-and-Reflect repo, adds new terms to the glossary, updates the course index, and drafts teachable moments for TikTok.
---

# Course Polish

Turn rough notes from one course module into a clean, consistent module note that captures what Dana understood, in her words, so it can be studied later and taught as a short video.

The note is Dana's understanding of the course, not a copy of it. That matters for two reasons: writing an idea in your own words is how you find out whether you understand it, and these notes live in a public repo, so they must never stand in for the paid or copyrighted course.

## Inputs
- The raw notes: typed bullets, a Wispr Flow dictation, pasted transcript snippets or slide screenshots. Expect speech-to-text errors and half-sentences.
- The course and module. Work them out from the notes, the folder names under `courses/`, or the course's `README.md`. Ask only if they really can't be found.

## Steps

1. **Find the course folder.** Look in `courses/` for an existing folder for this course (folders are kebab-case, e.g. `agentic-ai`).
   - If it's a new course, create `courses/<course>/README.md` with: course name, provider, link, and status (`in progress`). Add "why I'm taking it" only if Dana said why; leave the line out otherwise.
   - Number the module from the course's own numbering (`02-reflection.md`), not from how many notes exist.

2. **Keep the raw notes.** Paste them, unedited, into the collapsed "Raw notes" block at the bottom of the note. Raw stays raw: it's the record of what Dana actually wrote, and the polished note can always be checked against it.

3. **Write the note** at `courses/<course>/NN-<module-slug>.md` from `templates/module-notes.md`, keeping its header exactly:
   - `type: course-module`, `subject` from the course topic (`ai | tech | business | m&a`), `course: <folder>`, `source` with the course name and link, `date` = today, `video: none`.
   - `status: draft` unless Dana says the note is done. The topic-picker agent only reads notes marked `done`, so marking one done is her call.
   - **Key ideas:** 3–7 bullets, one idea each, in plain language.
   - **In my own words:** a short explanation, as if to a smart friend, built only from what's in the notes. Fix speech-to-text errors and cut repetition, but don't add facts, examples or opinions Dana didn't give. If a gap makes the explanation shaky, say so in "Questions I still have" rather than filling it in.
   - **Teachable moments:** 1–3 bullets, each one idea that could carry a 60–90 second video, written as `**Hook:** … — **Idea:** …`. A rough hook is fine here; the `tiktok-hook` skill sharpens it later.
   - **Terms:** each term the course introduced that Dana noted, with a one-line definition in plain words.
   - **Questions I still have:** anything Dana flagged as unclear, plus anything that looks wrong or contradictory in the notes. Flag it; don't silently correct it.
   - **Sources:** the course and module link, plus any reading the module pointed to.

4. **Add new terms to the glossary.** For each term not already in `glossary/`, create `glossary/<term>.md` from `templates/term.md` with `status: draft` and a `Learned from` link back to this note. Fill only the fields the notes support; leave "Example in the wild" and "Often confused with" as `…` if the notes don't cover them. If the term already exists, add this module to its sources instead of rewriting it.

5. **Update the course index.** Add or update this module's line in `courses/<course>/README.md`: number, title, link to the note, status.

6. **Capture agent ideas** with the `agent-idea-capture` skill: any manual, slow or judgment-heavy work Dana or the source describes becomes a candidate agent, logged in `agent-ideas.md` and listed in the note's "Agent ideas" section. Skip it if nothing qualifies.
7. **Commit** with the message `Course: <Course name> M<NN> <module title>`.

8. **Reply** with: the "In my own words" paragraph, the teachable moments, any questions or possible errors you flagged, the glossary terms you added, and any agent ideas you logged. If the note is marked `done`, offer to run the **topic-picker** agent (Little-Panda-Studio) on it to shortlist video ideas with hooks.

## Example

Raw: *"mod 2 reflection pattern basically the model checks its own work, write then critique then rewrite, andrew said it helps code a lot esp with unit tests as the critic, cheap to add. question: when does it make things worse??"*

Becomes, in part:
- **Key ideas:** "Reflection: the model drafts, critiques its own draft, then revises." · "It works best when the critique has an outside signal, like unit tests for code." · "It's cheap to add to an existing workflow."
- **Teachable moments:** "**Hook:** Your AI can grade its own homework. — **Idea:** the draft → critique → rewrite loop, and why an outside check like tests makes it work."
- **Questions I still have:** "When does reflection make the output worse?"

Notice what isn't there: no benchmark numbers, no extra examples, nothing the notes didn't say.

## Rules
- **Dana's words and understanding only.** No facts, figures or examples from your own knowledge, even correct ones. If something important seems missing, ask or flag it.
- **Paraphrase the course.** At most one short quote per note, under 15 words. No slide text, transcripts or exercises copied in.
- **Public repo.** Nothing about Dana's employer's internal work, and no personal details about instructors or classmates beyond what's public (an instructor's name and course title are fine).
