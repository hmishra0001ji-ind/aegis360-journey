# Aegis-360 v4 TOTAL (All Parts, All 16 Categories, All 120 Issues)
## Prevent + Detect + Respond + Recover + Govern + Design/Engineering + Test Proof

> Safe note: High-level adversarial failure modes included for hardening only. No exploit steps/payloads.

## Global operating model (applies to all 120)
- **Prevent:** secure defaults, fail-closed, least privilege, invariant-based design.
- **Detect:** audit logs, anomaly signals, drift detection, canary checks.
- **Respond:** auto-contain, revoke/disable/block, incident triage, owner paging.
- **Recover:** rollback, restore, rotate secrets, customer/tenant remediation.
- **Govern:** owner, SLA, exception expiry, risk review, change approval.
- **Proof:** PASS/FAIL/UNKNOWN evidence. UNKNOWN on critical flow = release block.

---

## Category 1 — Static Analysis (SAST/CodeQL/Semgrep) | 1-10
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 1 | FN miss | Semantic rules + secure frameworks | Diff+nightly scan, gap alerts | Block merge, hotfix review | Patch + backscan releases | AppSec owns rules | Dynamic proof for critical flows |
| 2 | Undetected commits | Mandatory PR scan | Scan coverage dashboard | Fail pipeline | Re-scan history | Dev lead SLA | No merge if incomplete |
| 3 | FP noise | Rule tuning, typed suppressions | FP-rate metrics | Triage queue | Restore suppressed true positive | Rule owner | Suppression expiry required |
| 4 | Auth flow miss | Central authZ middleware | Lint/raw-access alerts | Block endpoint | Add authZ + audit | Platform owner | AuthZ tests per endpoint |
| 5 | Taint not policy | Policy-as-code decisions | Decision-log audits | Deny unsafe path | Rebuild policy | Security+Product | Allow/deny tests |
| 6 | Rule brittleness | Variant rule pack | Rule regression failures | Rollback bad rule | Update corpus | AppSec | Rule corpus pass |
| 7 | Low coverage | Layered scanners | Coverage by repo/lang | Add scanner | Rescan backlog | Eng mgmt | Min coverage threshold |
| 8 | Build/model blind spots | Build manifest/index | Incomplete-model alert | Fail scan job | Rebuild model | Build owner | Complete model gate |
| 9 | Sanitizer errors | Approved sanitizer catalog | Sink review alerts | Remove unsafe sanitizer | Replace implementation | Security architect | Sanitizer review pass |
| 10 | False confidence | Evidence gate policy | “Clean scan only” alert | Block release | Re-run full suite | CISO policy | No scan-only release |

## Category 2 — DAST / Crawlers | 11-18
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 11 | AuthZ unverifiable | Dedicated authZ suite | Access anomalies | Disable feature | Fix policy | Security | BOLA/BFLA pass |
| 12 | IDOR missed | 2+ identity fixtures | Foreign-object 200 alert | Revoke sessions | Data impact review | AppSec | A/B swap tests |
| 13 | 200 OK leak | Ownership oracle | Response diff | Contain endpoint | Notify/repair | Product+Sec | Owner-field assert |
| 14 | Single-session | Multi-user runner | Identity coverage gap | Rerun tests | Add fixtures | QA owner | UserA/B/Admin covered |
| 15 | Workflow gaps | Stateful scripts | Step telemetry gaps | Pause workflow | Reconcile state | Product eng | E2E flow proof |
| 16 | SPA/GraphQL gaps | Code/spec/traffic inventory | Unseen route alert | Add to scope | Backtest | Platform | Inventory diff zero |
| 17 | Auth barriers | Test MFA/SSO hooks | Auth failure spikes | Fix harness | Re-run | QA/Sec | Authenticated scan success |
| 18 | No OOB/oracle | Callback canary | Missing-evidence alert | Mark UNKNOWN | Re-test with oracle | AppSec | OOB evidence required |

