# GitHub Actions actor event lab

This repository records the actor fields GitHub provides to a downstream `workflow_run` workflow. It contains no secrets, product source, or security payload. Its jobs use only shell commands and the GitHub CLI included on the hosted runner; no action or package is downloaded by the workflow.

Run **Origin Probe** manually. That run creates a second `workflow_dispatch` event with its job token. The resulting **Origin Probe** run is attributed to the GitHub Actions bot. **Downstream Probe** prints the actor fields and publishes the key values as a check-run notice for API inspection. Re-running the bot-origin run as the repository owner tests whether the downstream workflow actor differs from the upstream run actor.

The `Bot Update Probe` workflow can update a fixture pull request branch with the job token. GitHub's documented special case for pull requests created or updated with that token may create a bot-origin PR workflow in an approval-required state. The fixture has no secrets or product code and the update uses only the GitHub CLI bundled with the hosted runner.
