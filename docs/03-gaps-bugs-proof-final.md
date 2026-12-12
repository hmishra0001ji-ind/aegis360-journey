# FINAL (Deduped) — Partially Applied Methods: Bugs / Loopholes / Vulnerabilities / Gaps
## Same problem repeat nahi kiya gaya. Evidence/public proof included.

**Scope:** Jo methods aaj bug/loophole discovery ya prevention ke liye partially use hote hain (SAST, DAST, WAF, fuzzing, SCA, CI/CD checks, API testing, AI review, bug bounty, runtime controls, etc.) unme kya kharabi/gap rehta hai.  
**Proof type:** Public research, OWASP/CISA guidance, PortSwigger research, HackerOne disclosures, vendor advisories/incident reports.

---

## TOTAL COUNT (Deduped)

- **Total categories:** 16
- **Total unique issues (deduped):** 120
- **Counting rule:** Har numbered item = 1 unique issue/gap. Similar wording repeats remove kiye gaye.

---

## 1) Static Analysis (SAST/CodeQL/Semgrep) — 10 issues
1. **Real vulnerabilities miss (false negatives).** Proof: Lipp et al. ISSTA 2022, 47–80% missed. https://dl.acm.org/doi/10.1145/3533767.3534380
2. **Vulnerable commits undetected.** Proof: Ami et al. 2024, 22% VCC undetected; one SAST detected 52% VCCs. https://arxiv.org/html/2407.12241v1
3. **Irrelevant warning noise (false positives).** Proof: Ami 2024, >=76% warnings irrelevant. https://arxiv.org/html/2407.12241v1
4. **Business-logic/authorization flow miss across functions/endpoints.** Proof: Lovable BOLA (alt path missing, SAST clean). https://www.cantina.security/blog/ai-generated-code-false-negatives
5. **Taint tracks data flow, not policy correctness.** Proof: Gecko Security Cal.com chain. https://www.gecko.security/blog/why-static-analysis-struggles-with-business-logic
6. **Rule brittleness/pattern drift.** Proof: CVE-2017-13083 missed by existing CodeQL queries (Ami 2024). https://arxiv.org/html/2407.12241v1
7. **Low combined detection coverage.** Proof: Semgrep* study, combined 38.8%. https://dl.acm.org/doi/fullHtml/10.1145/3661167.3661262
8. **Build/model blind spots** (reflection, generated code, DI, dynamic routes, multi-lang glue).
9. **Sanitizer/model errors** (safe/unsafe misclassification).
10. **“Clean scan = secure” false confidence / alert fatigue.** Proof: practitioner study. https://arxiv.org/html/2307.16325v3

## 2) DAST / Web Scanners / Crawlers — 8 issues
11. **Functional access control cannot be verified by generic scan.** Proof: OWASP Top 10 2017 A5. https://owasp.org/www-project-top-ten/2017/A5_2017-Broken_Access_Control
12. **IDOR/BOLA detection unreliable; custom setup needed.** Proof: CISA AA23-208a. https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-208a
13. **Ownership/context unknown; 200 OK leak looks normal.** Proof: Auth0/Cybret. https://www.cybret.ai/research/why-api-scanners-miss-bola-and-idor
14. **Single-session scans miss cross-user object access (needs 2 identities).** Proof: Stingrai. https://stingrai.io/blog/api-scanners-miss-bola-idor-authorization-testing
15. **Stateful multi-step workflows under-tested** (invite/share/revoke/export/approve).
16. **Modern app crawl gaps** (SPA/JS routes, GraphQL ops, hidden endpoints).
17. **Auth barriers block coverage** (MFA/OTP/CAPTCHA/CSRF/SSO/rate limits).
18. **Blind/OOB/business-rule oracle missing** (SSRF callbacks, logic decisions, risky actions avoided).

## 3) API / Schema / Contract Testing — 8 issues
19. **Schema-valid request can still be unauthorized.** Proof: OWASP API1 BOLA. https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization
20. **BOLA/BFLA/BOPLA class confusion.** Proof: OWASP API1/3/5. https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization
21. **Secondary identifier trust** (path ID checked, body/header tenant/account ID trusted). Proof: CrusaderProxy. https://crusaderproxy.com/research/en/posts/finding-idor-bola-with-shadow-replay
22. **Method/verb drift** (GET protected, PUT/PATCH/DELETE not). Proof: Pentest Machine. https://blog.pentestmachine.com/en/bola-idor-apis
23. **Version/shadow endpoint drift** (`/v1` old, internal/debug endpoints alive).
24. **Mass assignment / hidden writable properties.** (BOPLA)
25. **Nested object relation not validated** (child ID checked, parent-child binding not checked).
26. **Async/second-order leaks via export/PDF/email/webhook jobs.** Proof: CrusaderProxy. https://crusaderproxy.com/research/en/posts/finding-idor-bola-with-shadow-replay