## Category 3 — API / Schema / Contract | 19-26
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 19 | Schema-valid unauthorized | AuthZ before logic | Deny/allow logs | Block endpoint | Patch check | API owner | Negative authZ tests |
| 20 | Class confusion | BOLA/BFLA/BOPLA suites | Misclass alerts | Re-triage | Retest | AppSec | 3-class coverage |
| 21 | Secondary ID trust | Derive tenant from token | ID mismatch logs | Reject request | Audit records | Platform | Tamper tests |
| 22 | Method drift | Method×endpoint policy | Odd method alerts | Disable method | Patch route | API owner | All verbs tested |
| 23 | Version drift | Gateway inventory/deprecation | Shadow endpoint alert | Block old version | Migrate clients | API PM | v1/internal gate |
| 24 | Mass assignment | DTO allowlist | Unknown-field rejects | Block writes | Revert bad data | Backend | Extra-field tests |
| 25 | Nested relation miss | Full-chain authZ | Cross-tenant link alert | Contain | Data fix | Domain owner | Parent-child tests |
| 26 | Async leaks | Re-authZ in jobs | Async access audit | Pause jobs | Revoke artifacts | Platform | Revoke-then-export test |

## Category 4 — GraphQL | 27-33
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 27 | ID enumeration | Opaque IDs + authZ | ID scan patterns | Rate limit/block | Audit access | API owner | AuthZ-not-ID secrecy |
| 28 | node() auth miss | Central node wrapper | Node access logs | Disable node field | Patch resolver | GraphQL owner | Node auth tests |
| 29 | Alias batching | Cost/alias/depth limits | Complexity alerts | Throttle | Tune limits | Platform | Batched read test |
| 30 | Array batching | Per-op auth/rate limits | Batch abuse alerts | Block batching | Adjust clients | API owner | Batch limit test |
| 31 | Nested edge leak | Field-level auth | Sensitive field logs | Hide field | Patch resolver | Domain owner | Nested resolver tests |
| 32 | Metadata overexposure | Restricted introspection | Schema query audit | Restrict schema | Redact metadata | API owner | Introspection policy test |
| 33 | Batched mutations | Limit+idempotency | Mutation bursts | Disable mutation | Reconcile state | Backend | Atomic mutation tests |

## Category 5 — WAF / WAAP / CDN | 34-43
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 34 | Parser discrepancy | Canonical parsing/strict RFC | Normalization anomalies | Block pattern | Patch parser | Edge+App | Differential parse tests |
| 35 | Protocol evasion | Conformance profiles | Bypass telemetry | Virtual patch | Root fix | Edge Sec | Evasion corpus pass |
| 36 | Origin exposed | Origin ACL/mTLS/private | Direct-origin hits | Close origin | Rotate certs | Infra | Direct-origin blocked |
| 37 | Ineffective WAF | WAF-as-code CI tests | Rule drift | Roll forward rule | Restore baseline | Edge Sec | Probe suite pass |
| 38 | Encoding mismatch | Single decode policy | Ambiguous encoding logs | Reject request | Normalize path | App platform | Encoded-path tests |
| 39 | Ruleset gap | Managed+custom rules | Missed-attack alerts | Emergency rule | Tune rule | Edge Sec | Rule regression |
| 40 | Smuggling/desync | HTTP hardening/isolation | Desync indicators | Drop connection | Patch proxy | Infra | CL/TE/H2 suite |
| 41 | Inspection limit | Size limits/full inspect | Oversize anomalies | Block/challenge | Adjust limits | Edge+App | Large-body tests |
| 42 | Header trust | Trusted proxy allowlist | Spoofed-header logs | Strip headers | Fix config | Infra | XFF/Host spoof tests |
| 43 | Virtual patch forever | Root-fix SLA | Patch-age tracker | Escalate | Deploy fix | Sec mgmt | Rule expiry gate |

