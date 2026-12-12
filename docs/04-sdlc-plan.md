# Aegis-360 — Detailed SDLC Plan (Structured)
## Goal: Partial tools ke + points use karke, unke gaps fix karke, evidence-proven security software banana

---

## 0) Product Summary
- **Product:** Aegis-360 Platform
- **Problem:** Existing tools (SAST/DAST/WAF/SCA etc.) useful hain par partial; false confidence aur logic gaps rehte hain.
- **Solution:** Signal collect karo, intent/invariants se verify karo, evidence gate se pass/block karo, fix + regression auto karo.
- **Core rule:** `PASS / FAIL / UNKNOWN` — **UNKNOWN = BLOCK**.

---

## 1) SDLC Model
**Model:** Agile + Secure SDLC (DevSecOps)  
**Cadence:** 2-week sprints, MVP in 4 sprints (8 weeks)  
**Tracks:** Product/Design, Backend, Test Engine, Frontend, DevOps/Security

### SDLC Phases
1. Requirements & Discovery
2. System Design
3. Implementation (Sprint-wise)
4. Testing & Verification
5. Deployment
6. Monitoring & Improvement

---

## 2) Phase 1 — Requirements & Discovery (Week 1)

### Objectives
- Problem scope lock karna
- MVP critical flows choose karna
- Success metrics define karna

### Activities
- Stakeholder goals confirm (Security/Dev/QA/DevOps)
- Target app select (pilot)
- 3 critical flows select:
  - F1: Login/Auth session
  - F2: File share/access/revoke (BOLA/cache lifecycle)
  - F3: Redeem/invite/quota action (race/idempotency)
- Existing tools inventory: SAST, DAST, CI, API spec, logs
- Define invariants for each flow

### Deliverables
- PRD (Product Requirements Document)
- MVP scope document
- Invariant registry v1 (role × action × object × condition)
- Risk register

### Exit Criteria
- MVP scope signed off
- 3 flows + owners + success metrics finalized

---

## 3) Phase 2 — System Design (Week 2)

### Objectives
- Architecture, data model, API contracts, test strategy finalize

### Activities
- HLD (High Level Design): modules, integrations, data flow
- LLD (Low Level Design): DB schema, service interfaces, worker jobs
- Threat model (for platform itself)
- Evidence schema design
- CI/CD gate design
- UI wireframes (dashboard, finding detail, evidence view)

### Architecture (HLD)
```text
[Connectors] -> [Normalizer] -> [Asset/Intent DB]
                                  |
                                  v
                           [Test Orchestrator]
                          /      |       \
                [AuthZ Tests] [Race/Logic] [Cache/Parser/GraphQL]
                                  |
                                  v
                           [Evidence Store]
                                  |
                          [Decision/Gate API]
                           /               \
                    [Dashboard/Tickets]   [CI/CD Gate]
```

### Data Model (MVP)
- `projects` (id, name, repo_url, owner)
- `assets` (id, project_id, type, endpoint, method, service)
- `identities` (id, project_id, role, label, auth_ref)
- `invariants` (id, project_id, flow, rule, severity, expected)
- `test_runs` (id, project_id, version, status, started_at, ended_at)
- `findings` (id, run_id, invariant_id, type, severity, status, summary)
- `evidence` (id, finding_id, kind, request, response, actor, object_owner, logs_ref)
- `regressions` (id, finding_id, test_name, enabled)

### Deliverables
- HLD + LLD
- DB schema/migrations
- API contract (OpenAPI)
- Test plan
- Definition of Done (DoD)

### Exit Criteria
- Design review approved
- Schema + API contract frozen for MVP

---

## 4) Phase 3 — Implementation (Week 3-8, 4 Sprints)

## Sprint 1 (Week 3-4): Foundation
### Goal
Project skeleton + DB + evidence gate working

### Backlog
- Repo setup, lint, format, CI
- FastAPI service skeleton
- Postgres models/migrations
- Create project/assets/identities/invariants APIs
- Evidence gate service (`PASS/FAIL/UNKNOWN`)
- Basic dashboard shell

### Deliverable
- Running API + DB
- Gate decision endpoint works

### Demo
- UNKNOWN blocks, PASS allows

## Sprint 2 (Week 5-6): Verification Engine MVP
### Goal
Run real tests for 3 flows

