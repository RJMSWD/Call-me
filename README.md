# call-me

`call-me` is a reusable skill for making task progress visible. It emphasizes explicit acknowledgement, meaningful progress updates, wait-state pings, blocker reporting, and clear closeout messages.

## Repository Layout

- `SKILL.md`: source of the skill
- `release-assets/call-me.skill`: optional packaged artifact for GitHub Releases

## Usage

1. Copy `SKILL.md` into your local skills directory.
2. Load or package it with your normal workflow.
3. If you publish releases, attach `release-assets/call-me.skill` as a release asset instead of committing it to the repository history.

## Notes

- This export is isolated from the live runtime copy.
- The repository version does not depend on any machine-specific paths.
