# Claude Assistant

## 12.2026

- I added the Claude Code GitHub Action so I can ask Claude questions about this repo by commenting @claude on an issue.
- The decision is in [0004](../decisions/0004_claude_github_assistant.md). The decision commit (c4c501f) came before the workflow commit (ebca1f6).

## Setup

- Created an API key in the Claude Console with auto reload off, so the prepaid balance is the most it can spend.
- Installed the Claude GitHub App on this repo only.
- Stored the key as the repo secret ANTHROPIC_API_KEY.
- Added .github/workflows/claude.yml with both actions pinned to commit SHAs.
- Added .github/dependabot.yml with a 14 day cooldown.
- Set the default workflow permissions for the repo to read only.

## Controls

- The job only starts for comments written by me.
- This first trial is read only. Git write commands are blocked.
- Each run is limited to 8 turns and 10 minutes.

## First test

- Date: 12.15.2026
- My comment: @claude read docs/security.md and tell me which items are unclear. Don't change any files.
- Result: Claude said the doc is short and easy to scan, but most items say what I will do and not how I will know it is done or where it applies.
- It said the password login item should name the setting and file, check for override files in sshd_config.d, and include a step to confirm password login is refused.
- It said the firewall item should state the default policy, and the updates item should name the tool and say whether automatic reboots are allowed.
- It said the Dependabot bullet has three things in it: 14 days from what, how I compare the SHA to the tag, and that it is a recurring process and not a one time task.
- It said several planned items need a decision or threshold: Tailscale or WireGuard, the Trivy severity level, SOPS or Sealed Secrets (depends on Kubernetes), the AWS day to day account and budget, and scoping the OIDC role to this repo and branch.
- It said the branch protection item contradicts CLAUDE.md, which already says to open a pull request for changes.
- The run took 1m 5s. After the test my Console showed $0.13 spent this month. I will check again tomorrow because the Console said today's usage was not counted yet.
- No commits or branches were created.

## What I noticed

- Claude's reply comment started a second run, but it was skipped because the comment was written by the bot and not by me. Without the owner check, a reply that contained @claude could start another run.
- The second run took 51s in total, but the claude job ran for 0s, so no runner started and nothing was billed.
- I think the 51s was queue time. Both runs share the concurrency group claude-2, so the second run waited for my run to finish.
- I set cancel in progress to false so a comment from the bot cannot cancel my real run.
- Claude caught something I had not thought about: files in sshd_config.d can override the password setting, so I need to check them when I disable password login.

## Still open

- Update docs/security.md using the feedback I agree with.
- Turn on branch protection that requires pull requests, before I let Claude write code.
- Review the Dependabot pull request for claude code action 1.0.298 after the release is 14 days old (around 12.26.2026).