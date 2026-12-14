# Case Study 01: When Business Money Lands in a Personal Account

> **TL;DR:** Users onboarded as individuals but funded transactions from business bank accounts (like LLCs). Catching this *after* the deposit caused friction, manual support work, and awkward back-and-forths with our regulated partner.

| Field | Details |
| :--- | :--- |
| **Domain** | Fintech Operations / Risk & Compliance (GRC) |
| **Environment** | Non-custodial payments app + regulated fiat partner (*anchor*) |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Fully anonymized; no customer-identifying data included |

---

## 1. What Happened

Our non-custodial payments app relied on a regulated third-party partner (the *anchor*) to handle fiat on/off-ramps and run customer due diligence. 

The issue was straightforward to spot, yet messy to untangle: users signed up as individuals through a standard KYC flow, but some started funding their transactions from business bank accounts—such as LLCs or other legal entities—without ever registering a business profile. That left us with a clear mismatch between the person who owned the app account and the legal entity actually sending the money.

## 2. How I Looked at It

When a bank account holder didn't match the registered user, my goal was to figure out where the money was really coming from and see how the user reacted when we asked for more info.

I focused on five practical questions:
* Did the funds come from an account owned by the user, or someone else?
* Was the sending account held by a business or legal entity?
* Did the user's onboarding profile reflect any business activity?
* Did the transaction make sense, and could the user back it up with documents?
* Was the user willing to go through business verification (KYB) with our partner?

**One key principle:** A name mismatch is a red flag that calls for a closer look—it is *not* automatic proof of money laundering or fraud. In practice, people often do this out of convenience, because they blur the line between personal and business finances, or simply because nobody clearly explained when personal KYC stops being enough.

## 3. What I Found

* Users with individual-only profiles were sending deposits from corporate bank accounts.
* The source of funds didn't align with the profile on file, and individual KYC didn't cover the business behind the transfer.
* When we asked users to open a business account and complete KYB with the anchor, several pushed back and asked for an immediate refund instead.
* Refusing verification—combined with a corporate source of funds—raised the risk level and required closer review, even if it didn't prove illegal activity on its own.

## 4. Why This Kept Happening (Root Cause)

The immediate trigger was a business sending money into an individual profile. The deeper operational gap was **timing**: we only caught the problem *after* the deposit had already entered the flow.

Four things drove this:
1. **No upfront check:** Onboarding never asked whether users planned to fund transactions from personal or business accounts.
2. **Late detection:** Mismatches were caught reactively once funds were already sitting with the partner.
3. **Manual gaps:** Automated checks comparing the bank sender name against the registered user were limited.
4. **Blurry ownership:** When a user refused KYB and demanded a refund, it wasn't always clear whether our team or the anchor owned the final call.

## 5. Control Gaps & Friction Points

| Stage | Current Limitation | Operational Consequence |
| :--- | :--- | :--- |
| **Onboarding** | No upfront declaration of personal vs. business funding | Business users slipped into individual flows unnoticed |
| **Detection** | Limited automated matching between payer and user names | Issues surfaced only after money was already in transit |
| **Escalation** | Unclear decision ownership when users declined KYB | Slow back-and-forth between support, compliance, and the partner |
| **Resolution** | Ad-hoc coordination per case (refund vs. hold vs. review) | Inconsistent handling and delayed resolution times |

## 6. How I Would Fix It

* **Catch it at the door:** Ask during onboarding whether the user plans to fund transactions from a personal or business bank account, and route business users straight to KYB.
* **Set clear expectations:** State upfront in plain language that the sending bank account name must match the registered profile.
* **Automate the obvious:** Add automated payer-name vs. customer-name matching on incoming deposits, plus alerts for repeat mismatches or corporate senders on personal accounts.
* **Write down the playbook:** Document a clear SOP covering verification requests, response deadlines, and escalation paths.
* **Lock in partner rules:** Agree with the regulated anchor on who decides what—and under what timeline—when a user refuses additional verification.

## 7. Practical Workflow for Handling Mismatches

1. **Flag:** Spot the discrepancy between the originating bank account and the registered user.
2. **Reach out:** Explain the mismatch clearly and ask the user to open a business account and complete KYB with the partner.
3. **Review:** Check the user's reply and any supporting documents they provide.
4. **Escalate:** Route unresolved, inconsistent, or refused cases to the regulated partner and compliance team.
5. **Close:** Execute the agreed outcome (refund, hold, or deeper review) following partner procedures.

> **Support Communication Note:** Keep the user informed about what is needed and where their case stands, without disclosing internal compliance assessments or regulatory reporting decisions.

## 8. Metrics to Track If It's Working

To avoid guessing whether changes actually help, I would track:
* **Mismatch rate:** % of total deposits flagged for a payer/user name mismatch.
* **KYB conversion:** % of flagged users who go on to complete business verification.
* **Drop-off / refund rate:** % of users who decline verification and ask for their money back.
* **Time to resolution:** Average hours/days from detection to final outcome.
* **Partner escalations:** Volume of cases escalated to the anchor over time.

## 9. Business Impact

Leaving this unchecked hurts both operations and user trust:
* Extra hours spent on manual reviews and support tickets.
* Slower settlements and refund delays.
* Frustrated users hit with surprise verification hurdles *after* sending money.
* Higher compliance and reputational exposure for both the app and the anchor.

## 10. Bottom Line

Knowing who your customer is—and where the money actually comes from—is foundational in payments. Not every mismatch is bad intent, but catching it late is always expensive in team hours, partner friction, and user patience. If I were tackling this on day one, I would focus on moving the check upstream into onboarding and locking in clear escalation rules with the partner so the team stops fighting the same fire every week.


* **El bloque `> Support Communication Note`** destaca tu criterio práctico de operación (saber qué decirle al usuario y qué no), algo muy valorado en perfiles híbridos de soporte, producto y riesgo.
