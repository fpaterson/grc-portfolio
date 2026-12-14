# Case Study 07: "The App Sent My Crypto to the Wrong Address" — Tracing a Misdirected Transfer

> **TL;DR:** A user reported that their crypto went to the wrong address, raising alarms about a bug, account compromise, or phishing. Looking closely at the transaction structure showed they had used *Send by Link* instead of an external withdrawal—and typed the target address into a memo/description field—leaving the funds safely in temporary recovery rather than lost to a bug.

| Field | Details |
| :--- | :--- |
| **Domain** | Operational Risk / Incident Management |
| **Environment** | Non-custodial fintech platform |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Generalized details; no customer-identifying data included |

---

## 1. What Happened

A user reached out claiming a crypto transfer went to the wrong external address, backing it up with a screenshot and a blockchain explorer link and suggesting the platform had sent the funds somewhere other than what they entered.

On the surface, that could point to all sorts of nasty possibilities: a bug changing the destination, someone else messing with the account, phishing, bad UX, or a user simply misreading what happened.

## 2. How I Looked at It

Instead of jumping straight to "bug" or "hack," I checked the transaction details, the user's proof, and how the feature actually behaves.

I walked through four main angles:
* **Transaction integrity:** Did the platform alter the destination address after signing?
* **User flow / UX:** Did the user pick a different transfer option than they thought they were using?
* **Account security:** Was there any sign of unauthorized access or an external party claiming the funds?
* **Fraud or phishing:** Did anything point to an outside attack or scam?

Once I dug into the structure of the transaction and the evidence shared, the picture clicked: nothing had been altered post-signing. The flow matched *Send by Link*, not a standard external withdrawal—and the address they wanted to send to had been typed into a description/memo field rather than set as the actual destination.

## 3. What I Found

* The transaction lined up with *Send by Link*, not an external wallet withdrawal.
* The funds were sitting inside the platform's temporary recovery flow, waiting either for the recipient to claim them or for the sender to cancel.
* There was no sign of unauthorized account access or anyone else claiming the funds.
* Nothing pointed to address tampering or a software defect.
* The user appears to have mixed up sending via link with withdrawing directly to an external address.

## 4. Why It Happened (Root Cause)

**Immediate cause:** The user selected and used a different transfer flow than intended.

**Broader UX / control gap:** The interface let someone who probably meant to withdraw to an external wallet paste an address into a memo/description box that didn't control where the funds went. Even though there was already a note on screen, it wasn't enough to stop the mix-up.

## 5. Control Gaps & Friction Points

| Area | What Was There | Why It Fell Short |
| :--- | :--- | :--- |
| **Feature Clarity** | Existing explanatory text in the interface | Wasn't distinct enough to separate *Send by Link* from external withdrawals |
| **Final Confirmation** | Standard flow before submitting | Didn't spell out clearly enough how the transaction would actually behave |
| **Investigation & Explanation** | Technical transaction inspection | Required knowing how the transaction structure worked to explain the mix-up clearly |

Having text on a screen isn't the same as having an **effective** control—especially when a user is moving fast and expecting a familiar flow.

## 6. How I Would Fix It

* **Sharpen the *Send by Link* copy:** Make it unmistakable before sending what *Send by Link* actually does.
* **Spell out recovery behavior:** State plainly that funds move into a temporary recovery state until claimed or cancelled.
* **Label memo fields clearly:** Make sure description/memo fields don't look or act like a place to paste a destination wallet address.
* **Add a clear summary step:** Show a final confirmation summarizing the exact transfer type and what happens next before submission.
* **Check before answering:** Make sure support verifies the actual transaction behavior before giving a final explanation to the user.
* **Watch the trend:** Track similar tickets over time to see if UI tweaks actually cut down repeat mix-ups.

## 7. Business Impact

Even when there's no bug and no unauthorized transfer, mix-ups like this still cost real time and goodwill:
* Extra support tickets and manual digging.
* Frustrated users who worry their funds vanished or don't trust the flow.
* Avoidable fraud checks or engineering escalations over a UX misunderstanding.
* Reputational drag if users walk away thinking the app mishandled their money.

## 8. Bottom Line

A scary-looking support ticket isn't automatically a security breach or a code bug. Separating hard evidence from first impressions—and checking whether an existing UI warning actually works in practice—saves teams from chasing ghosts while fixing the real friction point. Most of the time, the biggest win comes from making the interface and confirmation steps match how people *actually* read screens under pressure.
