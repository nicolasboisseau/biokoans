# AGENTS.md

## Git rules for LLM agents

Making commits and pushing on the `main` branch is forbidden for any LLM.

- Do not run `git commit`, `git push`, or any other command that creates,
  rewrites, or publishes commits on `main`.
- Do not push to any remote from `main`.
- Leave all changes in the working tree (staged or unstaged) for a human to
  review, commit, and push.
