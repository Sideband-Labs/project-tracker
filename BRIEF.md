# Project Tracker Skill — Design Brief

## Problem

After `/project-kickoff` creates the initial Shortcut artifacts (proj: label, epic, documents) and local docs (PRD, Technical Design, ADR), there's nothing guiding the agent to keep those artifacts current as the project progresses. The Shortcut PM toolset has rich capabilities for ongoing work — creating stories, updating status, managing iterations, evolving documents — but the agent won't use them proactively without a skill directing it.

The result is that Shortcut becomes stale almost immediately after kickoff. The local code moves forward, decisions get made in conversation, but the PM artifacts don't reflect reality.

## What This Skill Should Do

### Core Idea

A lightweight, always-aware project management companion that keeps Shortcut in sync with actual development work. It should feel natural — not like a separate "go update the PM tool" step, but woven into how the agent already works.

### Key Behaviors

**1. Project Context Awareness**
- Detect which project is active from the working directory (map to `proj:` label)
- Know the current state: what epic exists, what stories are in progress, what docs were created at kickoff
- Maintain awareness without the user having to re-explain the project each session

**2. Story Lifecycle Management**
- Create stories from PRD requirements, conversation decisions, or explicit requests
- Move stories through workflow states as implementation progresses (e.g., mark "in progress" when the agent starts working on something, "done" when tests pass)
- Add comments to stories with relevant context (decisions made, blockers hit, approach changes)
- Link stories to the project epic

**3. Document Evolution**
- Update the Shortcut PRD/Technical Design/ADR documents when significant changes happen
- Keep local docs and Shortcut docs in sync (bidirectional — if user edits local, push to Shortcut; if context suggests a doc update, update both)
- Create new ADRs (ADR-002, ADR-003...) when architecture decisions are made during development

**4. Iteration/Sprint Planning**
- Create iterations when the user wants to plan a sprint
- Assign stories to iterations
- Provide sprint status when asked

**5. Status Awareness**
- When asked "where are we?" or "what's left?", query Shortcut for current state
- Surface stories that are blocked, overdue, or stale
- Use `my_stories` to show the user's current workload

## Triggering

This skill should activate in two modes:

### Explicit (slash command)
- `/project-tracker` or `/pm` — for direct PM operations like "create stories for the auth feature" or "what's my sprint look like?"

### Ambient (proactive, model-invoked)
- After completing implementation work, suggest updating the relevant story status
- When a conversation reveals a new requirement or architecture change, suggest creating a story or updating a doc
- When the user asks about project status

The ambient mode is the harder design challenge. It needs to be helpful without being annoying — suggest, don't nag.

## Shortcut PM Tools It Would Use

| Tool | When |
|---|---|
| `list_project_labels` | Identify active project on startup |
| `list_project_stories` | Get current state of work |
| `list_workflows` | Get valid state IDs for story transitions |
| `create_story` | New work items from requirements or conversation |
| `create_stories_bulk` | Batch creation from PRD requirements |
| `update_story` | Move through states, update details |
| `create_story_comment` | Log decisions, blockers, context |
| `get_story` / `get_epic` | Check current state of specific items |
| `search_stories` | Find stories by state, label, owner |
| `my_stories` | User's current workload |
| `update_document` | Keep PRD/Tech Design/ADR current |
| `create_document` | New ADRs as decisions are made |
| `link_document_to_epic` | Link new docs to project epic |
| `create_iteration` | Sprint planning |
| `get_iteration_stories` | Sprint status |
| `story_history` | What changed and when |

## Relationship to Other Skills

| Skill | Relationship |
|---|---|
| `/solutions-architect` | Upstream — produces the thinking that feeds into project artifacts |
| `/project-kickoff` | Upstream — creates the initial artifacts this skill maintains |
| `/project-tracker` | **This skill** — keeps artifacts current during active development |

This forms a natural lifecycle: **plan → formalize → track**.

## Design Considerations

### Model & Effort
Like `/project-kickoff`, this should probably run on `sonnet` with `medium` effort. The operations are structured (API calls, document updates) not creative.

### Idempotency
Same principle as kickoff — always check before creating. Don't create duplicate stories or labels.

### Confirmation Gates
- Story creation: show what will be created, wait for confirmation
- Document updates: show the diff, wait for confirmation
- Status changes: can be more autonomous (moving a story to "done" after tests pass is low-risk)

### What NOT to Do
- Don't become a micromanager — not every code change needs a story update
- Don't create stories for trivial work (typo fixes, formatting)
- Don't update documents for every minor decision
- Don't block the user's flow to ask PM questions
- Threshold: if it's worth committing, it might be worth tracking. If it's not worth committing, it's definitely not worth tracking.

## Open Questions

1. **How does the skill discover the active project?** Directory name → `proj:` label is the simplest. But what if the user works across multiple projects? Should there be a way to set/switch context?

2. **How aggressive should ambient mode be?** Options range from "never suggest unprompted" to "always suggest after completing a feature." Need to find the right default and let the user tune it.

3. **Should story creation from PRD be automatic or interactive?** The PRD has a requirements table with priorities. The skill could auto-generate stories from P0 requirements, or it could present them for the user to pick.

4. **How do we handle the local ↔ Shortcut doc sync?** The kickoff skill adds `<!-- Shortcut: <url> -->` comments. This skill could use those to know which docs are linked. But detecting when a local doc has changed enough to warrant a Shortcut push is harder.

5. **Should this skill create its own reference file tracking project state?** Something like `docs/.project-state.json` that caches the epic ID, story IDs, document IDs, and workflow state IDs — avoiding repeated API calls to rediscover context each session.
