# Reg Saddler

**Founder & Principal Researcher, [Difference Theory](https://differencetheory.com/)** · [@zaibatsu](https://x.com/zaibatsu)

[Four demos](#four-ways-a-handoff-can-go-wrong) · [Field guide](FIELD-GUIDE.md) · [The test we failed](#why-we-kept-the-simpler-version) · [Contact](#contact)

<p align="center">
  <img src="assets/evidence-lab-hero.jpg" alt="Difference Theory logo-inspired artwork: a chrome mask marked with phi beside an evidence graph" width="100%">
</p>

## Evidence before action.

**The radio says the bridge is open. So does the map. Would you send the truck?**

I'd like to know who actually saw the bridge.

I spent eighteen years working on enterprise systems, networks, security, migrations and recovery. Today I build small tools to ask a similar question of AI agents: when they agree, what did each one check for itself?

<a id="start-here"></a>

<a id="public-work"></a>

## Four ways a handoff can go wrong

These are fictional cases you can run locally. Pick one. Change a fact and see which decisions should change with it.

[![Boundary Snapshot. Twelve counts match. Eight decisions flip.](assets/field-guide/01-logs.jpg)](https://github.com/regsaddler/boundary-snapshot)

[Boundary Snapshot](https://github.com/regsaddler/boundary-snapshot#try-the-handoff) · Two release logs agree on every summary count. Ask about one patch, in one region, at one time. One says yes. The other says no.

[![Consensus Is Not Evidence. Five reports trace back to one bulletin. Were there five independent checks?](assets/field-guide/02-bridge.jpg)](https://github.com/regsaddler/consensus-is-not-evidence)

Are these independent reports? [Consensus Is Not Evidence](https://github.com/regsaddler/consensus-is-not-evidence#follow-the-reports) traces the radio and the map back to the same bulletin. We know who quoted whom, not who saw the bridge.

[![Decision Diff. New draft. What is on hold? The photo terms are missing.](assets/field-guide/03-guide.jpg)](https://github.com/regsaddler/decision-diff)

[Decision Diff](https://github.com/regsaddler/decision-diff#compare-the-records) · A museum revises its guide and loses the photo terms. Printing waits. Does the designer need to start over?

[![Chief of Staff Lite. Two yes votes hide a change from both to either.](assets/field-guide/04-rule.jpg)](https://github.com/regsaddler/chief-of-staff-lite)

[Chief of Staff Lite](https://github.com/regsaddler/chief-of-staff-lite#try-your-own-votes) · An assistant changes **both** to **either**. With two yes votes, both rules say Ready. Now take away one yes.

<a id="research-direction"></a>

## Why we kept the simpler version

We tested a new version of [Semantic Entropy](https://github.com/regsaddler/semantic-entropy) by rephrasing questions and comparing answers across model families. In [one preregistered run](https://github.com/regsaddler/semantic-entropy/blob/main/receipts/PREREGISTRATION_v0.2_falsifier.md), we asked which iPhone was the latest. The local models agreed. Their answer was already out of date.

The new version needed to catch at least two more errors on that test set. **It caught zero more.** [Read the result from that run and its limits.](https://github.com/regsaddler/semantic-entropy#the-failure-up-front)

<a id="the-public-toolkit"></a>
<a id="public-instruments"></a>

## Tools for everyday work

- [Semantic Entropy](https://github.com/regsaddler/semantic-entropy#quickstart) compares answers to a repeated question. It includes 45 deterministic self-checks.

- [Receipt Run Lite](https://github.com/regsaddler/receipt-run-lite#quickstart) records a command’s exit code and SHA-256 hashes of its output. The unsigned receipt doesn't prove the output is correct.
- [OSV Threat Delta](https://github.com/regsaddler/osv-threat-delta#quick-start) shows which advisories changed for pinned Python dependencies. A live scan shares package names and versions with OSV.
- [DOCX Residue Check](https://github.com/regsaddler/docx-residue-check#run-it) inspects local DOCX packages without uploading documents. It looks for comments, revisions and other review traces.

[![A field guide to nine projects. Choose a question about evidence, decisions or records.](assets/field-guide/05-atlas.jpg)](FIELD-GUIDE.md)

[Explore all nine projects](FIELD-GUIDE.md) · [Boundary Snapshot 01 on the web](https://differencetheory.com/boundary-snapshot-01/)

## Working rule

A fluent answer is not a verified answer. Before a test, say what would change the decision. Afterwards, keep the result that didn't go your way.

<p align="center">
  <img src="assets/evidence-gate.svg" alt="Claim to receipt to verifier. A pass allows action; a failed check stays on record for review." width="100%">
</p>

## Contact

For a fixed-scope audit, start with one decision your system makes and the evidence it relies on.

[Research grants and fixed-scope audits](https://differencetheory.com/#work) · [Difference Theory](https://differencetheory.com/) · [@zaibatsu](https://x.com/zaibatsu) · [Claude profile](https://claude.ai/u/zaibatsu)

<details>
<summary>Background and a dated site check</summary>

<a id="background"></a>

Earlier public work included digital publishing and information propagation at scale. I was a founding co-host of [*The Drill Down*](https://geeksofdoom.com/2012/09/21/the-drill-down-249-flashback-to-number-one) and returned for its [500th episode](https://geeksofdoom.com/2017/11/10/drill-down-500-ten-years-tech).

**Historical site check (verified December 9, 2026):** TLS 1.3 minimum · X25519MLKEM768 key agreement · DNSSEC authenticated. Edge and DNS observation only; the public WebPKI leaf remains classical ECDSA. This describes that check only, not current service.

</details>
