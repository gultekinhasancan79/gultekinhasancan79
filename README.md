![Hasancan Gültekin: RL environments and agent evaluation. An animated verifier replays the recorded swe-rl-envs walkthrough: seeded defect FAIL, partial fix FAIL, reference fix PASS on all nine gates.](assets/header.svg)

**I build environments and graders that test whether AI agents complete real-world tasks.**

RL environments · tool-use and computer-use evaluation · coding-agent verification

**Open to remote contracts** · Türkiye (UTC+3) · 30+ hours/week · [Email](mailto:gultekinhasancan79@gmail.com) · [LinkedIn](https://www.linkedin.com/in/can79/) · [Hugging Face](https://huggingface.co/gultekinhasancan79)

Both environments below are listed in [awesome-agent-rl-environments](https://github.com/V01dMur10c/awesome-agent-rl-environments), and beancount-ledger is public on [Prime Intellect's Environments Hub](https://app.primeintellect.ai/dashboard/environments/cangultekn/beancount-ledger).

## Start here: [beancount-ledger](https://github.com/gultekinhasancan79/beancount-ledger)

An accounting environment where agents inspect business records, repair Beancount ledgers, and account for how customer payments are applied.

- **Deterministic evaluation:** inspectable scoring criteria for task completion and the consistency of delivered artifacts.
- **Environment engineering:** reproducible episode contracts, keyed task generation, and adversarial scorer tests, built on Prime Intellect's `verifiers`.
- **Published research:** a fixed-panel study of four requested Mistral model names on six generated bank-reconciliation tasks, with 138 valid episodes across three episode-contract arms. Two of the four names may have been served by one model. The report states the measured version and limitations; no policy was trained in this study.

[Try the local scorer](https://github.com/gultekinhasancan79/beancount-ledger#quickstart) · [Evaluation study](https://github.com/gultekinhasancan79/beancount-ledger/blob/main/reviews/arms_confirm1v4.md) · [Technical reference](https://github.com/gultekinhasancan79/beancount-ledger/blob/main/docs/REFERENCE.md) · [Replay recorded rollouts](https://huggingface.co/spaces/gultekinhasancan79/beancount-ledger-replay)

## Coding-agent evaluation: [swe-rl-envs](https://github.com/gultekinhasancan79/swe-rl-envs)

Two small environments test whether a code patch restores the intended behavior: shared state across Python calls, and pagination that must follow the cursor even after a short page.

33 visible tests + 22 held-out tests · ten verification gates per environment, the last an out-of-process judge · isolated, pinned Docker execution

[grader-audit](https://github.com/gultekinhasancan79/swe-rl-envs/tree/main/plugins/grader-audit) packages the attacks used on these verifiers as a Claude plugin, so you can run them against your own grader.

[v0.1.0 release](https://github.com/gultekinhasancan79/swe-rl-envs/releases/tag/v0.1.0) (nine gates; gate 10 and grader-audit were added on main afterwards)

## Experience

**Fleet AI (Feb–Jul 2026) — computer-use task authoring and QA review.** Authored and reviewed multi-step enterprise workflows, including NetSuite tasks. Inspected instructions, environment state, agent trajectories, and grading behavior to diagnose task, model, and evaluator failures.

**Alignerr by Labelbox (Apr 2025–Nov 2026) — agentic coding evaluation.** Ran multi-turn sessions with paired coding models on open issues in open-source Python repositories, then scored the two outputs axis by axis with evidence cited from the code, tests, and diffs.

The projects here are independent public work samples; proprietary Fleet and Alignerr tasks and client data are excluded.

**Tools:** Python · TypeScript · SQL · PostgreSQL · Docker · Pytest · Playwright · Vitest · APIs · GitHub Actions

**How I work:** I build with AI coding agents (Codex, Claude Code) under a [documented builder/reviewer workflow](https://github.com/gultekinhasancan79/beancount-ledger/blob/main/AGENTS.md); I set the design and approve every merge.

## Other work

- Work-operations platform (private repository) — single-tenant platform for running a data-collection operation: projects, work assignments, and quality review of human-generated training data. Next.js, React, TypeScript, and PostgreSQL with row-level security; about 48k lines including Vitest and Playwright suites and 16 verification gates with mutation tests.
- [Product analytics case study](https://github.com/gultekinhasancan79/product-analytics-case-study) — **synthetic-data case study** with 12,000 simulated signups, A/B analysis, executable SQL, and reproducible reports.
- [MediaClean](https://github.com/gultekinhasancan79/MediaClean) — desktop media review with keyboard navigation and undo.
