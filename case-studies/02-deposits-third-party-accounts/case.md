# Case Study 02 — Deposits from Third-Party Accounts: Operational Handling and Third-Party Risk

**Category:** Fintech Operations / Third-Party Risk / Compliance Operations  
**Environment:** Non-custodial payments application using the Stellar network  
**Case type:** Composite case based on recurring operational patterns  
**Data:** Generalized; no customer-identifying information included

## 1. Case Overview

A non-custodial payments application built on the Stellar network allowed users to fund their accounts through regulated third-party providers (anchors).

A recurring operational issue involved deposits originating from bank accounts that did not belong to the registered platform user.

These situations required additional investigation because the person initiating the bank transfer was different from the customer registered on the application.

The support team could not independently decide how the funds should be returned or credited. The relevant anchor was responsible for reviewing the deposit and determining the appropriate resolution under its own procedures.

## 2. Investigation and Analysis

When a third-party deposit was reported or identified, I handled the case by gathering the available transaction evidence and coordinating with the relevant anchor.

The main questions were:

- Did the deposit originate from a bank account belonging to someone other than the registered user?
- Could the customer provide evidence confirming the deposit?
- Was the original sender identifiable from the available documentation?
- What options did the anchor offer to resolve the situation?
- What could the application communicate or do without exceeding its operational authority?

The investigation and escalation process focused on establishing the facts and providing the anchor with the information required for its review.

A third-party deposit was treated as an issue requiring clarification and review, rather than automatic evidence of fraud or illicit activity.

## 3. Key Findings

- Deposits could originate from bank accounts that did not match the registered platform user.
- The application depended on the relevant anchor to review the deposit and determine its disposition.
- The support team requested deposit confirmation, such as a receipt or relevant bank statement excerpt.
- The case was documented and escalated with the available evidence.
- Depending on the anchor's procedures, possible outcomes included returning the funds to the originating account, potentially minus processing fees, or requesting that the original sender open an account with the application.
- The application could not independently force the anchor to adopt a particular resolution.

## 4. Root Cause and Contributing Factors

The immediate issue was a mismatch between the registered customer and the bank account from which the deposit originated.

The broader operational challenge came from the division of responsibilities between the application and its regulated payment partners.

Several factors contributed:

- The deposit process allowed funds to originate from accounts held by third parties.
- The application had limited visibility and authority over the fiat payment process.
- Resolution depended on the anchor's internal procedures and response times.
- The application could coordinate the investigation but could not independently return, freeze, or reassign the funds.
- The outcome and timing could vary depending on the partner involved.

This was therefore not simply a customer support issue. It was also a dependency on an external provider for the resolution of an operational incident.

## 5. Control Observations

The existing process relied on documentation, manual review, and escalation to the relevant anchor.

These measures supported case handling, but they did not eliminate the underlying dependency on the third party.

The main control limitations were:

- **Detection:** The process could identify mismatches when they were reported or reviewed, but the original case material did not establish that automated detection was consistently available.
- **Evidence collection:** Support depended on customers providing deposit confirmations.
- **Third-party coordination:** The application relied on the anchor's procedures and response times.
- **Resolution authority:** The application had no independent ability to determine the final disposition of the funds.
- **Process consistency:** Without clearly defined response expectations and follow-up procedures, similar cases could take different amounts of time to resolve.

## 6. Recommendations

1. Clearly communicate during the deposit process that funds should originate from a bank account matching the registered customer, where required by the relevant provider's rules.
2. Introduce a standardized checklist for collecting deposit confirmations and other relevant evidence.
3. Establish a consistent escalation template containing the transaction details, customer information, supporting documentation, and requested clarification.
4. Define an agreed follow-up cadence with each anchor.
5. Where commercially and contractually feasible, establish response-time expectations and escalation contacts with partners.
6. Document the responsibilities of the application and each anchor in the handling of third-party deposits.
7. Track recurring cases to identify whether additional preventive measures or changes to the deposit flow are justified.

## 7. Operational Workflow

The handling process can be summarized as follows:

1. **Identification:** Detect or receive a report of a deposit originating from a third-party bank account.
2. **Evidence collection:** Request a deposit receipt or relevant bank statement excerpt from the user.
3. **Documentation:** Record the incident and supporting information in the internal ticketing system.
4. **Escalation:** Forward the available evidence to the relevant anchor for review.
5. **Customer communication:** Explain that the anchor determines the available resolution and that the application cannot independently reverse or reassign the funds.
6. **Follow-up:** Monitor the case until the anchor communicates its decision.
7. **Closure:** Inform the user of the outcome and document the resolution.

## 8. Monitoring Indicators

The following indicators could help assess the effectiveness of the process:

- Percentage of deposits identified as originating from third-party accounts.
- Average time between case escalation and anchor response.
- Average time from initial detection to final resolution.
- Distribution of outcomes, such as refunds or account creation by the original sender.
- Number of repeated third-party deposit incidents.
- Percentage of cases with complete supporting documentation at the time of escalation.

These indicators would help identify recurring patterns, measure operational workload, and evaluate the reliability of partner coordination.

## 9. Business Impact

Poorly managed third-party deposits can create several operational and business consequences:

- Additional support workload and manual documentation.
- Delays in resolving customer complaints.
- Customer dissatisfaction when the application cannot directly determine the outcome.
- Dependence on external providers for the resolution of funds-related incidents.
- Potential compliance and reputational exposure if the origin of funds cannot be adequately clarified.
- Inconsistent customer experiences when partner response times and procedures differ.

## 10. Key Takeaways

This case illustrates how third-party dependencies can affect operational risk in non-custodial financial services.

The application may be responsible for documenting incidents, collecting evidence, communicating with customers, and coordinating escalations, while the final decision remains with the regulated provider.

It also highlights the importance of defining responsibilities before an incident occurs. Clear escalation procedures, consistent documentation, and measurable partner response times can make an otherwise reactive process more predictable and manageable.


