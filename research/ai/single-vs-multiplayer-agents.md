---
title: "Single-player vs multiplayer AI agents"
type: research
subject: ai                 # ai | tech | business | m&a
brief: ""                   # researched in chat on 2026-12-01; sources below
date: 2026-12-01
status: draft               # draft | done
video: none                 # none | idea | scripted | posted   (updated by Little Panda Studio)
---

# Single-player vs multiplayer AI agents

**The topic in one line:** a single-player AI is your personal assistant, acting as you; a multiplayer AI is a teammate with its own identity, working from context, memory and permissions that belong to the team.

## What the research found
- **Where most AI starts:** single-player mode, one person typing alone into a chat window. Atlassian argues that speeds up individuals but doesn't move the needle for a team.
- **Identity:** a single-player agent is an extension of you. A multiplayer agent operates as itself, with its own identity (Claude Academy).
- **Credentials:** a single-player assistant uses your connected accounts (Google Drive, GitHub, your calendar) and acts on your behalf. In Claude Tag, a multiplayer agent has its own account in each system: it posts in Slack as the Claude app, opens pull requests as the Claude GitHub App, and queries a data warehouse through a service account an admin sets up.
- **Access to context:** a single-player agent knows what you know. A multiplayer agent draws on context shared across the team. In Claude Tag, each private channel has its own identity, so what Claude learns in a private channel doesn't appear in the wider workspace.
- **Memory:** a multiplayer agent's memory builds up from everyone who works with it (Claude Academy). With single-player AI, every employee rebuilds the same context on their own (ThoughtSpot).
- **Who decides access:** a single-player agent has whatever you have. For a multiplayer agent, the team decides what it can access. In Claude Tag, admins set a workspace baseline and override it per channel, for example read-only warehouse access in a general channel and write access in the data team's private one.
- **Logs and off switch (Claude Tag):** every routine, memory write and network call made with the agent's credentials is recorded, and its actions also land in each connected system's own logs. Revoking the agent identity ends its access everywhere it was used.
- **Why it matters now:** agents schedule their own tasks and respond to events after the person who asked has logged off. When several people are steering one agent, "act as the user" breaks down: whose permissions apply?

## Key numbers
| Number | What it measures | Source | As of |
|---|---|---|---|
| ~4 months | Reported doubling time of the length of task an AI agent can reliably complete on its own | Claude, "Agent identity in Claude Tag" | 2026-06-24 |

## My take
<!-- My words only. Two questions to answer: What surprised you? What do you think it means, for you or for the people you'd teach? -->

## Teachable moments
<!-- Each bullet = one possible 60–90 s video. Little Panda Studio reads this section. -->
- **Hook:** Is your AI single-player or multiplayer? — **Idea:** six differences, one per swipe: identity, credentials, context, memory, who decides access, logs and the off switch.
- **Hook:** When three people tag the same AI, whose permissions does it use? — **Idea:** why "act as the user" breaks down, and agent identity as the answer.

## Agent ideas
<!-- Captured with agent-idea-capture and logged in agent-ideas.md. One line each: **agent**: pain → inputs → output -->
- None from this research.

## Open questions
- Single-player sources say little about logs and revocation for personal assistants; the slides only state what the sources say.
- "Multiplayer AI" is a new label; vendors define it differently (shared agent vs shared live session). These notes follow Anthropic's definition.

## Sources
- Claude Academy, [How is a multiplayer agent different from traditional AI tools?](https://academy.claude.com/courses/building-effective-human-agent-teams/how-multiplayer-agents-differ)
- Noah Zweben, [Agent identity in Claude Tag: a new access model for autonomous, team-wide AI](https://www.claude.com/blog/agent-identity-access-model) (Claude, 2026-06-24)
- Atlassian, [The End of Single-Player AI](https://www.atlassian.com/blog/company-news/team26-europe-founder-update)
- ThoughtSpot, [Why Your Agents Should Belong to Everyone](https://www.thoughtspot.com/agentspot/blog/multiplayer-ai/multiplayer-ai-shared-agents)

---
<details><summary>Raw take</summary>

(paste my dictation or comments here, unedited)

</details>
