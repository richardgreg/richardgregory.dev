+++
title = 'CV'
# FRAMEWORK (description): third person, under ~155 characters. Name + role +
# 2 or 3 terms people search for + one differentiator. Google shows this
# under the page title, so write it as the answer to "who is Richard Gregory?"
description = 'CV of Richard Gregory, protocol engineer focused on Ethereum consensus testing: spec tests, Hive interop simulators and differential testing in Rust and Python.'
profilePage = true
toc = false
+++

<!--
WRITING GUIDE. Each FRAMEWORK block sits above the text it helps you replace.
The existing text is a placeholder: keep, rewrite or delete it.
Delete each block once you've written your version. HTML comments are
published in the page source, so none of these should reach main.

Rules for the whole CV:
  1. Every line is a claim you can defend for 20 minutes in an interview.
  2. Describe your contribution, not the project's scope.
  3. Prefer numbers and links to adjectives.
  4. The CV and the homepage tell the same story; the CV adds dates and proof.
-->

# Richard Gregory

<!-- FRAMEWORK: headline line
[Title you can defend in an interview] · [location + timezone] · [availability]
Title test: if a recruiter searched this title, would your page be a fair
match? Use the same title as `jobTitle` in hugo.toml.
-->

Protocol engineer, consensus testing · Port Harcourt, Nigeria (UTC+1) · Open to remote roles

[GitHub](https://github.com/richardgreg) · [Writing](/posts/)
<!-- TODO: add email / LinkedIn / X here. -->

## Summary

<!-- FRAMEWORK: summary, 3 sentences: IDENTITY, BRIDGE, VECTOR
  1. IDENTITY: who you are now, as a role plus a focus. Not who you were.
  2. BRIDGE: which specific skills from earlier work make you better at
     this work (shipping production systems, debugging, owning something
     end to end...). Name them; "transferable skills" says nothing.
  3. VECTOR: what you're building toward and the role you want next.
Decide first: lead with the transition ("moving from web2 into...") or lead
with what you do now and let the history sit under Experience? The first is
candid about a career change; the second reads more senior. Choose on purpose.
-->

Software engineer moving from three years of professional web2 work into Ethereum protocol development, focused on consensus client testing: spec tests, interop simulators and differential testing. Currently studying hash-based signatures (leanXMSS) to test Ethereum's post-quantum upgrade.

## Protocol work

<!-- FRAMEWORK: protocol work
Header: **Program: project** · dates · link to proposal or final update
Each bullet: ACTION VERB + WHAT + SCOPE + RESULT
  - Verb: what you did (audited, wrote, found, ported, designed, fixed).
  - What: the artifact or system you touched.
  - Scope: how big (clients covered, test cases, endpoints, spec sections).
  - Result: what changed because of you (bugs found, coverage added, PRs
    merged, who adopted it).
Accuracy pass: for each bullet below, ask "did I do this, or is this what
the project does?" Rewrite or cut anything in the second group.
Aim for 3 bullets, strongest first.
-->

**Ethereum Protocol Fellowship: lean consensus interop testing**
<!-- TODO: dates, and a link to your project proposal or final update -->

- Audited and extended the interoperability test suite for lean consensus clients (Ream, Zeam and others) against the `leanSpec` Python reference.
- Used Lighthouse's `ef_tests` as the reference architecture for the test harness.
- Differential testing across two layers: HTTP/JSON-RPC tooling endpoints and the libp2p wire layer, driven by a Hive-style orchestrator.

## Experience

<!-- TODO: replace with your real roles: company, title, dates and one or two lines each. -->

<!-- FRAMEWORK: each role
**Title**, Company · start to end
1 to 3 bullets, each shaped: "Did X, measured by Y, by doing Z."
Choose bullets for what transfers to protocol work, not for what felt
biggest at the time. Prompts:
  - What did you build that ran in production, and for how many users?
  - What broke, and how did you find and fix it?
  - What did you own end to end?
  - Where did you write tests, CI or tooling that others relied on?
-->

**Software Engineer**, Company name · 20XX – 20XX

- What you built, and its impact.

## Open source

<!-- TODO: add the project names and dates for each internship. -->

<!-- FRAMEWORK: each internship
**Org**: [project name](link) · dates
One line: what you shipped, plus the evidence (merged PRs, feature landed,
docs or tool other people use). Add a second line only if it shows a skill
the rest of the CV doesn't.
-->

- **Linux Foundation** internship: project name.
- **Outreachy** internship: project name.

## Skills

<!-- FRAMEWORK: skills
Rule: list a skill only if something on this page or your GitHub shows it.
If it helps you stay honest, sort by depth:
  - Production: used to ship work others depended on.
  - Working: built real things with it.
  - Learning: in progress, and labelled as such.
Check each line below against the rule. In particular: does Rust belong
under Languages, under Currently learning, or both with a qualifier?
-->

- **Languages:** Rust, Python
- **Testing:** consensus spec tests (`ef_tests` patterns), Hive simulators, differential and interoperability testing
- **Protocol:** Ethereum consensus, libp2p, SSZ
- **Tooling:** Linux, Git, Docker <!-- TODO: confirm and extend -->
- **Currently learning:** hash-based signatures (leanXMSS), post-quantum consensus

## Education

<!-- FRAMEWORK (optional): one line under the degree if a project, thesis or
habit from it shows engineering rigor that you still use. Otherwise leave
the degree on its own. -->

**BSc Mechanical Engineering**, Kwame Nkrumah University of Science and Technology (KNUST), Ghana

## Languages

English (fluent) · German (A2)
