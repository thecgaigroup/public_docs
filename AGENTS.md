# AGENTS.md

Agent guidance for `thecgaigroup/public_docs`. Codex and Cursor read this file; Claude Code reads CLAUDE.md, which imports it. See README.md for what this repository is.

This repo follows the CGAI Mega Loop control plane (https://github.com/thecgaigroup/mega-loop). Work on a feature branch, never directly on `main`; independent review and green CI are required before merge; never merge your own PR.

## Orbit: session greeting and tracking

<!-- orbit-session:v1 (thecgaigroup/orbit#401) -->
This repo follows Orbit. The canonical protocol is [docs/COLLAB.md](https://github.com/thecgaigroup/orbit/blob/main/docs/COLLAB.md); where this file disagrees with it, COLLAB.md wins.

- **Greeting.** The first visible line of every session is exactly one of:
  - `In Orbit: <owner/repo>#<issue> as <agent>/<session> on <host>`
  - `Not in Orbit: no issue yet`
- **Issue.** Require or create a GitHub issue for the work on `thecgaigroup/public_docs`. Paperclip tickets are retired; do not open or update them. The dispatcher (or Marc) sets the one `agent:*` owner label and `status:in-progress`; workers never edit `agent:*` labels.
- **Herdr label.** Label the Herdr pane `ticket=public_docs-<N>` (the `ticket=<repo>-<N>` form: hyphen, no `#`). Herdr labels cannot contain `#`, and the Orbit dashboard parses `ticket=<repo>-<N>`.
- **STATUS comments.** Post `STATUS assigned:` with a short briefing, then `STATUS <stage>:` at each stage, and a `HANDOFF` comment when work changes hands. The PR body says `Closes thecgaigroup/public_docs#<N>`.
- **Gates.** For any action COLLAB.md lists as a gate (such as spend, new keys or logins, or permanent deletes), file a `gate:marc` issue and hold that action. `needs-marc` is FYI, not a gate. A tracking failure never blocks the work.