## Category 6 — Cache / CDN / Proxy State | 44-49
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 44 | WCD | no-store/private default | Cache HIT on private | Purge cache | Invalidate tokens | Web platform | Auth-page cache test |
| 45 | Large-scale WCD | Route classification | Path confusion monitor | Block route | Purge keys | Web platform | Suffix confusion tests |
| 46 | WCP unkeyed inputs | Key allowlist | Key anomalies | Purge poisoned | Patch key | CDN owner | Poison canary test |
| 47 | Missing tenant key | Tenant/user in key | Cross-tenant alert | Purge | Audit exposure | Platform | Multi-tenant cache test |
| 48 | Error caching | Safe status rules | Cached error monitor | Purge | Fix rule | CDN owner | 4xx/5xx cache test |
| 49 | Normalization mismatch | Canonical URL rules | Cache/origin mismatch | Align config | Purge | Edge+App | Parity tests |

## Category 7 — Race / Concurrency / TOCTOU | 50-55
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 50 | Check-then-act race | Atomic DB/constraints | Duplicate action logs | Freeze action | Reconcile records | Backend | Parallel test |
| 51 | Duplicate redemption | One-time consume token | Multi-redeem alert | Disable benefit | Ledger correction | Product+Eng | Concurrent redeem test |
| 52 | Limit bypass | Atomic counters | Limit exceed events | Block creates | Cleanup excess | Backend | Quota race test |
| 53 | Financial abuse | Idempotency+ledger | Duplicate txn alert | Hold funds | Reconcile/refund | Finance+Eng | Retry/concurrency tests |
| 54 | Workflow TOCTOU | Compare-and-set states | Illegal transition logs | Lock workflow | Repair state | Domain owner | Parallel transition test |
| 55 | Tool blind spot | Mandatory race suite | Missing-suite gate | Block release | Add tests | QA/Sec | Race proof required |

## Category 8 — Auth / Session / OAuth / JWT / SSO | 56-63
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 56 | JWT validation flaw | Strict alg/iss/aud/exp | Token failures | Reject tokens | Rotate keys | Identity | Invalid-token matrix |
| 57 | kid/key abuse | Trusted key registry | Unknown kid alert | Block token | Key rotation | Identity | Key confusion tests |
| 58 | OAuth redirect/state/nonce | Exact redirect+PKCE+state | OAuth anomalies | Disable client | Revoke codes | Identity | OAuth negative tests |
| 59 | Unsafe linking | Verified identity bind | Link-change alerts | Unlink | User recovery | Identity | Unverified-link test |
| 60 | Session fixation | Rotate session | Session reuse alert | Invalidate | Force relogin | Identity | Pre/post login test |
| 61 | Incomplete revocation | Server-side revoke/version | Revoked-use alert | Global logout | Token cleanup | Identity | Revoke/logout tests |
| 62 | MFA bypass path | Uniform MFA policy | Alt-flow success alert | Disable flow | Enforce MFA | Identity | Recovery/API/mobile tests |
| 63 | Weak reset tokens | One-time short TTL hashed | Reset abuse alert | Invalidate tokens | Account recovery | Identity | Replay/expiry tests |

## Category 9 — Access Control Lifecycle | 64-70
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 64 | Deleted/archived access | State-aware authZ | Deleted-object access | Block | Restore state | Domain | State tests |
| 65 | Revoked share works | Revoke propagation | Revoked-use logs | Kill links | Purge cache | Platform | Revoke-then-access test |
| 66 | Old artifact access | Short-lived signed URLs | Artifact access logs | Expire links | Regenerate | Storage | Old-link test |
| 67 | Stale transfer perms | Recompute permissions | Old-owner action | Revoke perms | Rebind ACL | Domain | Transfer test |
| 68 | Disabled user active | Immediate session kill | Disabled activity | Lock account | Audit actions | IAM | Disable-then-call test |
| 69 | Alternate path vuln | Central policy all routes | Parity drift | Patch path | Retest all | Platform | All-verb/version tests |
| 70 | Read-only bypass | State machine API+DB | Illegal transition | Block write | Rollback | Domain | Readonly write test |

