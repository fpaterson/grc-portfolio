# Case Study 02: Deposits from Third-Party Bank Accounts (And When You Don't Control the Outcome)

> **TL;DR:** Users funded their accounts from bank accounts belonging to someone else. Because we relied on regulated third-party providers (*anchors*) for fiat rails, our team couldn't just hit "refund" or reassign the money—we had to collect proof, escalate, and manage customer frustration while waiting on the partner's call.

| Field | Details |
| :--- | :--- |
| **Domain** | Fintech Operations / Third-Party Risk / Compliance Ops |
| **Environment** | Non-custodial payments app on Stellar + regulated fiat partners (*anchors*) |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Fully anonymized; no customer-identifying data included |

---

## 1. What Happened

Our non-custodial payments app ran on the Stellar network and used regulated third-party providers (*anchors*) to let users move money in and out of fiat.

A recurring headache was deposits coming from bank accounts that didn't belong to the registered app user—for example, a friend, relative, or third party sending the bank transfer on their behalf.

That immediately created a compliance and operational problem: the person who initiated the bank payment wasn't the customer we had on file. Even worse, our support team couldn't unilaterally decide whether to return or credit the money. Only the anchor had the authority—and the banking rails—to review the deposit and decide what happened next under its own rules.

## 2. How I Looked at It

Whenever a third-party deposit was flagged or reported by a user, my job was to gather clean evidence and hand the anchor everything it needed to make a call.

I worked through five practical questions:
* Did the money actually come from someone else's bank account, rather than the registered user's?
* Could the user give us clear proof of the transfer?
* Could we identify who actually sent the money from the documents provided?
* What resolution paths did that specific anchor allow?
* What could our team say or do without overstepping our operational authority?

**One key principle:** A deposit from a third party isn't automatic proof of fraud or money laundering—it's a discrepancy that needs clarification and documented review.

## 3. What I Found

* Bank transfers regularly arrived from accounts that didn't match the registered app user.
* Our app depended completely on the anchor to review the funds and decide their fate.
* Support had to chase the user for proof of payment (like a transfer receipt or relevant bank statement snippet) before escalating.
* Depending on the anchor's policy, the outcome was usually either returning the funds to the sending account (sometimes minus processing fees) or asking the actual sender to open their own account on the app.
* We had zero ability to force an anchor to pick one outcome over another.

## 4. Why This Kept Happening (Root Cause)

The surface issue was a name mismatch between the app user and the bank sender. The deeper problem was **structural dependency**: our team owned the customer relationship, while an external partner owned the fiat rails and the final decision.

Four things fueled the friction:
1. **Open-ended deposit instructions:** Nothing stopped users from having someone else send a bank transfer to fund their account.
2. **Limited visibility:** Because fiat movement happened on the anchor's side, our internal view of the payment flow was partial.
3. **Partner bottlenecks:** Resolution speed depended entirely on each anchor's internal queue and compliance rules.
4. **No unilateral fix:** We could investigate and document the case, but we couldn't freeze, reroute, or refund the money ourselves.

## 5. Control Gaps & Friction Points

| Area | Current Limitation | Operational Consequence |
| :--- | :--- | :--- |
| **Detection** | Reliance on manual reviews or user reports rather than consistent automated flags | Mismatches surfaced late, often when a user asked where their money was |
| **Evidence Gathering** | Support depended on users sending readable receipts or bank excerpts | Back-and-forth emails slowed down escalation |
| **Partner Coordination** | Different anchors had different rules and turnaround times | Similar incidents took wildly different times to close |
| **Resolution Authority** | The app couldn't independently return or credit disputed funds | Users blamed our app for delays we couldn't directly control |

## 6. How I Would Fix It

* **Warn users before they send:** Add a clear, plain-language notice in the deposit flow stating that funds must come from a bank account in the user's own name (where required by the partner).
* **Standardize evidence collection:** Give support a simple checklist so they ask for the exact receipt/statement details upfront instead of chasing documents in pieces.
* **Use one clean escalation template:** Send anchors a structured packet every time (transaction ID, user profile, sender proof, and specific action requested).
* **Set follow-up rhythms:** Establish a fixed follow-up schedule per anchor so tickets don't sit idle in someone else's queue.
* **Push for partner SLAs:** Where commercially feasible, agree on target response times and clear escalation contacts with each anchor.
* **Write down the split of duties:** Document exactly what our team owns versus what each anchor owns when third-party funds land.

## 7. Practical Workflow for Handling Third-Party Deposits

1. **Spot it:** Flag the incoming deposit or log the user report showing a third-party sender.
2. **Collect proof:** Ask the user for a transfer receipt or relevant bank statement excerpt.
3. **Log the case:** Record all transaction details and attachments in the internal ticketing system.
4. **Escalate:** Send the complete evidence packet to the relevant anchor for review.
5. **Set expectations:** Let the user know clearly that the anchor controls the available resolution and that our team cannot manually reverse or credit the funds.
6. **Follow up:** Track the open ticket on a set cadence until the anchor confirms its decision.
7. **Close out:** Communicate the final outcome to the user and document the resolution.

## 8. Metrics to Track If It's Working

To keep tabs on both internal efficiency and partner reliability, I would track:
* **Third-party deposit rate:** % of total deposits flagged as coming from non-user bank accounts.
* **Partner response time:** Average time from escalation to the anchor's first actionable reply.
* **End-to-end resolution time:** Average days from initial detection to final closure.
* **Outcome breakdown:** % refunded vs. % resolved by onboarding the actual sender.
* **First-time packet completeness:** % of escalations sent to anchors with all required proof on the first try.

## 9. Business Impact

When third-party deposits aren't tightly managed, the fallout hits several fronts:
* Heavy manual workload for support and ops teams chasing receipts and status updates.
* Slower resolution of stuck-funds tickets, leading to frustrated users.
* Reputational friction when users feel stuck between the app and a partner they never interacted with directly.
* Potential compliance exposure if the true source of funds isn't properly documented before funds move.

## 10. Bottom Line

In non-custodial fintech, third-party risk isn't just about vendor contracts—it shows up every day when real money gets stuck between two companies' rules. You may not control the partner's final decision, but you *do* control how fast you gather clean evidence, how clearly you manage the user's expectations, and how tightly you track partner follow-ups. Standardizing that handoff turns an unpredictable support headache into a manageable, auditable process.



