---
title: "Where operating-system words come from: daemon, kernel, shell, cron, git"
type: research
subject: tech               # ai | tech | business | m&a
brief: ""                   # researched in chat on 2026-11-30; sources below
date: 2026-11-30
status: done                # draft | done
video: scripted             # none | idea | scripted | posted   (updated by Little Panda Studio)
---

# Where operating-system words come from

**The topic in one line:** the everyday words in computing that I used for my own "operating system" (kernel, daemons, git) come from physics, botany, Greek and British slang.

## What the research found
- **Daemon:** coined by Fernando Corbató's group at MIT's Project MAC in 1963, inspired by Maxwell's demon, an imaginary helper from 19th-century physics that sorts molecules and works tirelessly in the background. That's exactly what a daemon does: a program that runs in the background without being asked.
- **Daemon isn't evil.** It's an older spelling of "demon" from the Greek *daimon*, a guiding spirit, neither good nor bad. The popular acronym "Disk And Execution MONitor" came later; Corbató said it was new to him.
- **Pronunciation:** people say both "DEE-mun" and "DAY-mun".
- **Daemons you can name:** cron runs tasks on a schedule, sshd waits for incoming remote (SSH) connections, and syslogd keeps the system log. A process name ending in "d" traditionally marks it as a daemon. Corbató had trained as a physicist, and Maxwell's demon sorted molecules of different speeds between two chambers.
- **Kernel** comes from Old English *cyrnel*, "little seed", a diminutive of *corn* (grain). An operating system was pictured as a nut: the kernel is the core that everything grows from, and the **shell** is the outer layer people touch.
- **Shell** was coined by Louis Pouzin at MIT around 1964–65, in a paper on how the Multics command language should work. Glenda Schroeder built the first Multics shell from his design; it's the ancestor of the Unix shell still used today.
- **Cron**, the classic scheduled-task daemon, is named for the Greek *chronos*, time. Ken Thompson is reported to have confirmed this in a private message to Brian Kernighan. It shipped with Version 7 Unix in 1979.
- **Git** (the "Git" in GitHub) is version control: it keeps track of changes to a project's files. Linus Torvalds, the creator of Linux, wrote it in April 2005 after the Linux project lost free use of its previous tool (BitKeeper). "Git" is mild British slang for an unpleasant or silly person; Torvalds joked that he names all his projects after himself, "first Linux, now git".

## Key numbers
| Number | What it measures | Source | As of |
|---|---|---|---|
| 1963 | Year Corbató's team at Project MAC began using "daemon" | Corbató's reply to The Austin Chronicle, via [ei.cs.vt.edu](http://ei.cs.vt.edu/~history/Daemon.html) | 2002 |
| 1964–65 | When Louis Pouzin coined "shell" | Pouzin, [The Origin of the Shell](https://multicians.org/shell.html) | 2000 |
| 1979 | Cron included in Version 7 Unix | [TUHS mailing list](https://www.tuhs.org/pipermail/tuhs/2015-December/007971.html) and secondary accounts | 2015 |
| April 2005 | Torvalds started writing Git | [Computerworld](https://www.computerworld.com/article/2810180/after-controversy--torvalds-begins-work-on--git-.html) | 2005 |

## My take
<!-- My words only. Two questions to answer: What surprised you? What do you think it means, for you or for the people you'd teach? -->
The spelling and the meaning of "daemon" surprised me most. I'd assumed it would just be called a scheduled task, and I had no idea what the word meant, so learning the background was really useful.

## Teachable moments
<!-- Each bullet = one possible 60–90 s video. Little Panda Studio reads this section. -->
- **Hook:** Your computer is full of daemons, and that's a good thing. — **Idea:** where "daemon" came from (Maxwell's demon, 1963 MIT), why it isn't evil, and the background helpers it names, including the scheduled tasks in my own system.
- **Hook:** Every operating system is secretly a nut. — **Idea:** kernel ("little seed") and shell: the nut metaphor behind the two most basic words in computing.
- **Hook:** The tool behind GitHub is named after a British insult. — **Idea:** how Git got its name, and why it was built in a hurry in 2005.
- **Hook:** The program that runs your computer's schedule is named after the Greek word for time. — **Idea:** cron, chronos, and how scheduled tasks work.

## Agent ideas
<!-- Captured with agent-idea-capture and logged in agent-ideas.md. One line each: **agent**: pain → inputs → output -->
- None from this research.

## Open questions
- Who wrote the first cron? Most accounts say Ken Thompson; at least one says Brian Kernighan. A few also claim "cron" was meant to be spelled "chron". Not settled enough to put on screen.
- When exactly did "kernel" enter computing? Sources say the 1960s, but none I found names a first use.

## Sources
- Corbató on "daemon": [The Origin of the word Daemon](http://ei.cs.vt.edu/~history/Daemon.html) (2002)
- Unix System Administration Handbook on daemon vs demon, via [Wikipedia: Daemon (computing)](https://en.wikipedia.org/wiki/Daemon_(computing))
- Louis Pouzin, [The Origin of the Shell](https://multicians.org/shell.html) (Multicians, 2000)
- Kernel etymology: [Wiktionary](https://en.wiktionary.org/wiki/kernel); the nut metaphor: [The operating system nut metaphor](https://www.jdebp.uk/FGA/operating-system-nut-metaphor.html)
- Cron: [TUHS mailing list, "etymology of cron"](https://www.tuhs.org/pipermail/tuhs/2015-December/007971.html) (2015)
- Daemon names and the "d" convention: [Wikipedia: Daemon (computing)](https://en.wikipedia.org/wiki/Daemon_(computing))
- Git as version control: [Version Control with Git (O'Reilly)](https://www.oreilly.com/library/view/version-control-with/9780596158187/ch01s05.html); Torvalds as Linux creator: [InfoWorld](https://www.infoworld.com/article/2669670/after-controversy--torvalds-begins-work-on--git-.html) (2005)
- Git: [Computerworld, "After controversy, Torvalds begins work on git"](https://www.computerworld.com/article/2810180/after-controversy--torvalds-begins-work-on--git-.html) (2005); Torvalds on the Git mailing list (2006)

---
<details><summary>Raw take</summary>

The spelling and meeting is what surprised me. I figured it would just be called a scheduled task, and I really had no idea what it meant, so that was a really good background.

</details>
