+++
title = 'CV'
description = 'CV of Richard Gregory, software engineer in test infrastructure and developer tooling: Python, pytest, CI, test suite audits and Ethereum client testing.'
profilePage = true
toc = false
+++

# Richard Gregory

Software Engineer, Test Infrastructure · Port Harcourt, Nigeria (UTC+1) · Open to remote roles

[Email](mailto:gregory.o.richard@gmail.com) · [GitHub](https://github.com/richardgreg) · [LinkedIn](https://www.linkedin.com/in/richardgreg) · [Writing](/posts/)

## Summary

I work on test frameworks, CI and developer tooling, mostly in Python, inside large open-source codebases. In 2026 I audited the shared test suite for Ethereum's post-quantum consensus clients and found that 536 of its 993 fork-choice checks were never enforced. I'm looking for remote work in test infrastructure, developer tooling or protocol testing.

## Test infrastructure

**Integration test hardening, Ethereum Protocol Fellowship** (permissionless participant) · 2026 · [final report](https://hackmd.io/@gregcardo/BJDFbGLnzx)

Hive is the shared platform that tests independent implementations of the Ethereum network against one specification.

- [Audited](https://hackmd.io/@gregcardo/SkoKG0TTGx) what the suite really checked. It enforced 457 of 993 fork-choice checks and 76 of 331 state-transition values.
- Traced 397 silently skipped checks to mismatched field names, and wrote the fix in Rust with unit tests. Compared results before and after on seven clients, with no new failures ([#1602](https://github.com/ethereum/hive/pull/1602), open).
- Extended the response format and wrote new checks, which would take enforced state-transition values from 76 to 280. A run on seven clients showed that none report the new state root yet, so each needs an update first ([#1637](https://github.com/ethereum/hive/pull/1637), open).

**Open-source contributor, Ethereum execution-spec-tests and execution-specs** · Jan 2024 – Aug 2025

execution-spec-tests is the Python and pytest framework that generates the tests Ethereum execution clients run. I had 10 pull requests merged.

- **Input validation:** made a core test API reject invalid arguments, which had been silently ignored, and fixed the existing tests this exposed ([#1739](https://github.com/ethereum/execution-spec-tests/pull/1739)).
- **Command-line tools:** fixed a cache option that was being ignored ([#1851](https://github.com/ethereum/execution-spec-tests/pull/1851)) and added direct fixture extraction, replacing separate download scripts ([#1861](https://github.com/ethereum/execution-spec-tests/pull/1861)).
- **CI:** added changelog format checks to CI, pre-commit and tox ([#1691](https://github.com/ethereum/execution-spec-tests/pull/1691)).
- **Specification code:** refactored test setup and receipt logic in execution-specs, the Python specification of Ethereum's execution layer ([#884](https://github.com/ethereum/execution-specs/pull/884)).

## Other experience

- **Documentation contributor, Optimism** · Apr 2024 – Mar 2025. 20 merged pull requests for people who run blockchain infrastructure, including an expanded [batcher configuration reference](https://github.com/ethereum-optimism/docs/pull/1215) and a guide to the [proxyd request router](https://github.com/ethereum-optimism/docs/pull/857).
- **Independent software engineer** · 2022 – 2024. Python Discord bots with permissions and LLM chat, and small client websites.
- **The Linux Foundation** · Jun – Aug 2022. API endpoints and V2 profile configuration, with unit and integration tests to a coverage target of at least 80%.
- **Outreachy intern, Fedora Project** · Dec 2020 – Jun 2021. Designed and deployed CI for the Fedora documentation site, with automated dead-link detection and email alerts.

## Skills

- **Languages:** Python (main), TypeScript/JavaScript, Go, Rust (used for the Hive work)
- **Testing:** pytest, fixture design, integration testing, coverage auditing
- **Infrastructure:** CI/CD, pre-commit, tox, Docker, Linux, Git
- **Backend:** API design, SQL and NoSQL databases
- **Ethereum:** Hive, execution-layer tests, consensus fork-choice and state-transition fixtures

## Education

**BSc Mechanical Engineering**, Kwame Nkrumah University of Science and Technology (KNUST), Ghana · 2015

## Languages

English (fluent) · German (A2)