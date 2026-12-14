# Case Study 04: Tracking a Suspected Romance Scam Across Two Anchors Without Custodial Control

> **TL;DR:** An alleged romance scam reached us through an Argentine anchor, leading to wallet identification and handoff to an independent African anchor. Because our app is non-custodial, we could investigate and share intel—but couldn't freeze funds or block wallets on our own.

| Field | Details |
| :--- | :--- |
| **Domain** | Fintech Operations / Fraud Response / Third-Party Risk |
| **Environment** | Non-custodial financial app on Stellar + independent regional anchors |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Generalized details; no customer-identifying data or partner secrets included |

---

## 1. What Happened

A user complaint of an alleged social engineering scam—specifically a romance scam involving someone impersonating a European pro-sports figure—came into our team via an Argentine anchor.

Untangling it meant coordinating across three sides: the Argentine anchor, our internal ops team, and an independent African anchor. Our goal was to review what happened, pinpoint wallets tied to the alleged scam, and pass relevant findings to the parties who could actually look into account or transaction action.

The catch was baked into the setup: we could help trace information and coordinate across teams, but we had no direct power to freeze money, reverse transfers, or block wallets unilaterally.

## 2. How I Looked at It

With a suspected scam touching multiple organizations, the real work was connecting the dots cleanly without overstating what our app could do.

I focused on four practical pieces:
* **Reviewing the complaint:** Reading through what the Argentine anchor shared to understand the story and support our internal check.
* **Coordinating internally:** Keeping internal follow-ups and information sharing moving so nothing got lost.
* **Pinpointing wallets:** Working across the available info to identify wallets connected to the alleged scammer.
* **Sharing with the other anchor:** Passing the relevant wallet details to the African anchor so it could review possible steps under its own rules.

Finding a wallet on-chain or in shared notes is a big investigative step—not the same thing as having the authority to stop or claw back funds.

## 3. What I Found

* **No direct freeze or clawback:** Our team could spot and share relevant wallet details, but couldn't independently freeze funds or reverse transactions.
* **Third parties hold the levers:** KYC, customer relationships, and account-level decisions sat with independent anchors.
* **Cross-team coordination mattered:** Identifying and reporting relevant wallets depended on cooperation between our internal team and the anchors involved.

In a non-custodial setup, fraud response isn't just about digging into transactions—it's about how authority is split across separate companies.

## 4. Why This Kept Happening (Root Cause)

This wasn't a bug in payment processing; it was suspected social engineering playing out across independent organizations with different powers.

**Core constraint:** Our non-custodial architecture and reliance on independent anchors shaped what we could actually do once fraud was reported.

Four things added friction:
1. **No direct intervention power:** No technical or contractual authority to freeze balances or reverse movements on our own.
2. **Split ownership:** Anchors owned KYC and customer/account decisions, while our app had limited reach over those actions.
3. **Multi-party coordination:** Getting the full picture required alignment across separate organizations.
4. **Funds outside our reach:** Money could keep moving or sit outside our direct control while everyone reviewed the case.

Even when you find the right wallets, that leaves real **residual risk** on the table.

## 5. Control Gaps & Friction Points

| Area | What Worked | Where It Hit a Wall |
| :--- | :--- | :--- |
| **Review & Intel** | Could review anchor reports and help identify linked wallets | Couldn't unilaterally freeze funds, reverse transfers, or block wallets |
| **Cross-Anchor Handoff** | Could share relevant wallet findings with the African anchor | Final account or transaction decisions belonged to independent anchors |
| **Playbook & Speed** | Teams could coordinate case-by-case | Original case didn't show formal response-time commitments or a standard cross-org escalation SOP |

Spotting a risk and reporting it isn't the same as eliminating it—the gap between *knowing* and *being able to act* stays visible.

## 6. How I Would Fix It

* **Set clear escalation lanes:** Define named contacts and clear escalation paths with anchors for suspected fraud.
* **Agree on response expectations:** Where contractually and operationally realistic, set target response times and urgency tiers for fraud reports.
* **Standardize case logs:** Keep consistent notes on the complaint, transaction details, identified wallets, outreach, and anchor replies.
* **Map out a RACI:** Spell out who is Responsible, Accountable, Consulted, and Informed at each step so nobody guesses.
* **Explore detective signals:** Look into whether pattern alerts, wallet clustering, or high-risk destination checks could flag suspicious activity earlier.
* **Document residual risk:** Explicitly record non-custodial limits as residual risks in governance rather than treating them as "solved."

*(These are ideas from analyzing the case, not claims that every control was already live.)*

## 7. Practical Workflow for Suspected Fraud Handoffs

1. **Log the report:** Take in the complaint through the anchor and record what's known so far.
2. **Do the internal check:** Review the details and identify transactions or wallets potentially tied to the scam.
3. **Align on roles:** Bring in the right internal folks and anchors to see what data exists and who can act.
4. **Escalate to the right anchor:** Share relevant findings with the anchor positioned to review the accounts or flows.
5. **Follow up:** Track replies and any steps the third party takes.
6. **Close and record:** Document the outcome, what limits applied, and any lingering risk.

Always keep a clear line between what *we* can do directly and what requires an independent anchor's call.

## 8. Metrics to Track If It's Working

To see how smoothly cross-org fraud handling runs over time, I would watch:
* **Suspected fraud volume:** How many cases come in.
* **Time to internal triage:** From initial report to initial internal review.
* **Time to anchor handoff:** From internal review to escalating relevant info to the partner.
* **Anchor reply time:** How long third parties take to respond.
* **Documented closure rate:** % of cases closed with clear notes and outcomes.
* **No-lever cases:** How often we find actionable intel but can't directly affect the outcome.
* **Repeat patterns/wallets:** Reappearance of similar schemes or flagged wallets.

## 9. Business Impact

Suspected fraud in a non-custodial app tests both operational discipline and trust. Even when you investigate well, not being able to freeze money or lock accounts directly can limit what gets recovered for an affected user.

When coordination is slow, roles are fuzzy, or context gets lost between partners, everyone feels it—users, support, and the brand's reputation. Non-custodial doesn't mean zero fraud risk; it means managing risk through clear partnerships, sharp documentation, and honest expectations.

## 10. Bottom Line

In non-custodial payments, fighting fraud across borders and partners is a team sport with uneven authority. Finding a suspicious wallet and sharing it is essential—but it doesn't guarantee funds will be stopped or returned. Lock in clear roles, clean handoffs, and documented residual risks *before* an urgent scam hits your inbox, not while you're already in the middle of it.

---

*Note: This case study reflects operational experience and retrospective analysis, not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*

