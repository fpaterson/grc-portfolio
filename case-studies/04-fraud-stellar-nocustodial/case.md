# Case Study 04 — Fraud Coordination in a Non-Custodial Environment

**Category:** Fintech Operations / Fraud Response / Third-Party Risk  
**Environment:** Non-custodial financial application operating on the Stellar network  
**Case type:** Composite case based on recurring operational patterns. Details have been generalized to protect customers and business partners.

## 1. Case Overview

The Argentine anchor contacted the internal team after receiving a complaint from a user who had allegedly been affected by a social engineering scam.

According to the information received, a third party had impersonated a European national associated with professional sports to deceive the user in what appeared to be a romance scam.

The case required coordination between the Argentine anchor, the internal operations team, and an independent African anchor. The objective was to review the available information, identify wallets associated with the alleged fraud, and communicate relevant findings to the parties responsible for assessing possible action.

The incident highlighted a key operational challenge: the application could support investigation and information sharing, but it did not have direct authority to freeze funds, reverse transactions, or block wallets.

## 2. Investigation and Analysis

The response involved reviewing the complaint received through the Argentine anchor and coordinating the investigation across the organizations involved.

The main activities included:

- **Complaint review:** Examined the information provided by the Argentine anchor to understand the reported fraud and support the internal assessment.
- **Internal coordination:** Helped coordinate the efforts required to follow up on the case and facilitate information sharing.
- **Wallet identification:** Coordinated efforts that led to the identification of wallets associated with the alleged fraudster.
- **Third-party reporting:** Communicated the relevant wallet information to the African anchor so that it could assess possible measures within its own policies and procedures.

The investigation depended on information shared by the organizations involved. Identifying wallets associated with the alleged fraud did not, by itself, establish that the application could intervene in the transactions or funds.

## 3. Key Findings

The case demonstrated that fraud response in a non-custodial environment depends not only on the ability to investigate transactions, but also on the distribution of authority among the organizations involved.

Three findings were particularly relevant:

- **Limited direct intervention:** The application could identify and report relevant information, but could not independently freeze funds or reverse transactions.
- **Dependence on third parties:** KYC, customer relationships, and decisions concerning accounts and transactions were handled by independent anchors.
- **Coordination was essential:** The identification and reporting of relevant wallets required cooperation between the internal team and the anchors involved.

The response therefore depended on the quality of information sharing and the ability of each organization to act within its own authority.

## 4. Root Cause and Contributing Factors

This case did not originate from a failure of the application's transaction processing system. It involved suspected social engineering fraud and the operational limitations of responding to it across multiple independent organizations.

**Primary risk factor:** The application's ability to respond to suspected fraud was constrained by its non-custodial architecture and its reliance on independent anchors for customer and account-level decisions.

Contributing factors included:

- No direct technical or contractual authority to freeze funds or reverse transactions.
- KYC processes and customer relationships managed by the anchors.
- Different organizations responsible for different parts of the response.
- Dependence on third-party cooperation to assess and potentially act on reported information.
- The possibility that relevant funds could remain outside the application's control while the investigation was ongoing.

These constraints created residual risk even when the investigation successfully identified and reported relevant wallets.

## 5. Control Observations

The case highlighted both existing capabilities and structural limitations.

**Capabilities demonstrated:**

- The internal team could review information received through an anchor.
- Wallets associated with the alleged fraud could be identified through coordinated efforts.
- Relevant information could be communicated to the anchor responsible for assessing possible measures.

**Control limitations:**

- The application could not directly freeze funds or reverse transactions.
- Decisions concerning accounts and potential restrictions depended on the relevant anchors.
- The response relied on coordination between separate organizations.
- The original case did not establish whether formal response-time commitments or a standardized cross-organizational escalation procedure were in place.

An important distinction is that identifying and reporting a risk does not mean that the risk has been mitigated. The application remained exposed to limitations in its ability to influence the final outcome.

## 6. Recommendations

The following improvements could strengthen the response to similar incidents:

1. **Formalize escalation channels:** Define clear points of contact and escalation paths with anchors for suspected fraud cases.
2. **Establish response expectations:** Where contractually and operationally feasible, agree on response times and prioritization criteria for urgent fraud reports.
3. **Standardize case documentation:** Maintain consistent records of complaints, relevant transaction information, wallet identification, communications, and third-party responses.
4. **Clarify responsibilities:** Establish a RACI matrix defining who is responsible, accountable, consulted, and informed at each stage of the response.
5. **Evaluate detective controls:** Assess whether transaction-pattern alerts, wallet clustering, or high-risk destination monitoring could improve the identification of potentially suspicious activity.
6. **Document residual risk:** Record the limitations created by the non-custodial model and establish a governance process for assessing and deciding how those risks should be treated.

These are recommendations derived from the case analysis. They do not imply that the proposed controls or procedures have been implemented.

## 7. Operational Workflow and Escalation

A structured process for similar cases could follow these steps:

1. **Initial report:** Receive the complaint through the relevant anchor and record the available information.
2. **Internal assessment:** Review the information and identify the transactions or wallets potentially associated with the reported fraud.
3. **Coordination:** Involve the relevant internal teams and anchors to establish what information is available and who has authority to act.
4. **Third-party escalation:** Communicate relevant findings to the anchor responsible for assessing the accounts or transactions involved.
5. **Follow-up:** Track the response and any measures taken by the relevant third party.
6. **Case closure:** Document the outcome, outstanding limitations, and any unresolved risks.

The application should distinguish between actions it can perform directly and actions that require a decision by an independent anchor.

## 8. Monitoring Indicators

The process could be monitored through indicators such as:

- Number of suspected fraud cases received.
- Time between initial report and internal assessment.
- Time between internal assessment and third-party escalation.
- Third-party response time.
- Percentage of cases with documented outcomes.
- Number of cases where the application identified relevant information but could not directly influence the outcome.
- Number of recurring cases involving the same patterns or reported wallets.

These indicators would help identify delays, recurring operational weaknesses, and dependencies on external organizations.

## 9. Business Impact

The incident illustrated the operational and reputational risks associated with suspected fraud in a non-custodial financial application.

Even when the application can support an investigation, its inability to directly intervene in funds or accounts may limit the outcome available to affected users.

The business therefore depends on effective coordination with its anchors. Delays, unclear responsibilities, or incomplete information sharing can reduce the effectiveness of the overall response.

The non-custodial model does not eliminate fraud-related risk. It changes how that risk must be managed and which organizations have the authority to respond.

## 10. Key Takeaways

- Fraud response in a non-custodial environment requires coordination between organizations with different responsibilities and levels of authority.
- Identifying suspicious wallets and reporting them are important investigative steps, but they do not guarantee that funds can be recovered or restricted.
- Third-party dependencies should be reflected in escalation procedures, documentation, and monitoring.
- Responsibilities should be clearly defined before an incident occurs, rather than negotiated during an urgent case.
- Structural limitations should be documented as residual risks rather than presented as resolved issues.

---

*This case study is based on operational experience and retrospective analysis. It is not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*