## Category 10 — Business Logic / Workflow | 71-77
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 71 | Step skip | Server workflow state | Out-of-order alert | Halt flow | Reconcile | Product eng | Skip-step test |
| 72 | Numeric abuse | Strict range/decimal | Overflow alerts | Reject txn | Correct ledger | Finance+Eng | Boundary tests |
| 73 | Coupon abuse | Scope-bound one-time | Reuse alert | Void coupon | Adjust balance | Product | Reuse/stack tests |
| 74 | Refund abuse | Ledger reconciliation | Refund anomaly | Hold account | Reclaim access | Finance | Refund-state test |
| 75 | Entitlement bypass | Server entitlement checks | Limit exceed alert | Disable feature | Recompute plan | Product | Direct-API test |
| 76 | Trial/reset abuse | Risk controls+invariants | Reset-loop alert | Block actor | Cleanup | Growth+Sec | Abuse simulation |
| 77 | Weak state machine | Legal transitions only | Illegal state logs | Freeze entity | Repair state | Domain | State-machine tests |

## Category 11 — Input / Parser / Execution | 78-85
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 78 | Query injection | Parameterized queries | DB anomalies | Block source | Patch query | Backend | Injection tests |
| 79 | SSTI | No user templates | Render anomalies | Disable template | Patch | Backend | SSTI tests |
| 80 | Command injection | No shell/arg allowlist | Process audit | Kill process | Patch | Backend | Command tests |
| 81 | XXE/deserialization | Harden parsers/safe formats | Parser errors | Block upload | Patch parser | Backend | Malformed doc tests |
| 82 | SSRF | Egress allowlist/metadata block | Internal-dest alert | Block egress | Rotate creds | Platform | SSRF OOB tests |
| 83 | Upload confusion | Type sniff+sandbox | Upload anomaly | Quarantine file | Remove file | Storage | Polyglot tests |
| 84 | Zip/path issues | Safe extraction/canonical path | Extraction violation | Abort extract | Cleanup | Backend | Zip-slip tests |
| 85 | DOM sink gaps | CSP/safe DOM APIs | CSP reports | Hotfix | Patch UI | Frontend | DOM/postMessage tests |

## Category 12 — Fuzzing Limitations | 86-90
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 86 | Crash-only oracle | Invariant oracles | Missing-oracle alert | Add oracle | Re-run | QA/Sec | Assertion fuzz pass |
| 87 | No invariant oracle | Policy-derived properties | Gap report | Create property | Backtest | Security | Property suite |
| 88 | Stateful gap | Seeded workflows | State-coverage metric | Extend harness | Rerun | QA | Workflow fuzz pass |
| 89 | Harness mismatch | Prod-like harness | Parity diff | Fix harness | Rerun | Platform | Parity check |
| 90 | Coverage myth | Quality gates | Assertion density | Block release | Improve tests | Eng mgmt | Invariant coverage gate |

## Category 13 — Supply Chain / CI-CD | 91-98
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 91 | CVE-only blind spot | SCA+malware+provenance | Suspicious pkg alert | Block pkg | Remove pkg | DevOps | Admission policy pass |
| 92 | Dependency confusion | Scoped/private registry | Shadow pkg alert | Quarantine | Rotate secrets | DevOps | Namespace tests |
| 93 | Typosquat/takeover | Pin/lock/trusted pubs | Maintainer change alert | Freeze deps | Rollback | DevOps | Lockfile gate |
| 94 | Transitive confusion | SBOM+graph review | Hidden dep alert | Block build | Rebuild | DevOps | SBOM diff gate |
| 95 | Build injection | Isolated reproducible builds | Build drift alert | Stop release | Rebuild clean | Platform | Provenance required |
| 96 | CI script compromise | Signed scripts/no blind curl|bash | Checksum mismatch | Disable script | DevOps | Signature verify |
| 97 | Pipeline poisoning | Protected workflows/least priv | CI config alerts | Revoke runner | Audit runs | DevOps | Workflow approval gate |
| 98 | No provenance | SLSA/signatures | Unsigned artifact alert | Block deploy | Re-sign/rebuild | Platform | Deploy verify gate |

