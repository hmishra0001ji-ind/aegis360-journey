# From Problem Discovery to Solution — Aegis-360 Journey (Website/SaaS Case)

This repo shows the full journey: **how the problem was found → what problem statement was chosen → what was already solved → where gaps remained → final solution → PoC proof**.

## 1) How the problem was found (Discovery)

### Observation
AI/LLM systems solve given problems fast, but mostly work on existing patterns/data. They often:
- solve the prompt, but don’t discover the real-world problem by themselves,
- give correct-looking outputs without full grounded proof,
- miss business-logic intent ("should this be allowed?") in real systems.

### Real-world angle (website/SaaS)
For a website/SaaS product (example: Google Drive-like system), the real risk is not only code bugs.  
Big risks are **business-logic/access loopholes**:
- revoked user still accessing file/link
- role/permission bypass
- IDOR/BOLA (accessing another user's object)
- race-condition double actions
- cache leaks / stale access after state change

These are hard because they depend on **intent + state + identity + workflow**.

## 2) Problem statement chosen

> Build a system that can autonomously find, reproduce, and report high-impact business-logic/access loopholes in an existing SaaS/web product (like Drive), with low false positives and evidence.

Detailed statement: [`docs/01-problem-statement.md`](docs/01-problem-statement.md)

## 3) What was already solved (partial)

Existing tools/methods help, but are partial:
- SAST (code patterns)
- DAST/scanners (runtime surface)
- API/schema tests
- WAF/CDN rules
- Fuzzing
- SCA/secrets/CI checks
- Bug bounty/manual pentest
- AI code review

Landscape: [`docs/02-what-is-already-solved.md`](docs/02-what-is-already-solved.md)

## 4) Gaps found (proof-based)

We mapped gaps/bugs in partially applied methods and deduped them.

**Final deduped result:** 16 categories, 120 unique issues  
Proof-based list: [`docs/03-gaps-bugs-proof-final.md`](docs/03-gaps-bugs-proof-final.md)

Examples of major gaps:
- BOLA/IDOR ownership-context miss
- GraphQL resolver/batching/auth gaps
- Race condition / TOCTOU
- Cache deception/poisoning
- WAF/parser/desync mismatches
- CI/CD supply-chain weaknesses
- False assurance ("scan clean" != secure)

## 5) Solution (Aegis-360)

We designed **Aegis-360**: an evidence-gated security verification platform.

### Core rule
`PASS / FAIL / UNKNOWN`  
**UNKNOWN = BLOCK** (no silent pass)

### What it does
- Uses existing tool signals (+ point)
- Adds intent/invariants (role × action × object)
- Runs verification (authZ, race, cache, parser/GraphQL, workflow)
- Stores evidence
- Blocks release on unproven/unknown
- Converts findings into regression tests

Total solution map (all 120 issues): [`docs/05-solution-total-v4.md`](docs/05-solution-total-v4.md)  
SDLC plan: [`docs/04-sdlc-plan.md`](docs/04-sdlc-plan.md)

## 6) PoC proof (practical)

A local PoC proved core controls:
- fail-closed authZ
- BOLA blocked
- race/idempotency safe (single redemption)
- UNKNOWN blocks release
- private response no-store

Result: **11/11 PASS**

Practical demo repo: https://github.com/<your-username>/aegis360-mvp  
(Replace with your actual GitHub link after push.)

## 7) Journey summary

```text
Observation (AI solves fast, but gaps remain)
        -> Website/SaaS real problem identified
        -> Problem statement defined
        -> Existing solutions mapped
        -> Gaps/bugs proved (16 categories, 120 issues)
        -> Aegis-360 solution designed
        -> MVP built + PoC proof (11/11 PASS)
```

## Author note
This project is shared as a practical, evidence-first approach. The PoC proves key mechanisms; full production proof requires pilot deployment + real-flow evidence + authorized red-team retest.