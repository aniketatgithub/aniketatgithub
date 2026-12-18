# Aniket

Production Engineer at Meta, based in Sunnyvale. Backend and distributed systems, mostly change safety: smaller blast radius, clear rollback paths, fewer surprises for whoever is on call.

## Flagship projects

- **[txguard](https://github.com/aniketatgithub/txguard)**: flight recorder for AI coding agents, with verified undo. Every mutating tool call is journaled outside the workspace. `txguard log` shows what the agent did, `txguard undo` rolls it back with conflict detection so human edits survive. Deterministic guards block secret egress, poisoned tool descriptions, and code-freeze violations. 143 tests. Bench: 24/24 attacks blocked, 0/60 benign calls blocked.
- **[skill-detonation-census](https://github.com/aniketatgithub/skill-detonation-census)**: security audit of agent skills by sandbox detonation. 3,105 public skills resolved, 5,187 scripts run with no network, canary secrets, and non-root execution. Leaderboard skills: 0 malicious, 7.5% risky patterns. Long tail: 13.3% risky. Manual review of all 16 malicious flags found 14 false positives and zero confirmed organic malice. Dataset, methodology, and reviews are public.

## More projects

- **[oncall-skills](https://github.com/aniketatgithub/oncall-skills)**: production engineering judgment for AI coding agents. Change-safety checks, alert triage, rollback calls, and postmortems as executable checks with published evals, plus the `ONCALL.md` convention.
- **[shardeval](https://github.com/aniketatgithub/shardeval)**: shard your own evals and measure the accuracy drop from multi-turn task sharding, with a CI gate. Implementation of Lost in Multi-Turn Conversation (ICLR 2026 Outstanding).
- **[IDORacle](https://github.com/aniketatgithub/idoracle)**: authorization testing for your own API. OpenAPI-driven sequences, cross-user replay with canary confirmation, repros shrunk to 2 requests, SARIF output, CI gate.
- **[conformal-gate](https://github.com/aniketatgithub/conformal-gate)**: emit or abstain gate for LLM outputs, calibrated with split conformal prediction, with drift checks and CI exit codes.
- **[compactionguard](https://github.com/aniketatgithub/compactionguard)**: keep constraints alive through context compaction. Preserve, reinject, and audit loop for coding agent sessions.
- **[camelguard](https://github.com/aniketatgithub/camelguard)**: CaMeL-style capability runtime for MCP agents. Plan first, execute with provenance tags, so untrusted tool output cannot steer control flow.
- **[Duskswarm](https://github.com/aniketatgithub/duskswarm)**: bullet-heaven survival game in Rust. 100,000 enemies at under 4ms per sim step.

## Open source

[27 merged upstream PRs](https://github.com/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), mostly bug fixes in systems I use:

- **Swift org (11)**: [swift-collections](https://github.com/apple/swift-collections/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), swift-foundation, swift-async-algorithms, swift-cmark, swift-markdown. Data structure correctness: SortedSet, Deque, BitSet, BigString.
- **Infrastructure (16)**: [Argo CD](https://github.com/argoproj/argo-cd/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), [celery](https://github.com/celery/celery/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), [Tailscale](https://github.com/tailscale/tailscale/pulls?q=is%3Apr+author%3Aaniketatgithub+is%3Amerged), dapr, dify, nats-server, rclone, crossplane, supabase/storage, woodpecker. Task queues, networking, deployment, storage.

Currently focused on the Swift org and Argo CD.

## Tools

Go, Python, Swift. Kubernetes, Prometheus, Linux.

[LinkedIn](https://www.linkedin.com/in/aniket-tikariha/) · [X](https://x.com/Aniket_exe)
