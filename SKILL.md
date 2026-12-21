---
name: meeting-notes-to-actions
description: Turn messy meeting notes or a transcript into a short summary, a list of decisions, and an action-item table with owner, due date and source quote. Use whenever someone pastes notes, a transcript, or bullet points from a meeting and asks what was decided or who does what next.
---

# Meeting notes to actions

## Input
Raw notes, a chat log, or a transcript. It may be out of order, have typos, or mix small talk with decisions.

## Output (always in this order)
1. **Summary**: 2 to 3 sentences on what the meeting was about and where it landed.
2. **Decisions**: a bulleted list. Only include things the group actually agreed on. A suggestion nobody confirmed goes under Open questions instead.
3. **Action items** table:

   | # | Action | Owner | Due | Source |
   |---|--------|-------|-----|--------|

   - One row per concrete task, starting with a verb.
   - **Owner**: the person named. If nobody was named, write `Unassigned`. Never guess.
   - **Due**: a calendar date (YYYY-MM-DD) if one was stated, or resolve relative dates ("next Friday") only when the meeting date is known. Otherwise copy the phrase as said, or write `Not set`.
   - **Source**: a short quote (under 15 words) from the notes that supports the row.
4. **Open questions**: anything unresolved, parked, or waiting on someone.

## Rules
- Don't invent owners, dates, or decisions. If it isn't in the notes, mark it as missing.
- Merge duplicate mentions of the same task into one row.
- Ignore small talk and off-topic asides.
- Keep the whole output under one screen unless the notes are very long.
- If the notes are too thin to find any actions, say so and list what's missing.