## 4) GraphQL-specific Gaps — 7 issues
27. **Opaque global/node IDs decode/enumerate-able.** Proof: PlanckProof, GitLab #2528293, HackerOne #2633771. https://planckproof.ai/blog/graphql-bola-global-ids
28. **`node()`/resolver-level object auth missing.** Proof: DarkMoon. https://dark-moon.org/blog/graphql-penetration-testing-beyond-introspection
29. **Alias batching multiplies object reads/guesses in one request.** Proof: DarkMoon/Field Guides. https://dark-moon.org/blog/graphql-penetration-testing-beyond-introspection
30. **Array/batch operations bypass per-request limits.** Proof: DeDsecOps. https://dedsecops.com/blog/dast-graphql-introspection-batching-confirmation
31. **Root authorized but nested edge/node unauthorized.** Proof: OWASP GraphQL Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
32. **Schema/metadata overexposure leaks IDs/data for abuse.** Proof: Zot GHSA-6m3h-m7x6-8826. https://github.com/project-zot/zot/security/advisories/GHSA-6m3h-m7x6-8826
33. **Batched mutations bypass action-level controls.**

## 5) WAF / WAAP / CDN Rules — 10 issues
34. **Parser discrepancy bypass (WAF != app).** Proof: WAFFLED, 1207 bypasses across 5 WAFs. https://arxiv.org/html/2503.10846v4
35. **Protocol-level generic evasion.** Proof: WAFManis, 311 cases, all 14 tested WAFs affected. https://www.computer.org/csdl/proceedings-article/sp/2024/313000a129/1Ub23M2l5UA
36. **Origin directly reachable (WAF bypassed by network path).** Proof: Zafran BreakingWAF, 36K origins exposed. https://www.zafran.io/resources/breaking-waf
37. **WAF present but ineffective/misconfigured.** Proof: IONIX 2026, 29.4% origin bypass; 38% SQLi probe through blocking WAF. https://www.ionix.io/state-of-the-waf-report
38. **Normalization/encoding mismatch bypass.** Proof: Mandiant/Google `%50SEMHUB` case. https://cloud.google.com/blog/topics/threat-intelligence/shinyhunters-renewed-mass-exploitation-campaign-targeting-oracle-peoplesoft
39. **Managed ruleset grammar gaps.** Proof: HackerOne #3591725 AWS WAF SQLi mutation bypass. https://hackerone.com/reports/3591725
40. **Request smuggling/desync (CL/TE/H2/CRLF/chunk mismatch).** Proof: PortSwigger + Akamai CVE-2025-32094/54142/66373 + Cloudflare Pingora. https://portswigger.net/web-security/request-smuggling
41. **Inspection/size limit bypass or body not fully inspected.** Proof: MDSec case. https://www.mdsec.co.uk/2024/10/when-wafs-go-awry-common-detection-evasion-techniques-for-web-application-firewalls
42. **Header/IP trust mistakes** (spoofed XFF/Host/proxy headers).
43. **Virtual patch treated as root fix; rule loosened for false positives.**

## 6) Cache / CDN / Proxy State — 6 issues
44. **Web Cache Deception leaks private/dynamic data.** Proof: USENIX 2020; Shopify #1271944. https://www.usenix.org/system/files/sec20-mirheidari.pdf
45. **Large-scale WCD impact.** Proof: APNIC/USENIX follow-on, 1188/10k impacted. https://blog.apnic.net/2022/01/14/web-cache-deception-escalates
46. **Web Cache Poisoning via unkeyed inputs/headers.** Proof: HCache ACM CCS 2024, 1000+ websites/172 domains. https://dl.acm.org/doi/10.1145/3658644.3690361
47. **Cache key missing tenant/user/auth dimension** (cross-user/tenant leak).
48. **Error/404/redirect responses cached incorrectly.**
49. **Normalization mismatch between cache and origin** (path/query/extension).

## 7) Race Conditions / Concurrency / TOCTOU — 6 issues
50. **Limit-overrun / duplicate redemption (check-then-act not atomic).** Proof: PortSwigger single-packet attack. https://portswigger.net/research/smashing-the-state-machine
51. **Premium/benefit days multiplied by race.** Proof: HackerOne Badoo #1037430. https://hackerone.com/reports/1037430
52. **Object creation/invite limit bypass by parallel requests.** Proof: Dust #3104355, Omise #1285538. https://hackerone.com/reports/3104355
53. **Financial discount/fee abuse by parallel redemption.** Proof: Stripe case. https://www.hackerone.com/blog/how-business-logic-vulnerability-led-unlimited-discount-redemption
54. **Workflow TOCTOU** (approve/transfer/refund/invite state changes).
55. **Scanners miss because tests are sequential and no invariant oracle exists.**

## 8) Auth / Session / OAuth / JWT / SSO — 8 issues
56. **JWT validation flaws** (`alg` confusion, weak key, missing `aud/iss/exp/nbf` checks).
57. **JWT key-selection abuse** (`kid`/header trust issues).
58. **OAuth redirect/state/nonce weaknesses** (CSRF/login CSRF/code leak).
59. **Account linking without verified identity.**
60. **Session fixation / missing session rotation after login.**
61. **Logout/token revocation incomplete** (old token/session still valid).
62. **MFA bypass via alternate recovery/API/mobile flow.**
63. **Password reset token reuse/long TTL/predictability.**

