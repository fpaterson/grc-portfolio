# Case Study 09: USDC Withdrawn on Base When the Destination Didn't Support It

> **TL;DR:** A user withdrew USDC through a cross-chain flow that confirmed on Stellar but stayed stuck showing *Pending User Transfer* in the app, while the receiving service didn't list Base as a supported USDC deposit network. Relying on a general warning and user checks—without validating network compatibility or separating transfer stages clearly—left recovery up to the user and the receiving service.

| Field | Details |
| :--- | :--- |
| **Domain** | Fintech Operations / Operational Risk / Incident Management / Third-Party Risk |
| **Environment** | Non-custodial financial app with cross-chain transfers (Stellar → external service) |
| **Case Type** | Anonymized operational incident based on a real case |
| **Status** | Closed from our side; final recovery outcome not confirmed |

---

## 1. What Happened

A user kicked off a USDC withdrawal through a cross-chain interface to send funds to an outside financial service.

On Stellar, the source transaction went through and confirmed fine. Inside our app, though, the status stayed stuck on *Pending User Transfer*.

Digging into the destination service's published deposit rules turned up the mismatch: Base—the network picked for the transfer—wasn't listed among its supported USDC deposit networks. The screen showed the chosen network and told the user to double-check compatibility before submitting, but the app didn't actually validate the network against the receiving service's supported list.

Three practical problems stood out right away:
* Network compatibility leaned on the user checking outside info on their own.
* The app status didn't clearly separate "confirmed on the source chain" from "done end-to-end."
* Any chance of getting the funds credited or recovered depended on the receiving service and the user asking them for help.

Whether the funds eventually got recovered or stayed stuck permanently wasn't confirmed in the investigation.

## 2. How I Looked at It

When a transfer looks confirmed on-chain yet still shows pending in the app, the first job is separating hard facts from guesses and figuring out where our reach ends.

Here is what we established:
1. The source transaction confirmed on the Stellar blockchain.
2. USDC moved from the originating account into an account tied to the cross-chain transfer flow.
3. The app kept showing *Pending User Transfer*.
4. The receiving service's published docs didn't list Base as a supported USDC deposit network.
5. We gave the user the transaction details and pointed them to contact the receiving service.

**Key distinction:** A confirmed transaction on the source chain proves the first hop happened—it does **not** prove the destination service received or credited the money. An unsupported network is a plausible reason the credit didn't land, not a confirmed final outcome on the receiving side.

## 3. What I Found

* **User-dependent compatibility:** The UI displayed the selected network and a warning, but didn't check whether the receiving service actually supported it.
* **Weak warning effect:** A generic nudge to verify compatibility didn't stop a user from picking a network the destination didn't support.
* **Murky status visibility:** Showing *Pending User Transfer* after source-chain confirmation made it harder to tell a normal in-flight step apart from a transfer needing attention.
* **Third-party recovery path:** We could hand over clean transaction proof, but couldn't control or confirm whether the receiving service would credit or recover the funds.

## 4. Why It Happened (Root Cause)

The immediate trigger was a network mismatch: the user picked a destination network (Base) that wasn't on the receiving service's supported USDC deposit list.

What contributed to it:
1. **No compatibility check:** The flow didn't validate the chosen network against supported destination networks.
2. **Over-reliance on warnings:** A general prompt put the burden on the user rather than building a stronger guard into the flow.
3. **Unclear post-confirmation status:** Visibility after source-chain confirmation didn't make the exact stage obvious.
4. **External recovery dependence:** Recovery sat with the receiving service, outside our direct control.

None of this shows the app altered the transaction, that the receiving service lost the money, or that recovery was impossible—it points to a compatibility and visibility gap.

## 5. Control Gaps & Friction Points

