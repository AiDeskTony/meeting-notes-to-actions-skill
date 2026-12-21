# meeting-notes-to-actions

A shareable AI skill that turns messy meeting notes or a transcript into a short summary, the decisions made, and an action-item table with owner, due date, and the source quote for each row.

It never invents owners or dates: missing ones are marked `Unassigned` / `Not set`, and unconfirmed suggestions go under Open questions.

## Install
Copy this folder into your tool's skills directory, for example `~/.claude/skills/meeting-notes-to-actions/` for Claude Code (restart it once), or add it under Plugins → Skills in ChatGPT.

## Example
**Input** (`examples/input.md`): rough notes from a weekly sync with small talk, a decision buried mid-list, and a task nobody claimed.

**Output** (`examples/output.md`): the decision is captured, Sam's two tasks are separate rows with a resolved date, and the unowned email task is flagged as `Unassigned`.

## What changed after testing
- Added the Source column after the first test invented a due date; now every row must cite the notes.
- Moved unconfirmed suggestions out of Decisions into Open questions after a test treated "should we...?" as a decision.
- Added the rule to merge duplicate mentions of the same task.
