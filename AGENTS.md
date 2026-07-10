# AGENTS.md

This repository is a public, retired AWS implementation of Noema.

## Safety

- Never deploy, restore, or delete AWS resources unless the user explicitly requests that external action.
- Keep AWS deployment workflows manual (`workflow_dispatch`); do not add push-triggered deployment.
- Never commit secrets, API keys, Cognito users, DynamoDB records, or runtime S3 data.
- Treat `docs/LIVE_RESOURCE_INVENTORY.md` as a historical record. Update it only with verified evidence.
- Treat `docs/DECOMMISSION.md` as the source of truth for retained/shared-resource boundaries.

## Changes

- Prefer a focused branch and pull request into `main` for future archive corrections.
- Run the relevant legacy app checks and CDK synth before changing restoration instructions.
- Do not update old dependencies merely to make the archive look current; document compatibility or security limitations instead.
