# bitcoin-agentic-workflow

Automated **post-merge audit staging & review queue** for [`bitcoin/bitcoin`](https://github.com/bitcoin/bitcoin) merges, powered by [`BTC4Peace/bitcoin-review-bot`](https://github.com/BTC4Peace/bitcoin-review-bot).

## How It Works

GitHub Actions handles merge tracking, PR isolation, branch cleanup, and optional downstream mirroring, while all AI auditing runs off-GitHub on a self-hosted machine via [`bitcoin-review-bot`](https://github.com/BTC4Peace/bitcoin-review-bot).

```mermaid
flowchart LR
    UP["bitcoin/bitcoin:master"] -->|"review-upstream-merges.yml"| PR["Isolated Review PR\nreview/base-* <- review/merge-*\n+ needs-audit label"]
    PR -->|"polled by self-hosted bot"| BOT["bitcoin-review-bot\nBlind Dual-Model Audit\n+ Adversarial Judge"]
    BOT -->|"posts grounded audit\nneeds-audit -> audited (+ help wanted)"| PR
    PR -->|"cleanup-review-branches.yml"| CLN["Delete closed/orphaned\nreview/* branches"]
    PR -.->|"optional opt-in\n(mirror-audited-pr.yml)"| MIR["Curated Fork PR\n(via GitHub App)"]
```

### Current Architecture

1. **Merge Detection (`GitHub Actions`)** — `review-upstream-merges.yml` fetches `bitcoin/bitcoin:master`, creates an isolated review PR (`review/base-<sha>` ← `review/merge-<sha>`) for each new merge commit (up to 5 per run), copies upstream PR labels, attaches `needs-audit`, and advances `upstream-tracker`.
2. **Off-GitHub Dual-Model Audit ([`bitcoin-review-bot`](https://github.com/BTC4Peace/bitcoin-review-bot))** — A standalone local Python reviewer polls for `needs-audit` PRs, checks out the merge in an isolated detached clone, runs two independent blind audits followed by an adversarial verification judge that checks claims directly against the codebase, posts a sanitized Markdown audit with token/latency stats, and swaps `needs-audit` → `audited` (adding `help wanted` when actionable issues are verified).
3. **Branch Cleanup (`GitHub Actions`)** — `cleanup-review-branches.yml` deletes `review/*` branches no longer referenced by any open same-repo PR.
4. **Optional Curated Fork Mirroring (`GitHub Actions`)** — `mirror-audited-pr.yml` can cherry-pick individual `audited` merges onto a curated downstream repository (via a scoped GitHub App token), carrying over the audit comment and labels while flagging any divergence conflicts cleanly.
