# Case Study 08: "Something's Wrong" During Sign-Up — When a 403 Looks Like a Sanctions Block

> **TL;DR:** Users signing up from certain places hit a generic `"Something's wrong"` error while the app talked to an external blockchain infrastructure provider. Engineering reproduced an `HTTP 403 Forbidden` from a restricted region—but a `403` proves a rejected request, not automatically a sanctions geoblock, and treating every failure as one error masked real diagnostic and compliance gaps.

| Field | Details |
| :--- | :--- |
| **Domain** | Compliance Operations / Sanctions Risk / Third-Party Risk |
| **Environment** | Non-custodial fintech app on a public blockchain + external infra provider |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Generalized details; no customer-identifying data or internal policy specifics included |

---

## 1. What Happened

Users connecting from certain jurisdictions sometimes couldn't finish signing up. Instead of getting anything helpful, they hit a generic `"Something's wrong"` message on screen.

First-line support had no clear checklist to tell whether the user was hitting a location block, a normal technical glitch, or a snag with an outside provider. Based on user reports, we suspected geographic restrictions might be kicking in and escalated the issue to engineering.

That immediately raised four practical questions:
* Was sign-up failing because an external provider was blocking certain regions?
* Did the app handle provider-side rejections properly instead of dumping everything into one generic error?
* Were we leaning on a third-party control without really understanding or monitoring how it behaved?
* How could support explain sign-up failures plainly without slapping wrong labels on users or oversharing technical guts?

## 2. How I Looked at It

During onboarding, creating an account on the underlying blockchain meant pulling a source account through an external infrastructure provider.

When engineering tested connecting from a restricted jurisdiction, calls to the provider's API gateway came back as `HTTP 403 Forbidden`. The app didn't treat a `403` any differently from other failures—it just showed `"Something's wrong"`.

**Crucial catch:** An `HTTP 403` means a request got rejected—it does **not** prove a sanctions geoblock on its own. A `403` can also come from VPN/IP-reputation filtering, rate limits, or provider config quirks.

So I separated the investigation into four buckets:
* Geographic restrictions enforced by the provider
* Other access blocks on the provider's side (VPNs, rate limits, config)
* General technical or network glitches
* App-level error-handling gaps

Before calling every `403` a sanctions block, we needed confirmation from the provider on what that specific response actually meant.

## 3. What I Found

* **Reproducible `403` from restricted regions:** Engineering reproduced a `403` when connecting from a restricted jurisdiction, matching a likely provider-side geo-restriction—though the exact trigger still needed confirmation.
* **One generic error for everything:** Provider blocks, network hiccups, and other failures all turned into the same unhelpful message for users.
* **Blind spots in first-line support:** Without a triage checklist, support had to bump cases to engineering just to get basic context.
* **Onboarding tied to an external gate:** If the infrastructure provider blocked the call, account creation stalled right there.
* **Thin monitoring:** We didn't have clear visibility into how often these rejections happened or whether they were behaving as expected.

## 4. Why This Kept Happening (Root Cause)

**Technical root cause:** The app didn't handle `HTTP 403` responses from the external provider as their own distinct error case, defaulting to a generic sign-up error instead.

**Operational gap:** Sign-up leaned on a third-party provider's access controls without enough visibility into *why* requests were getting turned down.

What added to the problem:
1. **External infra dependency:** Creating a network account relied on a third-party provider.
2. **Provider-level geo-rules:** Location restrictions appeared to live on the provider's side.
3. **Flat error handling:** Different failure modes got lumped into the same error path.
4. **No support triage guide:** Agents didn't have a standard set of questions to narrow down the cause.
5. **Weak signal tracking:** Limited logging/monitoring around recurring provider rejections.
6. **Fuzzy compliance lines:** Controls inherited from a provider weren't clearly separated from the company's own sanctions obligations.

A technical error can point straight to a compliance dependency—but a `403` alone doesn't define your company's overall sanctions posture.

## 5. Control Gaps & Friction Points

