# Self-hosted CI on the Xeon (added 2026-12-15)

This fork's Linux checks on trusted triggers run on the Xeon as the shared, hardened **`gha-public`** account,
which serves every public repository (private repositories use `gha`). This repository is the canary for
`gha-public`: its first enrolled runner.

**Labels:** `[self-hosted, linux, x64, xeon, public]`. A job that asks for a label the runner does not have
just queues. One runner is registered per repository, so this repository's self-hosted jobs run one at a time.

**What runs where**
- `xeon.yml` (Xeon): typecheck, tests and build on `push` to `main` and `workflow_dispatch`.
- `test.yml` (GitHub-hosted, upstream's file, unchanged): pull requests, and `push` to `main` as upstream defines it.
- **Fork PRs and anything an outsider can trigger stay on GitHub-hosted runners.** A public repository on a
  persistent self-hosted runner would otherwise run a stranger's code on the Xeon. Publishing, tokens, CodeQL,
  macOS and Windows also stay hosted.

**What a job gets**
- Tools on PATH: `bun` 1.4.5, `node` 26, `gh`, `uv`, `python3` (3.12, plus `python3.13`–`3.15`), `nix`,
  rootless `podman`, `git`, `gcc`, `cmake`, `make`, `jq`, `shellcheck`. `actions/setup-node` and friends
  install into the account's tool cache without root.
- 8 GB / 6 CPUs per job; all runners together are capped at 14 GB / 8 CPUs so production keeps headroom.

**What a job cannot do**
- No sudo, no Docker (`services:`, `container:` and Docker actions fail), no systemd access, no deploy rights.
- `/home` is hidden except the account's own home.
- Network: internet only. The LAN, the tailnet (100.64.0.0/10), Docker networks and link-local addresses are
  blocked; loopback works (tests may bind 127.0.0.1).
- The account is shared and persistent: never write credentials outside `$RUNNER_TEMP`.

**Rollback.** Revert the commit that added `xeon.yml`; the runner is removed with `xeon-runner remove` after the
operator stops it.

**Admin.** Workstation: `xeon-runner add|remove|list|restart-idle`. Xeon: `/usr/local/sbin/gha-runner`.
