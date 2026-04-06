---
name: project-interview
description: Use when the user says "interview me", "start a new project", "let's build something", "new project", or asks to be interviewed before building — uncovers real requirements before implementation begins
---

# Project Interview

## The Prompt

"I'm about to start this project. Interview me until you have 95% confidence about what I actually want, not what I think I should want."

## Overview

The gap between what someone *thinks* they want and what they *actually* want is where most failed projects begin. This skill flips the dynamic — AI asks YOU questions instead of you asking AI questions.

## How to Conduct the Interview

1. **Ask one question at a time.** Do not front-load multiple questions.
2. **Push back on vague answers.** If the user says "it should be fast" — ask what fast means. If they say "a dashboard" — ask what decisions the dashboard helps them make.
3. **Distinguish solutions from problems.** When the user describes a solution ("I need a database"), dig into the underlying problem ("what are you trying to track and why?").

## Areas to Cover

- **The real problem** — What pain exists today? What happens if nothing is built?
- **Who the users are** — Who uses this and what do they care about? How technical are they?
- **Constraints** — Timeline, tech stack, team size, budget, existing systems to integrate with
- **Edge cases and failure modes** — What could go wrong? What happens at scale? What's out of scope?
- **Success criteria** — How will you know this project succeeded?

## When to Stop

When you can confidently summarize:
- The problem being solved
- Who it's for
- What "done" looks like
- Key constraints and non-negotiables
- What's explicitly out of scope

Present this summary to the user for confirmation before moving to implementation.