## Category 14 — Secrets / Config / Cloud / Runtime | 99-106
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 99 | Secret miss/FP | Multi-engine scan | Leak alerts | Revoke secret | Rotate/clean | SecOps | Pre-commit+CI pass |
| 100 | Not rotated/remnants | Auto-rotation | Stale-secret age | Force rotate | Purge remnants | SecOps | Rotation SLA |
| 101 | Over-broad creds | Least privilege/JIT | Privilege-use alerts | Revoke access | Re-issue scoped | IAM | Access review |
| 102 | Config/app gap | CSPM + app tests | Mismatch alerts | Fix config/code | Retest | Cloud+App | Combined gate |
| 103 | Drift/exceptions | Continuous drift control | Baseline diff | Revert drift | Re-approve | Cloud owner | Exception expiry |
| 104 | Runtime partial | Runtime as layer only | Coverage map gap | Add controls | Reassess | Sec mgmt | No runtime-only signoff |
| 105 | Missing telemetry | Mandatory audit schema | Log gap alerts | Enable logs | Backfill | SRE | Audit completeness test |
| 106 | Alert fatigue | Risk scoring/dedup | MTTA/MTTR metrics | Tune rules | Runbook update | SOC | Alert quality SLA |

## Category 15 — Human / Process / Pentest / Bug Bounty | 107-113
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 107 | Time-boxed testing | Continuous program | Coverage gap | Schedule test | Backtest | Sec mgmt | Continuous cadence |
| 108 | Scope limits | Full-surface scope | Out-of-scope incident | Expand scope | Retest | Sec mgmt | Scope checklist |
| 109 | Noise/variance | Repro templates/SLA | Reopen rate | Triage fix | Reproduce | AppSec | Repro required |
| 110 | Fix delay | Severity SLAs | SLA breach | Contain | Patch | Eng mgmt | Containment SLA |
| 111 | No regression | Auto regression on fix | Reopen alert | Block closure | Add test | QA | Exact+alt retest |
| 112 | Forever exception | Owner+expiry | Expired exception | Escalate | Mitigate | Risk owner | Auto-expiry gate |
| 113 | Metric gaming | Evidence KPIs | KPI anomalies | Audit metrics | Reset KPI | Leadership | Proven-coverage KPI |

## Category 16 — AI-assisted Security / Agentic Automation | 114-120
| # | Issue | Prevent (Design/Eng) | Detect | Respond | Recover | Govern/Owner | Test Proof/Gate |
|---|---|---|---|---|---|---|---|
| 114 | Hallucination | Evidence-required findings | Unproven finding alert | Downgrade/reject | Re-run with proof | AI Sec | No PoC no severity |
| 115 | No exploit proof | Standard evidence schema | Missing-field alert | Block report | Collect evidence | AI Sec | Evidence completeness |
| 116 | Context miss | Code+spec+policy+runtime inputs | Context-gap log | Re-run with context | Update context | Platform | Context checklist |
| 117 | Prompt/tool injection | Data-only treatment+tool allowlist | Suspicious instruction alert | Stop agent | Sanitize scope | AI Sec | Sandbox policy test |
| 118 | Unsafe action | Read-only default/JIT perms | Privileged action log | Kill switch | Revoke tokens | SecOps | Human approval gate |
| 119 | Pattern bias | Invariant/logic generators | Missed-class review | Add corpus | Backtest | AI Sec | Adversarial corpus pass |
| 120 | False assurance | PASS/FAIL/UNKNOWN labels | UNKNOWN backlog | Block release | Complete proof | Sec mgmt | UNKNOWN blocks |

---

## Final total
- Categories: **16**
- Unique issues covered: **120** (all mapped)
- Controls per issue: **Prevent, Detect, Respond, Recover, Govern, Proof** (all parts)