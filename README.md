**I build environments and graders that test whether AI agents complete real-world tasks.** Here is one you can try yourself:

<p>
<a href="https://gultekinhasancan79.github.io/beancount-ledger/">
<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/cafe-narrow-dark.svg">
<source media="(max-width: 600px)" srcset="assets/cafe-narrow-light.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/cafe-dark.svg">
<img src="assets/cafe-light.svg" width="100%" alt="A bookkeeping test for AI agents. One sentence changes, and the right answer changes with it. How much does the café owe the baker? Two bills of €72.00 are on the desk and the kitchen book says what arrived. First it says: No bread came, we served rolls from the corner shop. The café owes €72. One sentence changes: His daughter brought all 24 loaves by car at nine. Now it owes €144.">
</picture>
</a>
</p>

**[▶ Play the case](https://gultekinhasancan79.github.io/beancount-ledger/)** in your browser.

**Open to remote contracts** · Türkiye (UTC+3) · 30+ hours/week · [Email](mailto:gultekinhasancan79@gmail.com) · [LinkedIn](https://www.linkedin.com/in/can79/) · [Hugging Face](https://huggingface.co/gultekinhasancan79)

## Bookkeeping: [beancount-ledger](https://github.com/gultekinhasancan79/beancount-ledger)

An accounting environment where agents inspect business records, repair Beancount ledgers, and account for how customer payments are applied. Deterministic, inspectable scoring and adversarial scorer tests, built on Prime Intellect's `verifiers`.

The published [evaluation study](https://github.com/gultekinhasancan79/beancount-ledger/blob/main/reviews/arms_confirm1v4.md) ran four requested Mistral model names on six generated bank-reconciliation tasks, with 138 valid episodes. Two of the names may have been served by one model, and no policy was trained.

[Ten sample tasks](https://github.com/gultekinhasancan79/beancount-ledger/releases/tag/sample-pack-1) · [Try the local scorer](https://github.com/gultekinhasancan79/beancount-ledger#quickstart) · [Technical reference](https://github.com/gultekinhasancan79/beancount-ledger/blob/main/docs/REFERENCE.md) · [Replay recorded rollouts](https://huggingface.co/spaces/gultekinhasancan79/beancount-ledger-replay)

## Coding agents: [swe-rl-envs](https://github.com/gultekinhasancan79/swe-rl-envs)

Two small environments test whether a code patch restores the intended behavior: shared state across Python calls, and pagination that must follow the cursor even after a short page.

33 visible tests + 22 held-out tests · ten verification gates per environment, the last an out-of-process judge · isolated, pinned Docker execution

[grader-audit](https://github.com/gultekinhasancan79/swe-rl-envs/tree/main/plugins/grader-audit) packages the attacks used on these verifiers as a Claude plugin, so you can run them against your own grader.

[v0.1.0 release](https://github.com/gultekinhasancan79/swe-rl-envs/releases/tag/v0.1.0) (nine gates; gate 10 and grader-audit were added on main afterwards)

Both environments are listed in [awesome-agent-rl-environments](https://github.com/V01dMur10c/awesome-agent-rl-environments), and beancount-ledger is public on [Prime Intellect's Environments Hub](https://app.primeintellect.ai/dashboard/environments/cangultekn/beancount-ledger).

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
