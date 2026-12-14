# Case Study 06: Stuck KYC Checks (When Onboarding Depends on a Third Party)

> **TL;DR:** Regulated partners (*anchors*) handled KYC decisions, while our team owned the customer relationship when verifications got stuck. Because different partners used different channels—email, shared chats, or both—fragmented tracking, manual follow-ups, and unnecessary personal data exposure made delays harder to manage than they needed to be.

| Field | Details |
| :--- | :--- |
| **Domain** | Fintech Operations / Compliance Operations / Third-Party Risk |
| **Environment** | Non-custodial financial app + regulated KYC partners (*anchors*) |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Generalized details; no customer-identifying data or partner secrets included |

---

## 1. What Happened

Our app relied on regulated third-party providers (*anchors*) to run customer identity checks (KYC).

Whenever a user's verification got stuck or sat pending, they came straight to our support team for help. The catch was simple: support couldn't approve or reject KYC applications—those decisions belonged entirely to the provider.

Our job was to log the ticket, pass it to the right provider, follow up until they replied, and update the user. That created an everyday operational tension: we owned the user's frustration, while an external company controlled the clock on getting them onboarded.

## 2. How I Looked at It

Escalations didn't follow one clean playbook across partners—some took requests by email, others via shared chat channels, and some used both.

To see where the workflow could break down, I looked at three practical questions:
* **Reliability:** Were stuck cases consistently logged, sent out, and followed up on?
* **Data handling:** Was personal info going over appropriate channels—and limited to what the provider actually needed?
* **Partner bottlenecks:** Could slow replies or fuzzy escalation paths leave users stranded without clear visibility?

## 3. What I Found

* **No unilateral fix:** Our team couldn't push a pending KYC through; turnaround depended on the partner's queue and rules.
* **Channel sprawl:** Because each provider preferred different tools (email vs. shared chat), consistency leaned heavily on individual agents remembering how each partner worked.
* **Audit-trail gaps:** If an email or chat ping wasn't copied back into the internal ticket, we lost a clear record of what was asked, when it went out, and what the partner replied.
* **Extra data exposure:** Forwarding raw user messages across emails and shared chats risked sharing more personal details than necessary.
* **User friction:** Users stayed locked out of the product waiting on a third party, even after our team had already escalated their case.

## 4. Why This Kept Happening (Root Cause)

**Core problem:** KYC escalations depended on external partners, yet we didn't have one unified, consistently documented way to send, track, and chase those requests.

What drove the mess:
1. **External decision-making:** Verification approvals sat outside our direct control.
2. **Mixed communication channels:** Different providers took escalations through different tools.
3. **Disconnected records:** Internal tickets didn't always capture every outside message or reply.
4. **Manual chasing:** Follow-ups leaned on agents remembering when to ping partners again.
5. **Tribal knowledge:** Agents had to keep each provider's quirks in their heads.
6. **Broad data sharing:** Identity details moved across email and shared chat spaces with different access and logging habits.

The issue wasn't just that some KYC checks ran slow—it was that our system for tracking and managing those delays was scattered.

## 5. Control Gaps & Friction Points

| Area | What Was Happening | Risk / Operational Cost |
| :--- | :--- | :--- |
| **Escalation Channels** | Mix of email and shared chats depending on the partner | Inconsistent handoffs and heavy reliance on agent memory |
| **Ticket Trail** | External pings and replies weren't always logged in the ticket | Hard to prove when we escalated or why a case stalled |
| **Data Minimization** | Forwarding full user threads instead of a stripped-down summary | Exposes more personal info than the partner needs to investigate |
| **Follow-Up Cadence** | Manual reminders with no fixed wait thresholds | Tickets could sit idle too long before getting nudged or escalated |

These point to internal workflow gaps—not evidence that providers were mishandling data or stalling verifications on purpose.

## 6. How I Would Fix It

* **Keep one source of truth:** Log every outbound request, follow-up, and partner reply inside the internal ticket—no matter which channel was used.
* **Use a lean escalation template:** Send a standard summary with only the identifiers needed to investigate, instead of forwarding full customer messages.
* **Stick to approved channels:** Use each provider's most structured, controlled channel rather than ad-hoc messages whenever possible.
* **Set clear follow-up clocks:** Define standard wait times for a first nudge, a second follow-up, and escalation to a secondary contact.
* **Spell out ownership:** Document who sends escalations, who watches pending queues, who escalates overdue cases, and who updates the user.
* **Set honest expectations with users:** Explain clearly that the partner makes the KYC call, without promising turnaround times we don't control.
* **Track delays by partner:** Group recurring snags by provider and issue type so chronic bottlenecks get raised at the partner-management level, not just fought ticket by ticket.

*(These are proposed improvements from reviewing the workflow, not claims that every control was already live.)*

## 7. Practical Workflow for Stuck KYC Cases

1. **Open the ticket:** Log the user's stuck-KYC report internally right away.
2. **Check the basics:** Identify the responsible provider and gather the minimum info needed to look into the case.
3. **Trim the data:** Put together a concise escalation note with only what the partner needs—no extra personal clutter.
4. **Send via the right channel:** Escalate through that provider's designated channel.
5. **Log the handoff:** Record the date, channel, details shared, and contact point inside the ticket.
6. **Chase on schedule:** If there's no reply within the target window, send a follow-up through the same channel.
7. **Escalate persistent delays:** If it stays stuck, bump it to the backup contact or partner relationship owner.
8. **Update and close:** Share the partner's outcome with the user and document the resolution.

Always separate cases waiting on an external decision from cases delayed because *we* didn't escalate or follow up on time.

## 8. Metrics to Track If It's Working

To tell partner bottlenecks apart from internal follow-up gaps, I would track:
* **End-to-end resolution time by provider:** Average time from user report to final KYC outcome.
* **Second-nudge rate:** Number and % of cases needing more than one follow-up.
* **Top delay drivers:** Most common reasons verifications get stuck.
* **Ticket completeness rate:** % of external escalations and replies actually logged back in the ticket.
* **Secondary escalations:** How often cases have to be bumped to backup partner contacts.
* **SLA breaches:** Cases sitting open past our internal follow-up threshold.

## 9. Business Impact

KYC is the front door to the product—when it stalls, users can't onboard or move money. Even when an external partner owns the final approval, users judge *our* app by how clearly and reliably we handle the wait.

Scattered escalations drag out resolution times, create uneven support experiences, and make it harder to prove what steps our team took—while passing personal data across informal channels adds avoidable privacy risk.

## 10. Bottom Line

Outsourcing KYC doesn't outsource your operational responsibility around it. When a critical onboarding step sits with a third party, you need clean escalation lanes, minimal data sharing, and a ticket trail that captures every external ping. Tracking delays by provider turns reactive ticket-chasing into real vendor accountability.

---

*Note: This case study reflects operational experience and retrospective analysis, not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*
