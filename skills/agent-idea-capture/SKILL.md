---
name: agent-idea-capture
description: Use whenever a note, book, podcast, course, meetup or research session surfaces work that's manual, repetitive, slow or full of judgment calls that an AI agent could take on, or when Dana says "that could be an agent" or "add that to my agent ideas". Called by every polish skill. Turns each opportunity into a concrete agent idea (pain, inputs, output, human gate) and logs it once in agent-ideas.md, in any area: M&A and integration, content, learning, productivity, business operations.
---

# Agent Idea Capture

Spot agent opportunities in what Dana learns and keep one clean, deduplicated log of them in `agent-ideas.md`. The log is her backlog of agents worth building: ideas get explored, promoted to the Dana-OS registry, and built.

A good agent idea starts with **a real pain someone described**, not with "AI could help with X". The pain is what makes an idea worth building and what makes it explainable to others, so every idea in the log names one.

## Where ideas come from
Look for moments where Dana or a source describes work that is:
- **Manual and repetitive:** copying, reconciling, chasing updates, reformatting.
- **Slow:** waiting on people or information, long lead times, things that pile up.
- **Judgment-heavy but patterned:** triage, prioritizing, first drafts, spotting risks, where an agent can do the first pass and a person decides.
- **Dana's own friction:** anything in her notes like "I wish…", "this took forever", "every time I have to…".

Ideas can be about any area: M&A and integration, Little Panda content, learning, personal productivity, business operations, or something else.

## Steps

1. **Find candidates** in the note you're working on (or what Dana just said). At most **3 per note**: fewer, sharper ideas beat a long list nobody revisits.

2. **Shape each one** as:
   - **Agent:** a short role name (`raid-log-drafter`, `meetup-notes-collector`). M&A and integration agents keep the standard M&A term in the name (status update, RAID log, exec brief, dependency mapper, stakeholder comms).
   - **Pain it removes:** one sentence, in the words of whoever described it.
   - **Inputs → output:** what it reads, what it produces.
   - **Who uses it:** the role that would run it.
   - **Human gate:** what a person approves before anything leaves the agent. Every Dana-OS agent drafts; a person decides.
   - **Area:** `m&a` · `content` · `learning` · `productivity` · `business-ops` · `other`. For M&A, add the deal phase (e.g. `m&a · integration`).

3. **Mark where it came from.** If Dana said it or reacted to it, it's hers. If you're proposing it from the source material, add *(suggested)* after the agent name, so the log never claims ideas she didn't have.

4. **Check the log for duplicates.** Read `agent-ideas.md`. If the same pain is already there, add this note as another source on that row instead of a new row. More sources on one row is a signal the idea matters.

5. **Add new rows** to `agent-ideas.md` with status 💡 and a link back to the note. Also list the ideas under `## Agent ideas` in the note itself, as one line each: `**<agent>**: <pain> → <inputs → output>`.

6. **Report** the ideas you added and any rows that got a new source.

## Example
From a podcast note: *"guest said their IMO spends two days every week chasing workstream leads for status and stitching it into one deck. ugh, same."*

| # | Agent | Area | Pain it removes | Inputs → output | Who uses it | Human gate | Source | Status |
|---|---|---|---|---|---|---|---|---|
| 1 | `status-update-compiler` | m&a · integration | Two days a week chasing workstream leads and stitching status into one deck | Workstream updates, tracker → weekly integration status update draft | IMO lead | IMO lead reviews before it goes to the steering committee | [episode](podcasts/ma-science/…) | 💡 |

Dana reacted ("same"), so it's hers, not *(suggested)*.

## Rules
- **A pain, or it doesn't go in.** "An agent for M&A" isn't an idea; "two days a week chasing status" is.
- **Public repo.** Generalize anything that comes from Dana's own job: no employer name, internal systems, deal names or colleagues. Keep the pain, drop the specifics.
- **Don't build.** This skill logs ideas. Building starts when Dana moves one to 🔍 and it gets a row in the Dana-OS registry.
