---
name: manual-plugin-workaround
description: User prefers running slash commands and manual git clone when CLI operations timeout
type: feedback
originSessionId: 22b4dbb4-8625-498c-880d-68e44891da7c
---
When `claude plugin marketplace add` or `git clone` commands timeout (this environment has unstable GitHub connectivity), the user's preferred workflow is:
1. Manually `git clone` the repo to the right directory
2. Run slash commands (`/plugin marketplace add`, `/plugin install`) in the Claude Code UI
3. Register marketplaces in `known_marketplaces.json` if needed, then run CLI install

**Why:** GitHub HTTPS connections in this environment experience GnuTLS errors and timeouts. The slash-command UI path has better retry handling.

**How to apply:** If a plugin/marketplace operation fails with timeout, suggest the manual clone + slash-command approach. Don't keep retrying CLI commands expecting different results.
