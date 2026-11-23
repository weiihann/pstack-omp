### Opening a PR

Invoked at the end of every other playbook.

Work from a git worktree off trunk, and keep unrelated work out of it. Bind or isolate delegated sessions through the active adapter, with a distinct branch and worktree for each concurrent writer. Rebase into small, landable commits. Apply the **unslop** skill to the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

Stack follow-ups by base branch. Open PRs ready, through the run's PR tool with `draft: false`. Without one, use `gh pr create` without `--draft`, or `origin pr create --status open` when Origin's CLI resolves the repository. Opening a PR does not start a babysit.

To delegate PR opening, the root applies **unslop** and supplies the accepted frozen diff, then starts one canonical `mechanical` participant through the active adapter's **Bounded session** protocol. The opener performs only the authorized commit, push, and PR creation, and returns the URL.