### Backlog
- Connector: import OpenAPI/spec endpoints
- AuthZ test runner (User A/User B/Admin)
- Race/idempotency test runner
- Cache-safety check (no-store/private)
- Evidence capture/store
- Findings API + UI list

### Deliverable
- Test runs produce findings + evidence

### Demo
- BOLA blocked/found with evidence
- Race double-action detected
- Private response cache misconfig detected

## Sprint 3 (Week 7): Fix + Regression + CI Gate
### Goal
Close the loop

### Backlog
- Root-cause/fix suggestion fields
- Retest flow (exact + alternate path)
- Auto regression test record creation
- CI/CD gate endpoint (`/gate?version=...`)
- GitHub/Jira ticket payload (MVP)

### Deliverable
- Bug lifecycle end-to-end

### Demo
- Fail -> fix -> retest -> regression saved -> gate pass

## Sprint 4 (Week 8): Hardening + Pilot
### Goal
Pilot-ready MVP

### Backlog
- Audit logs
- RBAC for platform users
- Dockerized deployment
- Pilot run on selected app
- Before/after report

### Deliverable
- Pilot-ready Aegis-360 MVP

### Demo
- Pilot findings report + gate decisions

---

## 5) Phase 4 — Testing & Verification (Continuous, formalized Week 8)

### Test Levels
- **Unit tests:** gate logic, policy evaluation, parsers
- **Integration tests:** API + DB + worker
- **E2E tests:** run -> finding -> evidence -> gate
- **Security tests:** authZ for platform, secrets, dependency scan
- **Pilot validation:** real target app flows

### Quality Gates
- Unit test pass >= 90% critical modules
- No critical security issue in platform itself
- Evidence required for all findings
- UNKNOWN blocks release

### DoD (Definition of Done)
A story is done only when:
- Code merged + reviewed
- Tests added/passing
- Logs/metrics added
- Docs updated
- Evidence/gate behavior verified

---

## 6) Phase 5 — Deployment (Week 8+)

### Environments
- Dev (local/docker)
- Staging (pilot)
- Prod (internal/team)

### Deployment Steps
- Docker compose up (api, worker, db, ui)
- Run migrations
- Configure connectors/secrets
- Create pilot project
- Run baseline scan/test

### Rollback
- DB migration rollback plan
- Previous image rollback
- Disable gate enforcement (manual emergency only, with approval + expiry)

---

## 7) Phase 6 — Monitoring & Improvement (Post-MVP)

### Metrics
- Confirmed bugs found
- UNKNOWN gaps surfaced
- False positive rate
- Mean time to reproduce/fix
- Regression reopen rate
- Gate block/pass count

### Continuous Improvement
- New finding -> new invariant/test
- New endpoint -> auto test requirement
- Quarterly rule/corpus review

---

## 8) Team & Roles (minimum)
- **Product Owner:** scope, priorities
- **Security Engineer:** invariants, threat model, test rules
- **Backend Engineer:** APIs, DB, orchestrator
- **QA/Automation:** test harness, evidence validation
- **DevOps:** CI/CD, deployment, secrets
- **Frontend Engineer:** dashboard

(1-2 people me roles combine ho sakte hain for MVP.)

---

## 9) MVP Backlog (Priority)

### P0 (Must)
- Project/invariant CRUD
- Test run orchestration
- Evidence store
- Gate decision (UNKNOWN=BLOCK)
- AuthZ + race/idempotency tests
- Findings dashboard

### P1 (Should)
- Cache safety check
- CI gate endpoint
- Regression record
- Ticket export

### P2 (Later)
- GraphQL deep tests
- Parser/desync suite
- Runtime anomaly detection
- AI assistant

---

## 10) Risks & Mitigation
| Risk | Impact | Mitigation |
|---|---|---|
| No test environment | Can’t verify | Staging sandbox + safe test data |
| False positives | Trust loss | Evidence required, reproducible PoC |
| Connector complexity | Slow MVP | Start with 1-2 connectors |
| Over-scope | Delay | 3 flows only in MVP |
| Platform self-security | Risk | RBAC, audit logs, secret scanning, least privilege |

---

## 11) Immediate Next Action (Start Build)
1. Create repo `aegis360-mvp`
2. Scaffold FastAPI + Postgres + Docker
3. Implement `projects/invariants/runs/findings/evidence` APIs
4. Implement Gate service
5. Add first test runner: BOLA check
6. Add demo UI table

**Build starts at Sprint 1, Day 1.**