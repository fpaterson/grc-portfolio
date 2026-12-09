# Case Study 03 — Account Takeover Risk: Recovery Email Validation

**Category:** Fintech Operations / Operational Risk / Account Security  
**Environment:** Non-custodial payments application  
**Case type:** Composite case based on recurring operational patterns.

## 1. Case Overview

The application allowed users to request changes to their primary email address through the customer support team.

The primary email address served as the user's main login identifier. However, support agents could not independently verify the identity of the person submitting the request. Customer identity verification was handled by a regulated third-party partner, while the application operated remotely and did not conduct its own identity verification.

This created an account takeover risk. An attacker who had obtained a user's credentials or partial access to an account could attempt to change its primary email address, potentially locking the legitimate user out.

The operational challenge was to introduce an additional verification step before processing a change to such a sensitive account detail.

## 2. Investigation and Analysis

The main risk was not simply an unauthorized change to a contact field. Changing the primary email could affect the user's ability to access and control their account.

The analysis focused on three questions:

- Could someone request a primary email change without demonstrating control over an existing account recovery channel?
- What additional verification could support agents reasonably require within the application's operating model?
- How should support handle users who refused or were unable to complete the verification step?

The application could not rely on physical identity checks or direct document verification by support. The control therefore needed to use information already associated with the account.

## 3. Key Findings

A business rule was established requiring users to submit their primary email change request from the recovery email address previously registered on the account.

This provided an additional verification step by requiring access to an existing recovery channel before the request could proceed.

The control addressed an important weakness in the support workflow, but it did not independently establish the user's identity or guarantee that an account had not been compromised.

The analysis also identified a second operational issue: users who could not or would not complete the verification step did not necessarily represent fraudulent activity. Some legitimate users might have lost access to their recovery email or misunderstood the requirement.

## 4. Root Cause and Contributing Factors

**Root cause:** The original support workflow did not require sufficient verification before processing a change to the primary account identifier.

Contributing factors included:

- Support agents could not independently verify the identity of the person making the request.
- The application relied on a third-party partner for customer identity verification.
- The primary email address was a high-impact account attribute, but changing it was handled through a remote support process.
- No clearly defined alternative verification route existed for users who had lost access to their recovery email.

The issue reflected a gap between the sensitivity of the requested account change and the level of verification available to support.

## 5. Control Observations

The recovery-email requirement functioned as a compensating control within the application's operational limitations.

It introduced an additional verification step without requiring support agents to perform identity checks they were not equipped or authorized to conduct.

However, the control had limitations:

- **It was not proof of identity.** Control of the recovery email did not necessarily establish who was submitting the request.
- **It was not a fraud detection mechanism.** A refusal or inability to complete the step was a risk indicator, not confirmation of account takeover.
- **It introduced customer friction.** Legitimate users could find the requirement inconvenient or confusing.
- **It lacked an alternative route.** Users who had lost access to their recovery email could become unable to update their account details.

The control therefore reduced exposure to unauthorized changes but did not eliminate account takeover risk.

## 6. Recommendations

The following improvements would make the process more consistent and easier to manage:

1. **Document the verification requirement:** Clearly explain why primary email changes require confirmation through the registered recovery email.
2. **Define an alternative verification process:** Establish a documented escalation route for legitimate users who no longer have access to their recovery email.
3. **Set escalation criteria:** Distinguish between refusal, inability to complete verification, and other suspicious circumstances. These situations should not automatically receive the same classification.
4. **Clarify ownership:** Define when support should escalate a case to the relevant compliance or partner team.
5. **Review the control periodically:** Assess whether the requirement remains appropriate and whether additional verification measures are needed.
6. **Improve customer communication:** Use consistent explanations to reduce confusion and unnecessary support interactions.

## 7. Operational Workflow and Escalation

A consistent workflow could follow these steps:

1. The user requests a change to their primary email address through support.
2. Support explains that the request must also be submitted from the recovery email registered on the account.
3. If the user completes the verification step, the request proceeds according to the applicable internal and partner procedures.
4. If the user cannot complete the step or refuses, support records the reason and escalates the case when appropriate.
5. Cases involving additional suspicious circumstances are referred for further review by the relevant team or partner.
6. The outcome and reason for the decision are recorded to support consistent handling of future requests.

A refusal alone should not be treated as confirmation of fraud.

## 8. Monitoring Indicators

The process could be monitored through the following indicators:

- Number of primary email change requests received.
- Percentage of requests completed through recovery-email validation.
- Percentage of requests refused or abandoned.
- Average time required to resolve a request.
- Number of cases escalated for additional review.
- Number of legitimate users unable to proceed because they had lost access to their recovery email.

These indicators would help assess both the control's effectiveness and its operational cost.

## 9. Business Impact

The recovery-email requirement introduced an additional step into the support process, but addressed a potentially high-impact risk: unauthorized changes to the primary account identifier.

The control also created operational trade-offs. While it increased the difficulty of attempting an account takeover through support, it could delay legitimate users who had lost access to their recovery email.

Managing this trade-off required more than enforcing a verification rule. It also required consistent communication, clear escalation criteria, and a way to handle legitimate exceptions.

## 10. Key Takeaways

- Changes to primary account identifiers should receive a level of verification appropriate to their potential impact.
- Operational controls can compensate for limitations in an application's identity verification capabilities, but they should not be presented as guarantees.
- A user's refusal to complete a verification step is a risk indicator, not proof of fraudulent intent.
- Alternative verification routes are important to avoid turning a security control into an unnecessary barrier for legitimate customers.
- Clear escalation ownership and basic monitoring help make support decisions more consistent and defensible.

---

*This case study is based on operational experience and retrospective analysis. It is not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*
