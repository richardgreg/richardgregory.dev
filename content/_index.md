+++
title = 'Richard Gregory'
+++

# Richard Gregory

<p class="tagline">test infrastructure · developer tooling · Python · Ethereum</p>

I work on test infrastructure in large open-source projects. Most recently, I audited the test suite that Ethereum's post-quantum consensus clients share, and found that more than half of its fork-choice checks were never enforced.

I'm currently learning Rust and hash-based signatures (leanXMSS), so I can test Ethereum's post-quantum upgrade in more depth.

---

## Work

### Finding the checks that never ran

[Hive](https://github.com/ethereum/hive) runs independent Ethereum clients against one specification. If it skips a check, a client can be wrong and still pass.

- **The audit:** I compared what the test fixtures specify with what Hive enforces. It enforced 457 of 993 fork-choice checks and 76 of 331 state-transition values. The [audit](https://hackmd.io/@gregcardo/SkoKG0TTGx) has the method and the [final report](https://hackmd.io/@gregcardo/BJDFbGLnzx) has the totals.
- **The fix:** 397 of the skipped checks came from field names that didn't match. I wrote the fix in Rust and compared seven clients before and after, with no new failures. [#1602](https://github.com/ethereum/hive/pull/1602) is open for review.
- **The next layer:** I wrote stricter state-transition checks that need clients to report more of their state. [#1637](https://github.com/ethereum/hive/pull/1637) is open for review.

### Open source

- **[execution-spec-tests](https://github.com/ethereum/execution-spec-tests):** the Python framework that generates tests for Ethereum's execution clients. I had 10 pull requests merged, including one that made a core test API reject invalid arguments it used to ignore ([#1739](https://github.com/ethereum/execution-spec-tests/pull/1739)).
- **[Optimism docs](https://github.com/ethereum-optimism/docs):** 20 merged pull requests for people who build on Optimism, such as the [batcher configuration reference](https://github.com/ethereum-optimism/docs/pull/1215).
- **[Fedora docs CI](https://github.com/richardgreg/fedora-docs-ci):** an Outreachy project in Python that builds a preview of each documentation pull request and posts the link on it.

The [CV](/cv/) has dates and the rest of my experience.

---

## Writing

- [Fixture audit](https://hackmd.io/@gregcardo/SkoKG0TTGx): what Hive checks, and what it skips
- [Ethereum Protocol Fellowship final report](https://hackmd.io/@gregcardo/BJDFbGLnzx): what I set out to do, what changed and what's left

{{< posts-by-category order="Technical,Non-technical" >}}

---

## Connect

Open to remote roles in test infrastructure, developer tooling and protocol testing.

[Email me](mailto:gregory.o.richard@gmail.com) · [GitHub](https://github.com/richardgreg) · [LinkedIn](https://www.linkedin.com/in/richardgreg) · [X](https://x.com/gregcardo)
