# Problem Statement (Detailed, Mapped Plan)

## 1) Title
**Autonomous Discovery of Business-Logic Bugs & Access Loopholes in an Existing SaaS Product (Example: Google Drive-like system)**

## 2) Background / Context
Google Drive jaise products mein sirf code bugs nahi, balki **permission, sharing, link-access, ownership transfer, versioning, integration** jaise flows mein logic loopholes ho sakte hain.  
Aaj security tools crashes/memory issues pakad lete hain, par *“ye feature ka misuse ho sakta hai”* type issues dhoondhna mostly human experts karte hain.

## 3) Core Problem
Ek AI system banana jo existing software ko samjhe aur khud se aise loopholes dhoondhe jo:
- product ke intended rules ko todte hain,
- unauthorized access/data leak/actions allow karte hain,
- normal testing mein miss ho jate hain.

**Problem statement:**  
> “Given a live/replica SaaS application and its observable behavior, autonomously identify, reproduce, and report high-impact business-logic vulnerabilities with minimal human guidance and low false positives.”

## 4) Scope (In-scope)
- Permission & sharing flows (view/comment/edit/owner)
- Public link / expired link / shared drive edge cases
- Role changes, ownership transfer, access revocation
- API + UI behavior mismatch
- File/folder inheritance loopholes
- Integration access (3rd-party app permissions) 

## 5) Out of Scope (initial)
- Physical attacks, social engineering
- Zero-day memory corruption in kernel/browser
- DDoS/performance-only issues (unless security impact ho)

## 6) Inputs
- Product surface: web UI, APIs, docs (public)
- Test environment / sandbox accounts (different roles)
- Allowed actions & rules of engagement
- Existing specs/policies (if available)
- Logs/telemetry (optional)

## 7) Expected Output (per finding)
Har finding mein ye hona chahiye:
1. **Bug/Loophole title**
2. **Affected component/flow**
3. **Steps to reproduce** (exact)
4. **Expected behavior** (policy/intent)
5. **Actual behavior**
6. **Impact** (data leak, privilege escalation, etc.)
7. **Severity** (Critical/High/Medium/Low)
8. **Evidence** (screenshots/logs/request-response)
9. **Fix suggestion**

## 8) Why This Is Hard (Gap)
- AI ko “intended behavior” samajhna padta hai, sirf code run nahi.
- Business logic product-specific hoti hai; generic pattern matching fail hota hai.
- False positives zyada: har unusual behavior bug nahi hota.
- Safe reproduction zaroori hai (real user data harm na ho).
- Multi-step stateful flows (A shares with B, B changes role, C accesses...) hard hain.

## 9) Risks
| Risk | Impact | Mitigation |
|---|---|---|
| False positive reports | Security team ka time waste | Evidence + reproducibility gate |
| Unsafe testing | Real data damage/leak | Sandbox-only, rate limits, no-prod policy |
| Missed critical bug | False confidence | Human review + coverage tracking |
| Agent goes out of scope | Legal/compliance issue | Strict rules of engagement |
| Duplicate findings | Noise | Dedup by flow/state/signature |

## 10) Success Metrics (KPIs)
- **Valid finding rate:** >= 70% reported issues confirmed
- **High-impact findings:** at least X Critical/High bugs per test cycle
- **Reproducibility:** 100% reports with clear repro steps
- **Coverage:** % critical user flows tested
- **Time-to-discovery:** manual baseline se faster
- **False positive rate:** < 30%

## 11) Mapped Execution Plan

### Phase 0 — Setup (1 week)
- Sandbox environment + test accounts (owner/editor/viewer/external)
- Rules of engagement define karo
- Logging/evidence capture setup

### Phase 1 — System Understanding (1-2 weeks)
- Product flows map karo (share, revoke, link, transfer, API)
- “Intended policy” matrix banao (role x action x resource)
- Attack surface list banao

### Phase 2 — Hypothesis Generation (1 week)
- Har flow ke liye loophole hypotheses:
  - “Revoked user still has access via old link?”
  - “Editor can escalate to owner?”
  - “API allows action UI blocks?”
- Prioritize by impact + likelihood

### Phase 3 — Autonomous Testing (2-4 weeks)
- Agent multi-step test cases run kare
- State changes track kare (before/after access)
- Anomalies capture kare (status code, UI state, data visibility)

### Phase 4 — Validation & Triage (1 week)
- Reproduce 2-3 times
- Deduplicate
- Severity/impact assign
- Human security review

### Phase 5 — Report & Fix Loop
- Structured report submit
- Fix verify/retest
- Regression tests add karo

## 12) Example Test Case (Drive-like)
- **Hypothesis:** “Folder access revoke karne ke baad bhi user file ko direct link se access kar pa raha hai.”
- **Steps:** Owner shares folder with User B → User B opens file link → Owner revokes B → B retries direct file link/API.
- **Expected:** Access denied.
- **Actual (if bug):** File still accessible.
- **Impact:** Unauthorized data access after revocation (High/Critical).
