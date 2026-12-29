# <Compute environment>

Create one guide per environment in `documents/environments/`. Use safe aliases and placeholders in shared documents. Keep actual credentials and private connection details outside Git.

## Access and storage

- Connection alias and access method
- Compute type, runtime and scheduler if used
- Project, dataset, pretrained weights and artifact roots

Example — Use `<SERVER_ALIAS>` configured in the user's SSH client. Resolve `<DATA_ROOT>` from local environment settings.

## Execution

Describe how to request resources, load the runtime, pull the intended commit, launch, inspect, stop and resume only your own jobs. Record site-specific restrictions.

## Results

Describe how to review and push the run's lightweight logs, pull them locally and transfer selected artifacts over SSH. Include recovery and validation notes if needed.
