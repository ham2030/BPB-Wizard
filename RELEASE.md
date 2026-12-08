# BPB Wizard - Custom Panel Source

This fork keeps the upstream BPB Wizard deployment flow while sourcing the panel worker from the companion repository:

- Panel repository: https://github.com/ham2030/BPB-Worker-Panel
- Stable worker asset: https://github.com/ham2030/BPB-Worker-Panel/releases/latest/download/worker.js
- Pre-release metadata: https://raw.githubusercontent.com/ham2030/BPB-Worker-Panel/dev/package.json

The CLI release assets and VERSION file are published from this repository. Build and publish a Wizard release before distributing the installer scripts.
