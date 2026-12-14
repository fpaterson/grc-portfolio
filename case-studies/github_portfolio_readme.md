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

| # | Case Study | Focus Area | Core Takeaway |
| :- | :--- | :--- | :--- |
| **01** | [When Business Money Lands in a Personal Account](case-studies/01-kyb-payer-mismatch/case.md) | KYB / Onboarding Risk | Catching corporate senders *after* a deposit creates avoidable friction; move the check into onboarding. |
| **02** | [Deposits from Third-Party Bank Accounts](case-studies/02-deposits-third-party-accounts/case.md) | Third-Party Risk / Fiat Rails | When an external anchor holds the refund levers, speed comes from clean evidence packets and tracked SLAs. |
| **03** | [Stopping Account Takeovers Without Direct ID Checks](case-studies/03-ato-recovery-email-validation/case.md) | Account Security / Compensating Controls | Requiring recovery-email confirmation adds friction against takeovers, but needs a fallback for locked-out users. |
| **04** | [Tracking a Suspected Scam Across Two Anchors](case-studies/04-fraud-stellar-nocustodial/case.md) | Fraud Response / Non-Custodial Ops | Finding suspicious wallets is only half the battle when third parties control account freezes. |
| **05** | ["Give Me Their Info" — Privacy Under Pressure](case-studies/05-incorrect-transfer-data-privacy/case.md) | Data Privacy / Support Boundaries | A sender's urgency to recover mistyped funds never justifies exposing another user's private info. |
| **06** | [Stuck KYC Checks & Partner Bottlenecks](case-studies/06-kyc-delays-third-party-escalation/case.md) | Compliance Ops / Vendor Management | Outsourcing KYC doesn't outsource your responsibility to track escalations and minimize shared data. |
| **07** | ["The App Sent My Crypto to the Wrong Address"](case-studies/07-misdirected-transfer-rca/case.md) | Incident RCA / Product UX | Separating hard transaction evidence from assumptions stops teams from chasing ghosts over a UX mix-up. |
| **08** | ["Something's Wrong" — When a 403 Looks Like a Sanctions Block](case-studies/08-sanctions-geoblocking-error-handling/case.md) | Sanctions Risk / Error Handling | An `HTTP 403` proves a rejected request, not automatically a sanctions hit—and inherited vendor rules aren't a full compliance program. |
| **09** | [USDC Withdrawn on an Unsupported Network](case-studies/09-cross-chain-unsupported-network/case.md) | Cross-Chain Ops / Incident Handling | Source-chain confirmation isn't end-to-end completion; warnings alone don't replace network validation. |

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




