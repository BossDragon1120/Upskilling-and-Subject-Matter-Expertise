# 📚 Learn and Reflect

Everything I learn and how my thinking changes, in one place: **courses, meetups, research, books and podcasts**, organized by content type. Writing it down is how I learn, and teaching it is how I find out whether I really understand it.

This repo combines what used to be *Upskilling & Subject Matter Expertise* and *Book & Podcast Whispers*. Both histories are kept.

## Content types

| Type | Folder | How it gets here | Rhythm |
|---|---|---|---|
| 🎓 **Courses** | `courses/<course>/NN-<module>.md` | My notes, then [`course-polish`](skills/course-polish/SKILL.md) | As I take them |
| 🧑‍🤝‍🧑 **Meetups** | `meetups/YYYY-MM-DD-<event>.md` | My notes, then [`meetup-polish`](skills/meetup-polish/SKILL.md) | As I go |
| 🔎 **Research** | `research/<ai\|tech\|business>/<slug>.md` | A [`topic-deep-dive-brief`](skills/topic-deep-dive-brief/SKILL.md), then my take with [`research-polish`](skills/research-polish/SKILL.md) | When a topic matters |
| 📖 **Books** | `books/YYYY-MM-<book>/` | Margin notes, dictated with Wispr Flow, then [`book-polish`](skills/book-polish/SKILL.md) | One a month |
| 🎧 **Podcasts** | `podcasts/<show>/YYYY-MM-DD-<episode>.md` | Notes, dictated, then [`podcast-polish`](skills/podcast-polish/SKILL.md) | One M&A Science episode a day |
| 🔤 **Glossary** | `glossary/<term>.md` | One term per file, in plain language | Ongoing |

Across all of them:
- **`threads/<theme>.md`** follows one idea across many sources, with dated entries that are never rewritten. That's the record of how my thinking changes.
- **[`agent-ideas.md`](agent-ideas.md)** is the backlog of agents worth building, in any area (M&A, content, learning, productivity, business ops). Every polish skill feeds it through the [`agent-idea-capture`](skills/agent-idea-capture/SKILL.md) skill, and each idea links to the note it came from.
- **[`reading-log.md`](reading-log.md)** and **[`listening-log.md`](listening-log.md)** keep one row per book and per episode.

## Layout

```
courses/  meetups/  research/  books/  podcasts/  glossary/   notes, by content type
threads/                 one file per recurring idea
agent-ideas.md           backlog of agent ideas
reading-log.md  listening-log.md
templates/               one template per note type
skills/                  one polish skill per note type, agent-idea-capture, topic-deep-dive-brief
.claude-plugin/          plugin manifest, so the skills install from this repo
```

Every note starts with a small header so it can be sorted and picked up automatically:

```yaml
type: course-module | meetup | research | reflection | episode | term
subject: ai | tech | business | m&a
status: draft | done
video: none | idea | scripted | posted
```

## From notes to videos

These notes feed **[Little Panda Studio](https://github.com/BossDragon1120/Little-Panda-Studio)**, my TikTok studio for Business, Tech, AI and M&A explainers.

```
 this repo                                        Little Panda Studio
 ─────────                                        ───────────────────
 any note marked status: done
   └─ "## Teachable moments" ─▶ topic-picker (agent) ─▶ shortlist + hooks ─▶ I choose ─▶ video skill ─▶ episodes/
```

- The topic-picker agent only reads notes marked **`status: done`** whose `video` is `none` or `idea`. It suggests; I choose what gets made.
- Each bullet under **`## Teachable moments`** is one possible video.
- After a video is made, the note's `video` field moves to `scripted`, then `posted`, so nothing gets made twice.

## Ground rules
- **My words, not the source's.** Quotes are short and rare, so these notes never stand in for the course, book or episode.
- **Raw stays raw.** Dictations are kept unedited; only the written note gets polished.
- **Changes of mind are recorded, not erased.** Threads get new entries; old ones stay.
- **Public repo.** Nothing private, nothing about my employer's internal work, no private details about people.

## Install the skills in Claude Code
```
/plugin marketplace add BossDragon1120/Learn-and-Reflect
/plugin install learn-and-reflect@learn-and-reflect
```

Templates for new skills and agents, and the checker, live in [Dana-OS](https://github.com/BossDragon1120/Dana-OS).
