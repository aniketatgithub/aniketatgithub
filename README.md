# Aniket

Production Engineer at Meta, based in Sunnyvale. I work on backend and distributed systems, mostly change safety: smaller blast radius, clearer rollback paths, and fewer surprises for whoever is on call.

## Projects

- **[oncall-skills](https://github.com/aniketatgithub/oncall-skills)** — production-engineering judgment for AI coding agents. Change-safety checks, alert triage, rollback calls, and postmortems as executable checks with published evals, plus the `ONCALL.md` convention.
- **[txguard](https://github.com/aniketatgithub/txguard)**: transactional containment for AI agents. Deterministic tool firewall (lethal-trifecta block, tool-description pinning, secret-egress scan), dry-run diffs, snapshot rollback verified by hash, budget kill-switch.
- **[IDORacle](https://github.com/aniketatgithub/idoracle)**: canary-confirmed BOLA/IDOR hunter for your own API. Stateful OpenAPI sequences, cross-user replay, 2-request repros, CI gate.
- **[compactionguard](https://github.com/aniketatgithub/compactionguard)** — never lose a constraint to context compaction. Preserve/reinject/audit loop for coding-agent sessions, host-agnostic.
- **[camelguard](https://github.com/aniketatgithub/camelguard)** — CaMeL-style capability runtime for MCP agents: plan-then-execute with provenance tags so untrusted tool output cannot steer control flow.
- **[shardeval](https://github.com/aniketatgithub/shardeval)** — shard your own evals and measure the FULL vs SHARDED accuracy drop, with a CI gate. Implementation of Lost in Multi-Turn Conversation (ICLR 2026 Outstanding).
- **[conformal-gate](https://github.com/aniketatgithub/conformal-gate)** — split-conformal emit/abstain gate for LLM outputs, with drift checks and CI exit codes.
- **[prom-mcp](https://github.com/aniketatgithub/prom-mcp)** — an MCP server that lets AI agents query Prometheus, explain firing alerts with the rule that fired them, and discover what series exist before querying. Single Go binary, listed on the official MCP Registry.
- **[Undermere](https://github.com/aniketatgithub/undermere)** — a 2D sandbox game in Rust: procedural worlds, dig and build, flowing liquids, flood-fill lighting, deterministic sim core.
- **[Duskswarm](https://github.com/aniketatgithub/duskswarm)** — a bullet-heaven survival game in Rust: 100,000 enemies at under 4ms per sim step, auto-weapons and level-up drafts.

## Open source

[27 merged upstream PRs](https://github.com/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), mostly bug fixes in systems I use:

- **Swift org (11)** — [swift-collections](https://github.com/apple/swift-collections/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), swift-foundation, swift-async-algorithms, swift-cmark, swift-markdown. Data-structure correctness: SortedSet, Deque, BitSet, BigString.
- **Infrastructure (16)** — [Argo CD](https://github.com/argoproj/argo-cd/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), [celery](https://github.com/celery/celery/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), [Tailscale](https://github.com/tailscale/tailscale/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), dapr, dify, nats-server, rclone, crossplane, supabase/storage, woodpecker. Task queues, networking, deployment, storage.

Currently focused on the Swift org and Argo CD.

## Tools

Go, Python, Swift · Kubernetes, Prometheus, Linux

[LinkedIn](https://www.linkedin.com/in/aniket-tikariha/) · [X](https://x.com/Aniket_exe)
