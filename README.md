<p align="center">
  <img src="assets/evidence-lab-hero.jpg" alt="Difference Theory logo-inspired artwork: a chrome mask marked with phi beside an evidence graph" width="100%">
</p>

<h2 align="center">Evidence before action.</h2>

# Reg Saddler (@zaibatsu) — Founder & Principal Researcher, Difference Theory

[Tools](#the-public-toolkit) · [Research](#research-direction) · [Working rule](#working-rule) · [Contact](#contact)

**Building evidence-gated methods for multi-agent systems, grounded in eighteen years across enterprise systems, networks, security, migrations, and recovery.**

> I build AI systems that have to show their work before their outputs can authorize action.

My current work asks a practical question: when several AI agents agree, what would justify treating that agreement as evidence rather than repetition? I build small, inspectable tools for provenance, verifier independence, adversarial testing, and fail-closed decisions.

<a id="start-here"></a>

## Choose a starting point

- **Record a command:** [receipt-run-lite](https://github.com/regsaddler/receipt-run-lite#quickstart) captures what ran and what it returned.
- **Explore answer stability:** [semantic-entropy](https://github.com/regsaddler/semantic-entropy#quickstart) includes an offline self-check and a published failed extension.
- **Monitor dependency changes:** [osv-threat-delta](https://github.com/regsaddler/osv-threat-delta#quick-start) preserves exact OSV evidence and reports what changed.
- **Check Word review residue:** [docx-residue-check](https://github.com/regsaddler/docx-residue-check#run-it) inspects local DOCX packages without uploading documents.
- **See the research:** [Difference Theory](https://differencetheory.com/) explains the broader direction; [Boundary Snapshot 01](https://differencetheory.com/boundary-snapshot-01/) shows a public instrument.

## Public Instruments

| Tool | Focus | Fail-Closed Boundary | Repo |
| --- | --- | --- | --- |
| semantic-entropy | Answer-stability screening | Stable answers are not treated as true | [Repository](https://github.com/regsaddler/semantic-entropy) |
| receipt-run-lite | Local command receipts | A receipt is not proof of correctness and existing outputs are never overwritten | [Repository](https://github.com/regsaddler/receipt-run-lite) |
| osv-threat-delta | Exact lockfile advisory deltas | Findings cannot authorize installation, remediation, quarantine, or deployment | [Repository](https://github.com/regsaddler/osv-threat-delta) |
| docx-residue-check | Read-only DOCX residue inspection | Files stay local; malformed or unsupported packages remain unverified | [Repository](https://github.com/regsaddler/docx-residue-check) |

<a id="public-work"></a>

---

## The public toolkit

### [semantic-entropy](https://github.com/regsaddler/semantic-entropy)

A standard-library-only Python implementation of semantic-entropy screening for answer stability.

- Runs locally against OpenAI-compatible endpoints.
- Includes 45 deterministic self-checks.
- Treats stability as a screening signal, never as truth.
- Publishes the preregistration and negative result from an extension that failed its own criteria.

That last point matters. I kept the simpler version instead of tuning the experiment until it passed.

### [receipt-run-lite](https://github.com/regsaddler/receipt-run-lite)

A small standard-library wrapper that preserves what a local command actually returned.

- Captures exit status, elapsed time, byte counts, and SHA-256 hashes.
- Keeps raw command arguments out of the receipt unless explicitly requested.
- Refuses to overwrite existing output paths.
- States its limits mechanically: unsigned, not independently validated, and not proof of correctness.

### [osv-threat-delta](https://github.com/regsaddler/osv-threat-delta)

A dependency-security instrument for exact, hash-pinned Python lockfiles.

- Preserves the bounded OSV response as evidence.
- Separates new, changed, and resolved advisories.
- Reconstructs findings from retained inputs.
- Cannot install, upgrade, quarantine, deploy, or claim exploitability.

### [docx-residue-check](https://github.com/regsaddler/docx-residue-check)

A local, standard-library inspection helper for review residue in Word documents.

- Checks comments, revisions, selected metadata, hidden-text settings, and package residue.
- Emits bounded JSON findings without document body text.
- Rejects malformed or unsupported packages as unverified.
- Does not upload, alter, or authorize publication of documents.

## Research direction

- Multi-agent influence, shared context, and shared-evidence dependence
- Verifier independence and authority boundaries
- Claim provenance, reproducible receipts, and negative controls
- Context continuity without silently promoting stale state
- Harness changes that must outperform boring baselines and survive removal tests

<p align="center">
  <img src="assets/evidence-gate.svg" alt="Claim to receipt to verifier to action, with failed checks preserved as residue" width="100%">
</p>

---

## Working rule

A fluent answer is not a verified answer. A clean test is not scientific validation. A failed experiment is useful when its falsifier, inputs, and limits remain visible.

My work therefore follows a short loop:

1. State what would change the decision.
2. Pre-register the expected effect and failure condition.
3. Compare against a simple baseline.
4. Preserve the raw result and the negative case.
5. Promote nothing from self-certification alone.

## Background

I founded [Difference Theory](https://differencetheory.com/) after a career in enterprise systems, networks, security, migrations, and recovery. Earlier public work included digital publishing and information propagation at scale. I was a founding co-host of [*The Drill Down*](https://geeksofdoom.com/2012/09/21/the-drill-down-249-flashback-to-number-one) and returned for its [500th episode](https://geeksofdoom.com/2017/11/10/drill-down-500-ten-years-tech).

## Contact

[Research grants and fixed-scope audits](https://differencetheory.com/#work) · [Difference Theory](https://differencetheory.com/) · [@zaibatsu](https://x.com/zaibatsu) · [Claude profile](https://claude.ai/u/zaibatsu)

**Live edge posture (verified December 9, 2026):** TLS 1.3 minimum · X25519MLKEM768 key agreement · DNSSEC authenticated. Edge and DNS observation only; the public WebPKI leaf remains classical ECDSA.

I am open to technical review, adversarial probes, and research conversations about dependable multi-agent systems.
