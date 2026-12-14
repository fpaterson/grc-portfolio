# Case Study 03: Trying to Stop Account Takeovers When Support Can't Check IDs Directly

> **TL;DR:** Users could ask support to change their primary login email, even though our remote team didn't handle ID verification directly. Requiring confirmation from the registered recovery email added a practical hurdle against account takeover—while forcing us to balance security against real users locked out of their old recovery inbox.

| Field | Details |
| :--- | :--- |
| **Domain** | Fintech Operations / Operational Risk / Account Security |
| **Environment** | Non-custodial payments app (remote support; identity checks handled by a regulated partner) |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Fully anonymized; no customer-identifying data included |

---

## 1. What Happened

Users could reach out to customer support to request a change to their primary email address—the main identifier tied to logging in and controlling their account.

The catch was our setup: we operated remotely and relied on a regulated third-party partner for customer identity verification, so support agents couldn't independently verify who was on the other end of a ticket.

If someone got hold of a user's login credentials or partial account access, asking support to swap the primary email was a realistic account takeover path—one that could lock the real owner out. We needed an extra check before touching something that sensitive.

## 2. How I Looked at It

Changing a primary email isn't just updating a newsletter preference—it's messing with account access and control. Since support couldn't run ID checks or inspect identity documents directly, any extra step had to rely on existing account context.

I focused on three questions:
* Could someone push through a primary email change without proving control over an existing recovery channel?
* What extra verification made practical sense given how our team and partner actually worked?
* How should support handle people who refused or couldn't pass that check?

## 3. What I Found

* We put in place a rule requiring users to send the primary email change request from the recovery email address already registered on the account.
* That gave us a useful extra check: whoever made the request had to show access to an existing recovery channel before the change moved forward.
* Even so, it wasn't a silver bullet. Having access to the recovery email didn't prove real-world identity on its own or guarantee the account hadn't been compromised elsewhere.
* Just as important, not everyone who failed or pushed back on the step was a bad actor. Legitimate users sometimes lost access to their recovery email or didn't quite follow what we were asking for.

## 4. Why This Kept Happening (Root Cause)

**Root cause:** The original support flow let users request a high-impact change—updating the primary email—without enough verification behind it.

What made the situation trickier:
1. **No direct ID verification:** Support couldn't independently confirm the requester's identity, since identity checks sat with our regulated partner.
2. **High-impact field, remote workflow:** Changing the primary login email carried serious takeover risk, yet happened through remote support tickets.
3. **No backup path for lost recovery emails:** Users who no longer had access to their recovery address didn't have a clearly defined alternative route.

Put simply, there was a gap between how risky the change was and how much verification support could actually perform.

## 5. Control Gaps & Friction Points

| Area | What Was Happening | Trade-Off / Limitation |
| :--- | :--- | :--- |
| **Identity Proof** | Required request from the registered recovery email | Proves recovery-channel control, not true identity or zero compromise |
| **Fraud vs. Friction** | Users sometimes couldn't or wouldn't complete the step | Refusal or failure is a risk signal, not automatic proof of takeover |
| **Fallback Path** | No clear alternative route for lost recovery access | Legitimate users could get stuck unable to update their details |
| **Escalation Clarity** | Needed clear rules on when to escalate or involve partner/compliance | Inconsistent handling if agents had to improvise |

## 6. How I Would Fix It

* **Spell out the rule early:** Clearly document and explain why primary email changes must come from the registered recovery email.
* **Build a clean fallback route:** Define a documented escalation path for genuine users who lost access to their recovery email.
* **Separate friction from fraud:** Don't lump "can't access old recovery email," "refused," and "looks suspicious" into the same bucket automatically.
* **Clarify escalation ownership:** Make it obvious when support should escalate a ticket to compliance or the partner.
* **Keep the explanation simple:** Give agents clear, consistent wording so users understand *why* we're asking without creating extra back-and-forth.
* **Review it over time:** Revisit the rule periodically to see if it still fits the threat picture and operational load.

## 7. Practical Workflow for Email Change Requests

1. **Receive request:** A user asks support to change their primary email address.
2. **Ask for recovery-email confirmation:** Explain that the request needs to come from the recovery email on file.
3. **Proceed if verified:** Once confirmed via the recovery email, move forward under internal and partner steps.
4. **Log and escalate if blocked:** If the user can't or won't complete it, note the reason and escalate when warranted.
5. **Flag extra red flags:** Send cases with additional suspicious signs to the right compliance or partner contact for deeper review.
6. **Record the outcome:** Document what happened and why so similar cases get handled the same way.

> **Practical Rule of Thumb:** A user refusing or failing a recovery-email check is a reason to look closer—not automatic proof that an account takeover is happening.

## 8. Metrics to Track If It's Working

To see whether the control actually protects accounts without locking out real users, I would track:
* **Request volume:** How many primary email change requests come in.
* **Recovery-email completion rate:** % finished via recovery-email validation.
* **Refusal / drop-off rate:** % refused or abandoned before completion.
* **Resolution time:** Average time from request to closure.
* **Escalation volume:** How many cases get escalated for extra review.
* **Locked-out legitimate users:** How many real users get stuck because they lost access to their recovery email.

## 9. Business Impact

Adding a recovery-email check makes unauthorized email swaps harder through support, which helps protect accounts against takeover. At the same time, it creates a real operational trade-off: slower handling or extra friction for legitimate users who lost access to their recovery inbox.

Good risk ops isn't just adding a gate—it's pairing the gate with clear communication, sensible escalation rules, and a way out for genuine users stuck in the middle.

## 10. Bottom Line

High-impact account changes deserve verification that matches the risk, even when your team doesn't run direct ID checks. A recovery-email rule is a practical compensating control, not a magic guarantee—and treating every hurdle as proven fraud only creates noise. Clear escalation rules, honest customer communication, and a fallback for lost recovery access keep security strong without making life miserable for legitimate users.

*Note: This case study reflects operational experience and retrospective analysis, not a formal audit or compliance certification. Proposed improvements describe potential changes rather than confirmed implementations.*
