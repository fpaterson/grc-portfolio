# Fintech Operations, Risk & GRC Case Studies

Welcome to my operational risk and compliance portfolio. 

This repository is a collection of **nine anonymized case studies** based on real, recurring patterns in non-custodial fintech and cross-border payments. Instead of reading like a dry policy manual, each case breaks down what actually goes wrong when money, users, blockchain rails, and regulated third parties (*anchors*) collide—and how to build practical controls without breaking the user experience.

---

## Why I Put This Together

In fintech and crypto operations, risk rarely shows up as a neat textbook scenario. It usually starts as a messy support ticket: a deposit arriving from a company bank account onto a personal profile, a transfer sent to the wrong network, or a user locked out of an old recovery email.

Across these cases, my focus is on:
* **Separating facts from assumptions:** A mismatched name, a refused check, or an `HTTP 403` is a signal to look closer—not automatic proof of fraud or sanctions evasion.
* **Timing of controls:** Catching friction *before* money moves is always cheaper and cleaner than untangling stuck funds after the fact.
* **Third-party boundaries:** Knowing where a non-custodial app's authority ends, where a regulated partner's (*anchor's*) begins, and how to manage the handoff cleanly.
* **Actionable fixes:** Pairing root-cause analysis with realistic workflows, support guardrails, and metrics to track whether changes actually work.

---

## Case Studies Index

| # | Case Study | Core Themes | What It Covers |
| :--- | :--- | :--- | :--- |
| **01** | [When Business Money Lands in a Personal Account](./01-kyb-payer-mismatch/case.md) | KYB/KYC Mismatch, Onboarding Controls, Partner Escalation | Handling users with individual KYC profiles who fund transactions from LLC or corporate bank accounts. |
| **02** | [Deposits from Third-Party Bank Accounts](./02-deposits-third-party-accounts/case.md) | Third-Party Risk, Evidence Collection, SLA Management | Navigating deposits sent from someone else's bank account when the regulated anchor holds the final decision. |
| **03** | [Trying to Stop Account Takeovers Without Direct ID Checks](./03-ato-recovery-email-validation/case.md) | Account Security, Compensating Controls, User Friction | Using recovery-email validation to protect primary email changes in a remote support model—and handling legitimate lockouts. |
| **04** | [Tracking a Suspected Romance Scam Across Two Anchors](./04-fraud-stellar-nocustodial/case.md) | Fraud Response, Cross-Org Coordination, Residual Risk | Investigating social engineering across regional anchors on Stellar when the app cannot directly freeze funds. |
| **05** | ["Give Me Their Info So I Can Get My Money Back"](./05-incorrect-transfer-data-privacy/case.md) | Data Privacy, Customer Pressure, Controlled Outreach | Holding the line on user confidentiality after a mistyped transfer while offering policy-approved relay help. |
| **06** | [Stuck KYC Checks: When Onboarding Depends on a Third Party](./06-kyc-delays-third-party-escalation/case.md) | Vendor Management, Data Minimization, Ticket Traceability | Fixing fragmented email/chat escalations and tracking partner bottlenecks without over-sharing personal data. |
| **07** | ["The App Sent My Crypto to the Wrong Address"](./07-misdirected-transfer-rca/case.md) | Root Cause Analysis, Product UX, Incident Triage | Tracing a suspected bug or hack back to a *Send by Link* vs. external withdrawal mix-up in a memo field. |
| **08** | ["Something's Wrong" During Sign-Up](./08-sanctions-geoblocking-error-handling/case.md) | Sanctions Risk, Inherited Controls, Error Handling | Unpacking an `HTTP 403` from an infrastructure provider without confusing generic tech errors with confirmed sanctions blocks. |
| **09** | [USDC Withdrawn on Base When the Destination Didn't Support It](./09-cross-chain-unsupported-network/case.md) | Cross-Chain Ops, Status Visibility, Recovery Boundaries | Analyzing a network mismatch where source-chain confirmation masked an unsupported destination network. |

---

## How Each Case Is Structured

Every case study follows a consistent, easy-to-scan format:
1. **TL;DR & Context Table** — A 10-second summary of the environment, problem, and takeaway.
2. **What Happened & How I Looked at It** — The operational situation and the investigative questions used to frame it.
3. **What I Found & Root Cause** — Separating immediate triggers from underlying process or UX gaps.
4. **Control Gaps & How I Would Fix It** — Practical recommendations across product, support, compliance, and partner governance.
5. **Workflow, Metrics & Bottom Line** — Step-by-step handling, KPIs to measure improvement, and business impact.

---

## Disclaimer & Confidentiality

All case studies in this repository are **composite or anonymized scenarios** drawn from operational patterns and retrospective analysis. No customer-identifying information, wallet addresses, transaction hashes, internal reference IDs, or proprietary partner configurations are included. Recommendations reflect analytical proposals rather than formal audit findings or claims of production implementation.