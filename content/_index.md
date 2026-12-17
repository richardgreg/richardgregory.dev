+++
title = 'Richard Gregory'
+++

<!--
WRITING GUIDE. Each FRAMEWORK block sits above the text it helps you replace.
The existing text is a placeholder: keep, rewrite or delete it.
Delete each block once you've written your version. HTML comments are
published in the page source, so none of these should reach main.

Rules for every line on this page:
  1. First person, present tense, concrete nouns. Cut any adjective you can't
     point to evidence for ("passionate", "experienced", "deep").
  2. Every claim must survive 20 minutes of follow-up questions in an interview.
  3. Write for one reader: a hiring lead or client-team engineer at an
     Ethereum org with 30 seconds. What should they know, and what should
     they do next?
  4. Draft out loud. Explain each section as you would on a call, write that
     down, then trim. Your spoken version is your voice.
-->

# Richard Gregory

<!-- FRAMEWORK: tagline
Shape: 3 to 5 short noun phrases, most important first, joined by " · ".
Filter each candidate through:
  - Search: would someone hiring for your next role type these exact words?
  - Proof: is each one backed by an entry further down this page?
  - Direction: does the set point at where you're going, not only where
    you've been?
Keep it in sync with `tagline` and `keywords` in hugo.toml.
-->

<p class="tagline">consensus testing · test infrastructure · Rust · Ethereum</p>

<!-- FRAMEWORK: intro (2 or 3 sentences). Answer these, in this order:
  1. WHAT + WHERE: what do you do, at which layer of the stack, for whom?
     Shape: "I [verb] [thing] for [who]."
  2. ANGLE or EVIDENCE: why you specifically? One concrete thing: a tool you
     built, a class of bug you hunt, or the lens you bring to the work
     (for example, whether an engineering background shapes how you think
     about failure, if that is true for you).
  3. VECTOR: what are you working toward now, and why does it matter?
Prompts if you're stuck:
  - If someone forwarded this page with a one-line intro, what should it say?
  - Which part of this work would you do unpaid?
  - What do you notice in a spec or a client that others miss?
Test: read it aloud. If it sounds like a LinkedIn bio, say it again the way
you'd say it to a colleague, and write that instead.
-->

I build test infrastructure for Ethereum consensus clients: spec tests, Hive interop simulators and differential testing. Currently learning hash-based signatures (leanXMSS) so I can test Ethereum's post-quantum upgrade.

---

## Writings

{{< posts-by-category order="Technical,Non-technical" >}}

[All posts](/posts/)

---

## Builds

### Ethereum testing

<!-- TODO: link each item to its repo, and confirm the description. -->

<!-- FRAMEWORK: each build entry
**[Name](link)**: [what it is, one noun phrase]. [Why it exists: the problem
or risk it addresses]. [Your part: what you specifically did]. [Proof: a
number, a bug found, a merged PR, who uses it.]
Questions that pull the words out:
  - What would go wrong, or go unnoticed, if this didn't exist?
  - What was the hardest decision you made building it, and why that way?
  - What is one fact a stranger could verify by clicking the link?
Order entries by how much they say about the job you want next, not by date.
-->

- **Lean consensus interop simulator**: a Hive simulator that runs lean consensus clients against each other and against the `leanSpec` reference.

<!-- Add Rust-track artifacts here as each one ships, under a "### Rust" heading, e.g.:
- [ssz-rs-lite](https://github.com/richardgreg/...): SSZ encoding and Merkleization in Rust
-->

---

## Open source

<!-- TODO: link each item (EPF final update, internship project pages). -->

<!-- FRAMEWORK: each open-source entry
**Program or org** ([project](link)): [what the project does, one clause].
[What you shipped]. [The skill it gave you that carries into protocol work.]
The point of this section is a track record: shipping in public codebases
with maintainers reviewing your work. For each entry, pick the one detail
that proves that best (merged PRs, a feature that landed, a talk, a report).
-->

- **Ethereum Protocol Fellowship**: audited and extended the lean consensus interop test suite, using Lighthouse's `ef_tests` as the reference architecture.
- **Linux Foundation** internship
- **Outreachy** internship

---

## Connect

[GitHub](https://github.com/richardgreg) <!-- add: · [X](...) · [LinkedIn](...) -->

<!-- FRAMEWORK: availability line
Shape: [role you want] + [what you bring to it] + [exactly how to reach you].
  - Role: name it the way a job post would, so it matches what people search.
  - Bring: the one thing you want them to remember about you.
  - Action: one clear next step (email, DM, booking link). A line with no
    next step gets read and closed.
Keep it consistent with `availability` in hugo.toml.
-->

Open to remote protocol engineering roles: consensus testing, spec hardening and test infrastructure.
