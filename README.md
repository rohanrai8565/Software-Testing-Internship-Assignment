# CampusPe – Software Testing Internship Assignment

**Candidate:** <your name> | **Email:** <your email> | **Date:** 2 December 2026
**Environment tested:** https://preprod-5927.campuspe.com/ (pre-production only)

> All testing was done with authorized accounts and synthetic data. No destructive testing, intrusive scans, load testing or real job applications were performed.

---

## 1. Repository structure

```
campuspe-qa-project/
├── README.md                                   <- this file
├── CampusPe_Test_Cases_and_Bug_Report.xlsx     <- test cases + results, bug report, API report, automation results, summary
├── docs/
│   ├── 01_test_plan.md                         <- test plan
│   ├── 05_ui_ux_findings.md                    <- UI/UX, accessibility, compatibility findings
│   ├── 06_qa_summary.md                        <- final QA summary
│   └── 07_interview_prep.md
├── automation/                                 <- Playwright (TypeScript) scripts
│   ├── playwright.config.ts
│   ├── package.json
│   ├── .env.example
│   └── tests/ (01_smoke … 06_security_basic, helpers/)
├── api/
│   ├── CampusPe_API.postman_collection.json    <- Postman collection
│   └── README.md
└── evidence/                                   <- screenshots, videos, HTML reports
```

## 2. Submission checklist (mapped to the assignment)

| Requirement | Where |
|---|---|
| Test plan | `docs/01_test_plan.md` |
| Test cases and execution results | Excel → `Test Cases` sheet |
| Bug report with evidence | Excel → `Bug Report` sheet + `evidence/` |
| Automation scripts (≥5 scenarios) + setup + results | `automation/` (16 checks), Excel → `Automation_Results` |
| API report / Postman collection | `api/`, Excel → `API_Report` |
| UI/UX findings | `docs/05_ui_ux_findings.md` |
| Final QA summary | `docs/06_qa_summary.md` |

## 3. Test approach (summary)

Risk-based testing: authentication/session and access control first, then core flows (profile, search, jobs, AI recommendations), then UI/UX, accessibility, compatibility and light performance.
Test types: smoke, functional, integration, exploratory, regression, usability, API, automation, basic non-destructive security.
Techniques: equivalence partitioning, boundary-value analysis, state transition, error guessing.
Full details: `docs/01_test_plan.md`.

## 4. Results snapshot

> Fill from the Excel `Summary` sheet after execution.

| Metric | Value |
|---|---|
| Test cases designed | |
| Passed / Failed / Blocked | |
| Defects (S1 / S2 / S3 / S4) | |
| Automated checks (pass / fail) | |
| API requests (pass / fail) | |

**Top issues:** <list bug IDs with one-line impact>
**Blocked items and reasons:** <e.g. role X – no authorized account>

## 5. Automation – setup and execution

Prerequisites: Node.js 18+ and Git.

```bash
cd automation
npm install
npx playwright install --with-deps
cp .env.example .env        # add authorized credentials; confirm LOGIN_PATH / PROTECTED_PATH
```

Run:

```bash
npx playwright test                         # all browsers (chromium, firefox, webkit, mobile-chrome)
npx playwright test --project=chromium      # single browser
npx playwright test --grep @smoke           # smoke only
npx playwright test --headed --project=chromium
npx playwright show-report                  # open HTML report
```

Automated scenarios: landing/smoke, broken-link check, invalid login, empty form, malformed email, password masking, valid login, session persistence, logout, guest access control, responsive overflow (5 viewports), axe accessibility scan, keyboard operability, security headers, special-character handling, cookie flags.
Tests that need credentials are skipped when `.env` has none (reported as Blocked).

## 6. API testing – setup and execution

1. Import `api/CampusPe_API.postman_collection.json` into Postman.
2. Set collection variables (`email`, `password`, and real endpoint paths found via browser DevTools → Network).
3. Run with the Collection Runner, or:

```bash
npm i -g newman newman-reporter-htmlextra
newman run api/CampusPe_API.postman_collection.json \
  --reporters cli,htmlextra --reporter-htmlextra-export evidence/api-report.html
```

Coverage: status codes, input validation, auth (none / invalid / valid token), authorization (IDOR, admin-as-student), pagination boundaries, error handling, response time, security headers.

## 7. Limitations

- Time-boxed to one day.
- Roles, features or devices without authorized access are marked **Blocked** with reasons.
- Browser and device coverage is limited to what was actually used (see UI/UX findings).
- Automation selectors and API paths were adapted from observation of the app; they may need updating if the UI changes.

## 8. Safety and ethics

Pre-production only, synthetic data, authorized accounts, single-worker automation, no scanning or load, no real applications submitted. `.env` and credentials are never committed.

## 9. AI tool usage

AI tools were used to help draft templates and scripts. I reviewed, executed and can explain every artifact in the technical interview.
