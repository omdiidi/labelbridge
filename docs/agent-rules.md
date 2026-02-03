# Agent Rules

Before changing anything
- read docs/architecture.md and docs/roadmap.md
- do not change module boundaries without writing an ADR

When making changes
- keep changes small and scoped
- prefer systemd services with clear logs and restart behavior
- no inbound internet exposure by default
- config must be device specific and stored in one place

After making changes (required)
- update docs/worklog.md with summary, files changed, and test steps
- update the relevant module README if behavior changed
- run the test steps you wrote

If a decision changes architecture
- add an ADR in docs/decisions.md
