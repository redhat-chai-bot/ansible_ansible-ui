# Review a pull request

Follow the shared [PR review skill](../../.agents/skills/review-pr/SKILL.md)
and the repository instructions in [`AGENTS.md`](../../AGENTS.md).

Start by:

1. Reading `AGENTS.md` and `.agents/skills/frontend-specialist/references/frontend-specialist.md` (**Pre-Submission Checklist** and **Common PR Mistakes**)
2. Identifying PR scope — compare the GitHub file list with the PR description (use `gh pr diff` when reviewing a GitHub PR). Confirm scope with the author only when the diff is unclear, large, or surprising
3. Running **§2a Recurring Issues Checklist** in `references/pr-review-workflow.md` on the full diff — mandatory
4. Following the full review workflow in the skill references (self-review gates before commit; structured findings for PR review)

Use patternfly-ux guidance when the diff changes page layout, tables, forms, dialogs, or empty states.
