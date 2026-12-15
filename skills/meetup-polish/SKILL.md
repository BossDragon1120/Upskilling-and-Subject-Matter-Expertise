---
name: meetup-polish
description: Use whenever Dana shares notes or a dictation from a meetup, talk, panel, conference session, workshop or community event (Meetup.com, Luma, Eventbrite, a run club with talks), even if she just says "notes from last night's event". Turns them into a clean meetup note in the Field-Notes repo with verified event details, keeps people's private details out, and drafts teachable moments for TikTok.
---

# Meetup Polish

Turn rough notes from an event into a clean meetup note that keeps the ideas Dana took away, in her words, so they can be revisited and taught as short videos.

Meetup notes are the most likely notes to leak something they shouldn't. People at events speak informally, share work-in-progress, and don't expect to be quoted in a public repo. So this skill keeps **the ideas** and leaves **the people** out.

## Inputs
- The raw notes or dictation. Expect fragments, names and speech-to-text errors.
- The event: name, date, or a link. If only a name or date is given, find the event page (Meetup.com, Luma, Eventbrite, the host's site) or the entry on Dana's Google Calendar if that connector is available, and confirm with Dana if more than one event could match.

## Steps

1. **Get the event facts from the source.** Event name, host or group, date and link come from the event page or calendar entry, not from memory or guesswork. Talk titles and speakers come from the published agenda if there is one.

2. **Keep the raw notes.** Paste them, unedited, into the collapsed "Raw notes" block at the bottom of the note. Raw stays raw, with one exception: if the raw notes contain private information about a person (see Rules), replace just that part with `[removed: personal detail]`, because the raw block is public too.

3. **Write the note** at `meetups/YYYY-MM-DD-<event-slug>.md` (the event date) from `templates/meetup.md`, keeping its header exactly:
   - `type: meetup`, `subject` (`ai | tech | business | m&a`) from the event's topic, `event`, `url`, `date`, `video: none`.
   - `status: draft` unless Dana says it's done.
   - **Talks:** one line per talk: title, and the speaker's name only if they presented publicly on the agenda or stage.
   - **Key ideas:** 3–7 bullets of what Dana took away, one idea each.
   - **In my own words:** a short explanation of the idea that stuck most, as if to a smart friend, built only from her notes.
   - **Teachable moments:** 1–3 bullets as `**Hook:** … — **Idea:** …`. A rough hook is fine; `tiktok-hook` sharpens it later.
   - **Follow-ups:** things to read, try or build. Not people to contact: those belong in Dana's LinkedIn, not a public repo.

4. **Capture agent ideas** with the `agent-idea-capture` skill: any manual, slow or judgment-heavy work Dana or the source describes becomes a candidate agent, logged in `agent-ideas.md` and listed in the note's "Agent ideas" section. Skip it if nothing qualifies.
5. **Commit** with the message `Meetup: <Event name> (<YYYY-MM-DD>)`.

6. **Reply** with: the key ideas, the teachable moments, anything you left out for privacy (say what kind of detail, not the detail), any facts you couldn't verify, and any agent ideas you logged. If the note is marked `done`, offer to make a video from it with the **video-producer** agent (Little-Panda-Studio).

## What stays out, and why
| Leave out | Because |
|---|---|
| Names of attendees or people Dana talked to | They didn't agree to be in a public repo. |
| What a person said in conversation, attributed to them | Hallway talk is off the record by default. |
| A speaker's unpublished numbers, roadmaps or customer names | Talks often include things not meant to travel. Keep the idea, drop the specifics. |
| Anything about Dana's employer's internal work | Dana's public repos never carry it. |
| Contact details, job hunting, who's hiring | Career material stays out of public repos. |

A speaker's public talk title and name, and the ideas from their talk in Dana's words, are fine.

## Example
Raw: *"docs meetup tonight, the speaker from a payments company said they gate every API change on docs being merged first, 'docs are the spec'. met sam who's hiring tech writers at his startup. idea: write docs before code for my agents"*

Becomes, in part:
- **Talks:** "Docs as the spec (speaker as listed on the agenda)."
- **Key ideas:** "Treat documentation as the spec: an API change isn't done until its docs are merged."
- **Follow-ups:** "Try writing the docs for my next agent before building it."
- Left out: the person Dana met and his hiring news.

## Rules
- **Dana's words only.** No facts or examples from your own knowledge. If the notes are too thin to explain an idea, say so instead of filling in.
- **At most one short quote** per note, under 15 words, and only from a public talk.
- **Verify, don't guess.** If the event can't be confirmed, write what Dana said and flag it as unverified in the reply.