| Area | What Was Happening | Risk / Operational Cost |
| :--- | :--- | :--- |
| **Inherited Controls** | Relied on provider access restrictions without full scope clarity | Easy to confuse provider rules with our own legal/sanctions duties |
| **Error Handling** | Treated `403`s and other errors like the same generic failure | Confuses users and blurs diagnosis between tech vs. compliance |
| **Support Triage** | No standard checklist (region, VPN, error context, timestamps) | Extra escalations to engineering for basic info gathering |
| **Monitoring & Visibility** | Limited tracking of rejection volume and spikes | Hard to spot policy shifts, bad configs, or abnormal traffic early |

Don't treat a third party's blocklist or `403` response as a stand-in for knowing which sanctions rules actually apply to your business.

## 6. How I Would Fix It

* **Split out error categories:** Handle provider rejections, network errors, and service outages distinctly in the app instead of one catch-all error.
* **Confirm what `403` means on that endpoint:** Verify with the provider what triggers `403` before treating it as proof of geographic blocking.
* **Write a neutral user message:** Swap `"Something's wrong"` for neutral copy—like *"Registration is currently unavailable for your connection or region"*—without guessing or accusing.
* **Map actual sanctions duties:** Check which sanctions regimes apply to the company's legal entity, product, and regions, and see what extra controls are needed beyond the infra provider.
* **Add a support triage checklist:** Have agents capture connection country, VPN use, error details, and timestamps right away.
* **Track `403`s over time:** Log and review rejections to catch unusual spikes, recurring snags, or provider changes.
* **Document vendor boundaries:** Spell out which regions the provider blocks and what data/reporting we can get back from them.

*(These are ideas from reviewing the incident, not claims that independent sanctions screening or every control was already implemented.)*

## 7. Practical Workflow for Sign-Up Blocks

1. **Log the report:** Record the failed sign-up and basic details from the user.
2. **Run basic triage:** Check connection country, whether a VPN is on, timestamps, and any error info.
3. **Classify the failure:** Narrow down whether it looks like a provider rejection, network issue, or app error.
4. **Verify `403`s with the provider:** Ask the provider to clarify the reason before labeling a `403` a geo or sanctions block.
5. **Loop in compliance when needed:** Escalate confirmed geo-restrictions or weird spikes to the right compliance contact.
6. **Reply neutrally:** Give the user a clear, neutral explanation without making unsupported assumptions about them.
7. **Log the outcome:** Save the technical check, provider answer, classification, and final result.

Keep technical troubleshooting and compliance calls separate so an unverified error code doesn't get misread as a confirmed sanctions hit.

## 8. Metrics to Track If It's Working

To catch regressions and separate real blocks from noise, I would watch:
* **Weekly `403` count:** How many `403` responses come back from the provider each week.
* **Failure mix:** % of sign-up failures tied to provider rejections vs. other technical errors.
* **Generic-error tickets:** How often users still hit vague errors during sign-up.
* **Triage-to-resolution time:** How fast support and tech classify and close these cases.
* **Confirmed-cause rate:** % of provider rejections where the real reason has been confirmed.
* **Spike frequency:** Sudden jumps in `403`s relative to normal sign-up/transaction volume.

## 9. Business Impact

When sign-up breaks quietly, real users bounce without knowing why, while support and engineering burn time untangling vague tickets. Relying on an external provider also means their access policies can stall core onboarding overnight.

Without solid logging and clear separation between tech errors and compliance rules, it's tough to tell whether controls are working as intended or whether normal technical hiccups are being misread.

## 10. Bottom Line

An `HTTP 403` tells you a door shut—not automatically *why* it shut. Treating every sign-up error the same hides useful signals, overloads engineering, and blurs the line between a vendor's infrastructure rule and your own compliance responsibilities. Clear error handling, a tight support triage checklist, and honest tracking of third-party rejections keep both user experience and risk management grounded in facts.

---

*Note: This case study reflects operational experience and retrospective analysis, not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*
