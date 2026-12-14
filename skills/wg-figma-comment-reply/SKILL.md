---
name: figma-comment-reply
description: Reply to a Figma comment as an agent. Use when posting or drafting a reply on a Figma thread after doing design work, so the team can tell an agent reply from a person's and can read it in one glance.
---

# Replying to a Figma comment

A comment thread is read in a notification, not in a document. Short wins.

## The two rules

1. **Start with `[agent]`** on the first line, always. It marks the reply as agent-authored at a glance.
2. **One short paragraph.** No headings, no bullets, no list of everything you did. Three sentences is the target, five is the ceiling.

Both are fixed: never drop the prefix because the thread is already agent-heavy, and never expand into structure because the work was large.

## What goes in the paragraph

- What now exists, and where — `Rebuilt as Messages · unread and Messages · read in the Notifications section.`
- The one decision the reviewer will look for — the thing they flagged, and how it was settled.
- Where the rule now lives, if it produced one — `Rules are in design/COMPONENTS.md under "Message row".`

## What stays out

- Step-by-step narration, file paths of things nobody opened, tool names.
- Apologies, hedging, and "let me know if" closers.
- Anything the reviewer can see by looking at the screen.

## Example

> [agent] Rebuilt as `Messages · unread` and `Messages · read` in the Notifications section, with read and unread as variants of one `Message` row — unread keeps the blue dot and ink title, read keeps the dot's space so nothing shifts. The misaligned timestamp was centred on a two-line row; it now sits in the title line, right-aligned and baseline-aligned. Rules are in `design/COMPONENTS.md`.

## Posting

Draft the reply in the chat first and post only when asked. Mark the thread resolved only when asked — that is the reviewer's call, not the agent's.
