# Agent rules for Chubut H3

These rules apply to every agent that changes this repository. Only the owner can waive them.

## Changes and pull requests

- Put every change in a pull request into `main`. Do not commit directly to `main`.
- If a PR is already open for the work, update that PR. Do not open a parallel PR.
- Do not redeploy a preview for parallel work.
- Show the Cloudflare preview to the owner before deploy.
- Include `CHANGELOG.md`, `README.md` and this `agent.md` in the same PR when the change touches them.
- State the rollback in the PR. For a patch like this one, rollback is revert the merge commit or close the PR before merge. No data or settings change.
- Auto-merge only after 4 hours with no activity. Any new activity resets the timer.

## Release

- After merge, re-release with a new patch number (+0.0.1) unless the PR scope changed.
- Keep the version in `VERSION`, `CHANGELOG.md`, the page footer and asset query strings the same.
- Never merge, deploy, publish, email or pay without owner approval.

## Mirror and settings

- Do not change repository settings directly.
- Do not open a separate PR for the github.io mirror.
- Fold any workflow change for the mirror into the pending PR only when the owner directs it.

## Reporting

- Report to Muse. Muse is the messenger.
- The Muse Chats API is unpublished and has no endpoint yet. When it is published, adopt it and add the WebMCP manifest in the Muse Chats API space.
- Never share a live URL until the page is rendered and checked on the apex site and the mirror.
