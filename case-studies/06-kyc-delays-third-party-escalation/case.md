# Case Study 06 — Stuck KYC Verifications: Third-Party Dependencies and Escalation Management

**Category:** Fintech Operations / Compliance Operations / Third-Party Risk  
**Environment:** Non-custodial financial application using regulated third-party providers (anchors) for KYC verification  
**Case type:** Composite case based on recurring operational patterns. Details have been generalized to protect customers and business partners.

## 1. Case Overview

The application relied on regulated third-party providers, commonly referred to as anchors, to perform customer identity verification (KYC).

When a user's verification became stuck or remained pending, the customer contacted the application's support team for assistance.

However, support agents could not independently approve or reject verification requests. Those decisions belonged to the relevant provider.

The internal team's role was therefore to register the issue, forward it to the responsible provider, follow up on the request, and communicate the outcome to the customer.

This created an operational dependency: the application was responsible for the customer experience, but the resolution of a critical onboarding step depended on an external organization.

## 2. Investigation and Analysis

The review focused on how stuck verification cases were handled and where the process could become unreliable.

The main steps were:

1. The customer reported a verification issue to support.
2. The case was registered in an internal ticket.
3. The request was forwarded to the provider responsible for the verification.
4. Support followed up until the provider responded.
5. The customer was informed of the outcome.

The escalation process varied by provider. Some accepted requests by email, others through shared chat channels, and some used both.

This lack of a uniform communication process created several operational challenges.

The analysis focused on three areas:

- **Process reliability:** Whether requests were consistently registered, forwarded, and followed up.
- **Information handling:** Whether personal data was being shared through appropriate channels and limited to what the provider needed.
- **Third-party dependency:** Whether delays and unclear escalation paths could prevent the application from resolving customer issues in a timely manner.

## 3. Key Findings

The process revealed several weaknesses that could affect both operational efficiency and customer trust.

**Third-party dependency:** The application could not directly resolve pending KYC decisions. The time required to complete verification depended on the provider's response and internal procedures.

**Fragmented communication channels:** Different providers used different communication methods. This made the process less consistent and increased dependence on individual agents knowing how each relationship worked.

**Limited traceability:** If an email or chat exchange was not properly reflected in the internal ticket, the application could lack a complete record of what had been requested, when it had been sent, and what the provider had answered.

**Personal data exposure:** Identity-related information could be transmitted through multiple communication channels. This increased the importance of controlling what information was shared and who could access it.

**Customer experience impact:** Users could remain unable to access the service while waiting for a third party, even when the internal team had already escalated the issue.

## 4. Root Cause and Contributing Factors

**Primary operational issue:** The KYC escalation process depended on external providers and lacked a single, consistently documented communication and follow-up workflow.

Contributing factors included:

- Verification decisions were outside the application's direct control.
- Providers used different channels to receive and process requests.
- Internal ticket records did not necessarily capture every external communication.
- Follow-up depended partly on manual coordination.
- The process required support agents to understand the procedures of each provider.
- Personal data could pass through email and shared chat environments with different access and recordkeeping characteristics.

The issue was therefore not simply that some KYC cases took too long. It was that the process for managing and tracking those delays was fragmented.

## 5. Control Observations

The existing workflow included an important basic control: registering reported issues in an internal ticket before escalating them.

However, several limitations remained.

- **Inconsistent communication:** There was no single escalation channel applicable to every provider.
- **Incomplete records:** External communications were not necessarily reflected in the internal ticket.
- **Data minimization:** Forwarding entire customer messages could expose more personal information than the provider needed.
- **Manual follow-up:** The process depended on agents remembering when and how to chase pending requests.
- **Unclear escalation thresholds:** Without defined follow-up intervals, cases could remain pending without a consistent escalation trigger.

These observations point to process-control weaknesses rather than evidence that providers were mishandling customer data or deliberately delaying verification.

## 6. Recommendations

The following improvements could make the process more reliable and easier to monitor:

1. **Maintain one internal record per case:** Every external request, follow-up, and provider response should be reflected in the corresponding ticket, regardless of the communication channel used.
2. **Standardize escalation requests:** Use a consistent template containing the information required to identify and investigate the case, avoiding unnecessary personal data.
3. **Use appropriate communication channels:** Prefer controlled channels offered by each provider over informal alternatives, where available and appropriate.
4. **Define follow-up intervals:** Establish internal thresholds for following up on unanswered requests and escalating persistent delays.
5. **Clarify responsibilities:** Document who is responsible for sending requests, monitoring pending cases, escalating delays, and communicating updates to customers.
6. **Improve customer communication:** Explain that the provider is responsible for the verification decision and avoid promising resolution times that the application cannot control.
7. **Monitor recurring delays:** Identify patterns by provider and issue type so that repeated problems can be raised at the relationship-management level rather than treated only as isolated support tickets.

These are proposed improvements, not controls claimed to have been implemented.

## 7. Operational Workflow and Escalation

A standardized workflow could follow these steps:

1. **Case registration:** Open an internal ticket when a customer reports a stuck verification.
2. **Initial review:** Identify the provider responsible and collect the information needed to investigate the issue.
3. **Data minimization:** Prepare a concise escalation request containing only the information required by the provider.
4. **External escalation:** Send the request through the provider's designated communication channel.
5. **Recordkeeping:** Document the date, channel, information shared, and relevant contact in the internal ticket.
6. **Follow-up:** If no response is received within the defined interval, follow up through the appropriate channel.
7. **Further escalation:** If the case remains unresolved, refer it to the designated secondary contact or relationship owner.
8. **Customer update and closure:** Communicate the provider's response to the customer and record the outcome.

The application should distinguish between cases awaiting an external decision and cases delayed by an internal failure to escalate or follow up.

## 8. Monitoring Indicators

The process could be monitored through the following indicators:

- Average time from customer report to case resolution, by provider.
- Number and percentage of cases requiring a second follow-up.
- Most common reasons for delayed or stuck verifications.
- Percentage of external communications recorded in the corresponding internal ticket.
- Number of cases escalated to a secondary contact.
- Number of cases remaining unresolved beyond the internal follow-up threshold.

These indicators would help distinguish provider-related delays from weaknesses in the application's own escalation process.

## 9. Business Impact

KYC verification is a critical step in customer onboarding. When a case remains pending, the customer may be unable to access the service or complete a financial operation.

Although the application cannot control the provider's final decision, it remains responsible for managing the customer-facing process.

Poor escalation practices can increase resolution times, create inconsistent customer experiences, and weaken the application's ability to demonstrate what actions were taken.

The handling of personal data also creates an additional operational concern. Fragmented communication channels can make it harder to maintain consistent records and control information sharing.

## 10. Key Takeaways

- Outsourcing KYC verification does not eliminate the application's responsibility to manage the operational process around it.
- Third-party dependencies should be supported by clear escalation paths, documented responsibilities, and consistent follow-up.
- A ticketing system is only useful as a control when external communications and decisions are reflected in the record.
- Personal data should be minimized and handled carefully, including when communicating through informal channels.
- Monitoring delays by provider helps identify recurring problems that individual ticket resolution alone may not reveal.

---

*This case study is based on operational experience and retrospective analysis. It is not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*