| Control or Step | What Was Happening | Takeaway |
| :--- | :--- | :--- |
| **Selected Network in UI** | Shown to the user | Helps visibility, but doesn't prevent a wrong network choice by itself |
| **Compatibility Warning** | Asked user to verify network compatibility | Easy to skim past when moving fast |
| **Destination Network Docs** | Published externally, not wired into the withdrawal flow | Left compatibility up to manual user checking |
| **Network Validation** | Not in place | Missed a preventable mismatch before submission |
| **Status Stages** | *Pending User Transfer* remained after source confirmation | Blurred source confirmation vs. overall transfer completion |
| **Pending Reconciliation** | No defined process identified for source-confirmed pending items | Harder to catch and review stuck/unconfirmed flows systematically |
| **Recovery Handoff** | Gave user tx details to take to the receiving service | Matched non-custodial/external limits without promising an outcome |

Showing a warning isn't the same as controlling the risk when a clearer check or confirmation step can reduce the slip-up.

## 6. How I Would Fix It

* **Check compatibility where possible:** Validate the selected network against supported deposit networks when reliable data exists—or add a clearer confirmation step before submitting when automated checks aren't possible.
* **Make warnings concrete:** Say clearly that the chosen network must match what the receiving service supports for that asset, instead of a vague reminder to verify the network.
* **Show real transfer stages:** Separate source-chain confirmation, cross-chain processing, and destination completion so statuses aren't treated as interchangeable.
* **Add a reconciliation check:** Define how to spot and review transfers that confirmed on the source chain but stayed pending in the app, including who owns it and when to escalate.
* **Standardize recovery handoffs:** Give support a clear checklist of transaction details to share and plain language on what we can and can't do.
* **Document third-party limits:** Spell out what happens when we have no contract with the receiving service and the account holder has to file the recovery request directly.

## 7. Practical Workflow for Unsupported-Network Withdrawals

1. **Check the source chain:** Confirm the transaction is recorded on the source blockchain.
2. **Pull transfer details:** Gather the destination details, selected network, and transaction references.
3. **Compare network support:** Check the chosen network against the receiving service's published requirements.
4. **Scope our role:** Clarify what info we can share and what sits outside our systems.
5. **Share clean proof:** Give the user the relevant transaction details (and memo, if applicable).
6. **Point to the right recovery path:** Direct the user to the receiving service when the account holder needs to request recovery directly.
7. **Track and close cleanly:** Keep internal tracking clear on what our team finished versus what depends on the receiving service.

Because we didn't have a contractual relationship with the receiving service—and the user needed to prove ownership of their destination account—our role stayed focused on giving accurate transaction evidence rather than promising or running a recovery we couldn't control.

## 8. Metrics to Track If It's Working

To see if interface copy, status clarity, and reconciliation cut down repeat headaches, I would track:
* **Stuck-pending count:** Transfers still pending in the app after source-chain confirmation.
* **Stage-to-completion time:** Average time from source confirmation to app-level completion.
* **Unsupported-network tickets:** How often users run into destination network mismatches.
* **Documented review rate:** % of source-confirmed pending transfers with a recorded investigation outcome.
* **User-led recovery cases:** Incidents requiring the user to ask a third party for recovery.

## 9. Business Impact

Even when final recovery isn't confirmed, incidents like this create real drag:
* Extra support time verifying hashes, checking docs, and guiding users.
* Stress and uncertainty for users waiting to see where their funds are.
* Lower confidence in withdrawals if the flow feels confusing or opaque.
* Reputational risk if users blame the app for a mismatch or think their funds vanished.
* Limited direct leverage to fix the credit once funds land on an unsupported path.

Since final recovery wasn't confirmed, this shouldn't be framed as a confirmed permanent loss—just an unresolved recovery outcome at closure.

## 10. Bottom Line

A confirmed blockchain transaction doesn't automatically mean a cross-chain transfer finished where the user expected. Warnings help, but they shouldn't carry the whole load when better validation, clearer transfer stages, and honest recovery expectations can prevent confusion. Most of all, separating confirmed facts from unverified outcomes keeps investigations sharp and credible.

* **What this shows:** Transaction tracing, operational risk analysis, checking whether controls actually work in practice, incident handling, and managing third-party boundaries.

---

*Confidentiality note: Anonymized for portfolio use—customer IDs, wallet addresses, transaction hashes, internal IDs, and provider-specific details are left out. Publish only if allowed by applicable workplace confidentiality rules.*
