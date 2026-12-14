# Case Study 05: "Give Me Their Info So I Can Get My Money Back" — Privacy Under Pressure

> **TL;DR:** Users who sent money to the wrong recipient asked support for the recipient's personal or contact details to chase them down directly. Refusing to hand over private info protected user privacy and safety, while offering controlled outreach—when policy allowed—gave a middle ground without promising a refund.

| Field | Details |
| :--- | :--- |
| **Domain** | Fintech Operations / Privacy / Operational Risk |
| **Environment** | Non-custodial payments application |
| **Case Type** | Composite case based on recurring operational patterns |
| **Privacy** | Generalized details; no customer-identifying data or internal policy specifics included |

---

## 1. What Happened

Every so often, someone using our non-custodial payments app sent funds to the wrong place—either typing a bad wallet address or picking the wrong account identifier.

Once they realized what happened, some users reached out to support asking for the recipient's personal or contact details so they could contact them directly and ask for the money back.

That put two goals on a collision course: the sender wanting their money back right away, and our obligation to protect another user's private information. Because the app is non-custodial, we couldn't reverse the transfer or freeze the recipient's funds—our help had to stay inside clear privacy and policy limits.

## 2. How I Looked at It

A request like this isn't just another ticket—handing over one user's personal or contact details to another creates an unauthorized data exposure risk and could open the door to unwanted contact, harassment, or social engineering.

I focused on three questions:
* Could we ever share one user's personal or contact info with another user?
* Was there a safe way to help pass along a recovery request without exposing the recipient's details?
* How should we set expectations so users didn't walk away thinking we could force a refund?

The big distinction to keep straight: helping relay a recovery ask is one thing; handing over someone else's private info is completely off-limits.

## 3. What I Found

* The right call was saying no to sharing the recipient's personal or contact details, no matter how good the sender's intentions sounded.
* Support explained that handing over that info would create a privacy and security risk.
* Where internal policy permitted, support could offer a middle ground: reach out to the recipient on the sender's behalf and pass along the recovery request without revealing who the recipient is.
* Because the setup was non-custodial, we couldn't reverse a confirmed transfer or force the recipient to send the money back—so outreach could help start a conversation, not guarantee recovery.

## 4. Why This Kept Happening (Root Cause)

**Core tension:** A stressed user trying to recover lost funds can put heavy pressure on support to bend rules and give an immediate fix.

Several factors kept this tension alive:
1. **High emotional stakes:** Losing money on a mistyped address or wrong identifier makes users urgent—and sometimes pushy.
2. **Confidentiality boundaries:** Recipient personal data couldn't be shared with another customer.
3. **Non-custodial limits:** The app couldn't reverse transactions or freeze funds directly.
4. **Voluntary return:** Getting money back depended on whether the recipient was willing to return it.
5. **Balancing act:** Support had to stay helpful while holding firm on privacy and realistic limits.

## 5. Control Gaps & Friction Points

| Area | Control / Approach | Trade-Off / Limitation |
| :--- | :--- | :--- |
| **Data Privacy** | Refused to disclose recipient personal or contact details | Protects privacy and safety, but frustrates senders wanting direct contact |
| **Recovery Help** | Where policy allowed, relayed the recovery request via support | Helpful bridge without leaking info, but doesn't guarantee money comes back |
| **Tx Reversal** | Non-custodial flow; no direct reversal or freeze | Honest to the architecture, but leaves senders without a "undo" button |
| **User Expectations** | Needed clear, calm explanations of limits | Senders may still feel upset when they can't get info or a guaranteed refund |

## 6. How I Would Fix It

* **Put the rule in writing:** Make sure support has clear guidance on why one user's personal info can't be shared with another.
* **Prep standard replies:** Keep clean, consistent wording ready to explain the privacy boundary and what options actually exist.
* **Define controlled outreach rules:** Spell out when support can contact a recipient, what can be shared, and how to log it.
* **Set escalation triggers:** Define when to escalate odd, hostile, or potentially abusive requests to the right team.
* **Be upfront about limits:** Make clear that relaying a message doesn't guarantee the funds will be returned.
* **Coach the team on pressure:** Help agents stay polite, firm, and consistent when users push for exceptions or promises we can't keep.

## 7. Practical Workflow for Recipient-Info Requests

1. **Log the report:** Record the wrong-recipient transfer and the request for recipient details.
2. **Check the ask:** Confirm the user is asking for another customer's personal or contact info.
3. **Hold the privacy line:** Decline the request to share the recipient's personal information.
4. **Explain what we can't do:** State clearly that we can't reverse a confirmed transfer or force a refund.
5. **Offer controlled help if allowed:** Where internal policy lets us, offer to contact the recipient and relay the recovery request without exposing their details.
6. **Document everything:** Log the request, the privacy refusal, any outreach sent, and the status.
7. **Escalate when needed:** Route threats, harassment, suspected abuse, or unusual cases to the appropriate team.

Keep the privacy decision separate from the recovery question: protecting personal data is a rule; recovery help is conditional on policy and recipient cooperation.

## 8. Metrics to Track If It's Working

To see how consistently the team handles these requests and where friction pops up, I would track:
* **Info-request volume:** How often users ask for recipient personal or contact info.
* **Policy adherence rate:** % of requests handled strictly in line with disclosure rules.
* **Controlled outreach usage:** How often support offers/runs relay outreach where allowed.
* **Recipient response/success rate:** How often outreach leads to contact or a return.
* **Pushback & escalations:** Complaints, repeat asks, or escalations after a privacy refusal.

## 9. Business Impact

Holding the line on recipient data keeps unauthorized disclosures low and protects customer privacy and trust. At the same time, telling someone who just sent money to the wrong place "we can't give you their info and can't force a refund" is tough—it can still leave the user unhappy even when support handles everything by the book.

Good support isn't saying "yes" to every urgent ask; it's being clear, calm, and consistent inside real privacy and product boundaries.

## 10. Bottom Line

A user's desire to recover mistyped funds doesn't override another user's right to privacy. Keeping that boundary firm under pressure—while offering controlled, policy-approved outreach when possible and setting honest expectations about non-custodial limits—protects the business and users alike. Documenting every step keeps decisions consistent and easy to stand behind.

---

*Note: This case study reflects operational experience and retrospective analysis, not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*