## 9) Access Control Lifecycle / Object State — 7 issues
64. **Soft-deleted/archived object still accessible.**
65. **Revoked share/link/token still works** (cache/token invalidation gap).
66. **Old revision/export/backup artifact remains accessible.**
67. **Ownership transfer leaves stale permissions.**
68. **Disabled/removed user session or cached permission remains active.**
69. **Primary path fixed but alternate path still vulnerable.** Proof: Lovable BOLA pattern. https://www.cantina.security/blog/ai-generated-code-false-negatives
70. **Read-only state bypassed by direct API action.**

## 10) Business Logic / Workflow Abuse — 7 issues
71. **Step skipping** (payment/KYC/approval bypass).
72. **Negative/overflow/rounding value abuse** (price/qty/refund).
73. **Coupon/voucher stacking/reuse/expiry bypass.**
74. **Refund abuse** (refund + retain access/item).
75. **Quota/plan/feature-flag bypass via direct API.**
76. **Trial/credit/reset loop abuse.**
77. **State machine assumptions not enforced server-side.**

## 11) Input/Parser/Execution Vuln Classes (often partially covered) — 8 issues
78. **Injection variants missed in context** (SQL/NoSQL/ORM fragments).
79. **SSTI / template expression injection.**
80. **Command injection via wrappers/tools/converters.**
81. **XXE/deserialization in parsers.**
82. **SSRF with redirect/DNS rebinding/IP obfuscation/metadata access.**
83. **File upload polyglot/content-type confusion.**
84. **Archive/path handling bugs** (zip slip, traversal, filename tricks).
85. **Client-side DOM sink bugs** (DOM XSS/postMessage/CSP gaps) missed by server-only scans.

## 12) Fuzzing Limitations — 5 issues
86. **Crash-only oracle misses logic/auth/data leaks.**
87. **No business invariant oracle.**
88. **Stateful/auth/session flows hard to fuzz.**
89. **Harness/environment mismatch gives fake coverage.**
90. **Coverage != correctness/exploitability.**

## 13) Supply Chain / Dependencies / Build / CI-CD — 8 issues
91. **Known-CVE-only SCA blind spot (zero-day/malicious package).**
92. **Dependency confusion/private package hijack.** Proof: Alex Birsan (35+ orgs incl. Apple/Microsoft/PayPal). https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610
93. **Typosquatting/maintainer takeover/malicious update.**
94. **Transitive dependency + reachability confusion.**
95. **Build-time injection with clean source repo.** Proof: SolarWinds SUNSPOT. https://www.solarwinds.com/blog/an-investigative-update-of-the-cyberattack
96. **CI script/uploader compromise exfiltrates secrets.** Proof: Codecov. https://about.codecov.io/apr-2021-post-mortem
97. **Poisoned pipeline execution / overprivileged CI tokens / mutable actions.**
98. **Missing provenance/attestation/signature verification of artifacts.**

## 14) Secrets / Config / Cloud / Runtime Controls — 8 issues
99. **Secrets scanner misses custom/encoded/split secrets; false positives.**
100. **Leaked secret found but not rotated/revoked; history/log remnants remain.**
101. **Over-broad token scope / long-lived credentials.**
102. **IaC/CSPM catches config rules but misses app intent and exploit paths.**
103. **Cloud drift/exceptions create invisible exposure.**
104. **WAF/RASP/SIEM are detective/partial controls, not root-cause proof.**
105. **Missing telemetry/logs cause blind detection.**
106. **Alert fatigue hides real attack signal.**

## 15) Human/Process / Bug Bounty / Pentest — 7 issues
107. **Time-boxed coverage; not continuous.**
108. **Scope limits exclude real attack surfaces.**
109. **Researcher/triage variability and duplicates/noise.**
110. **Disclosure-to-fix delay.** Proof: Lovable 48-day window. https://www.cantina.security/blog/ai-generated-code-false-negatives
111. **Fix without regression test for alternate paths.**
112. **Risk accepted without owner/expiry/retest.**
113. **Metrics gamed (ticket closed, root cause open).**

## 16) AI-assisted Security / Agentic Automation — 7 issues
114. **Hallucinated findings without reproducible PoC.**
115. **No evidence-grade proof of exploit/ownership.**
116. **Context boundary miss across services/policies/docs.**
117. **Prompt/tool injection when agent reads hostile content.**
118. **Unsafe autonomous actions in prod/test data.**
119. **Pattern bias: common vulns over novel business logic.**
120. **Fast false assurance (automation speed mistaken for security).**

---

## Final One-Line Conclusion
Partially applied methods **useful** hain, par **sufficient proof of security** nahi. Sabse bada gap: **intent-aware + stateful + cross-layer + evidence-backed** verification; sabse bada risk: **false assurance**.