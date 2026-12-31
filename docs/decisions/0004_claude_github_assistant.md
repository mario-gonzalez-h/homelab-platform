# 0004: Add a Claude assistant to the GitHub repo

## Date

- 12.11.2026

## Decision

- Add the Claude Code GitHub Action so I can mention @claude in issues and pull requests.
- It only runs when I mention it. It does not run on every push or pull request.
- The first trial is read only. I will widen its permissions later as a separate decision.
- I'm adding it now, before the app and pipeline exist, so I learn how an AI assistant fits into a DevSecOps workflow from the start.

## Why

- I want hands on experience adding an AI assistant to a real workflow with proper controls, not only using a chat window.
- It can review my docs, Terraform, and workflow files and explain things I'm unsure about.
- It gives the project an automation built with Claude that I can show and explain.
- It's a helper. I stay responsible for everything that gets merged.

## Alternatives I considered

- No AI: simpler, but I'd miss the learning.
- Automatic review on every pull request: more coverage, but more cost and less control. I may add it when I build the CI/CD pipeline.
- A subscription token instead of an API key: no separate bill, but usage counts against my personal plan. I chose an API key with a spend limit so the cost is visible and capped.
- Amazon Bedrock or workload identity federation: no stored key, but it needs the AWS setup first. I may switch later.

## Controls

- The app is installed on this one repo only.
- The API key is a GitHub secret and never goes in the repo.
- The key has a low monthly spend limit, and I'm not using auto reload.
- The workflow only starts for comments by the repo owner (me), on top of the action's own write access check.
- The first trial is read only: contents read, and git write commands blocked in the action's settings.
- Both actions are pinned to commit SHAs, and Dependabot updates them.
- Each run has a turn limit and a timeout.
- I don't turn on Actions debug logging, because the repo is public.
- I read every pull request before merging. Claude does not merge.
- CLAUDE.md tells it the project rules. It's guidance, not a security boundary.

## Risks I'm accepting

- Text in a public issue or comment could try to trick the AI (prompt injection). The owner only check is my main protection.
- The official GitHub App asks for a broad set of permissions. A custom app with fewer permissions is possible. I'm using the official one for now because it's simpler, and I'll revisit.
- Cost surprises. The spend limit and low credit balance cover this.

## Review

- Revisit when I build the CI/CD pipeline and when I set up AWS OIDC.

## Updates

- 12.30.2026: I tested it again with a new comment. It listed the open items in security.md correctly, changed nothing, and stayed read only.
- Claude's own reply comment shows up as a skipped run, because the owner check blocks comments written by the bot.
- Dependabot proposed updating the action from 1.0.291 to 1.0.298. I waited until the release was 14 days old, checked that the SHA matched the tag, and merged it.
- I added a ruleset called protect_main that blocks deletion and force pushes on main. Pull request rules are still off, so I will turn them on before I let Claude write code.