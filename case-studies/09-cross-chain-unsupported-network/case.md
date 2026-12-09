# Case Study 09 — Cross-Chain Withdrawal: Network Compatibility and Third-Party Dependency

**Category:** Fintech Operations / Operational Risk / Incident Management / Third-Party Risk  
**Environment:** Non-custodial financial application supporting cross-chain transfers  
**Case type:** Anonymized operational incident based on a real case  
**Status:** Closed from our side; final recovery outcome not confirmed

## 1. Case Overview

A customer initiated a USDC withdrawal through a cross-chain transfer interface, intending to deposit the funds into a third-party financial service.

The source transaction was successfully confirmed on the Stellar blockchain, but the application continued to display a *Pending User Transfer* status.

The investigation found that the destination service's published list of supported USDC deposit networks did not include Base, the network selected for the transfer.

The interface displayed the selected destination network and instructed the customer to verify network compatibility before proceeding. However, the application did not validate the selected network against the receiving service's supported networks.

The case highlighted three operational issues:

- Network compatibility depended on the customer checking information provided by a third party.
- The application status did not clearly distinguish source-chain confirmation from completion of the overall transfer.
- Any recovery depended on the receiving service and the customer's ability to request assistance from it.

The investigation did not establish whether the funds were permanently lost or eventually recovered.

## 2. Investigation and Analysis

The investigation focused on establishing what had happened to the transaction and identifying the limits of the application's ability to intervene.

The following facts were established:

1. The source transaction was successfully recorded on the Stellar blockchain.
2. The transaction moved USDC from the originating account to an account associated with the cross-chain transfer process.
3. The application continued to display *Pending User Transfer*.
4. The intended receiving service's published documentation did not list Base as a supported network for USDC deposits.
5. The customer was provided with the relevant transaction information and advised to contact the receiving service.

An important distinction was made between source-chain confirmation and successful completion of the cross-chain transfer. A confirmed transaction on the source network does not establish that the destination service has received or credited the funds.

The unsupported destination network was a plausible explanation for the failed credit, but the available evidence did not establish the final destination-side outcome.

## 3. Key Findings

**Network compatibility depended on user verification.** The interface displayed the selected network and included a warning, but it did not independently verify whether the receiving service supported that network.

**The existing warning had limited preventive value.** It relied on the customer recognizing the compatibility issue and checking external documentation before confirming the withdrawal.

**Application status did not provide sufficient visibility.** The source transaction was confirmed, while the application continued to show a pending status. This made it difficult to distinguish between a transaction awaiting further processing and one requiring investigation.

**Recovery depended on a third party.** The company could provide transaction evidence but could not determine whether the receiving service could recover or credit the funds.

## 4. Root Cause and Contributing Factors

The available evidence indicated that the customer selected a destination network that was not listed among the receiving service's supported USDC deposit networks.

The incident was therefore associated with a network compatibility mismatch.

Contributing factors included:

- No validation of the selected network against the destination service's supported networks.
- Reliance on a generic warning and customer verification.
- Limited visibility into the transfer's progress after source-chain confirmation.
- Dependence on the receiving service for any potential recovery.

This analysis does not establish that the application altered the transaction, that the receiving service lost the funds, or that recovery was impossible.

## 5. Control Observations

The incident showed that the presence of a warning does not necessarily mean the underlying risk is adequately controlled.

| Control or process | Observation |
|---|---|
| Destination network displayed in the interface | Present. Helped inform the customer of the selected network. |
| Instruction to verify network compatibility | Present. Relied on the customer checking external information. |
| Receiving service's published network documentation | Available, but not integrated into the withdrawal flow. |
| Validation against supported destination networks | Not in place. |
| Clear distinction between source confirmation and destination completion | Insufficient. The displayed status did not make the transfer stage clear. |
| Reconciliation of source-confirmed transfers that remained pending | No defined process was identified. |
| Recovery escalation | The customer was given transaction information and directed to the receiving service. |

The main control limitation was the reliance on user attention where a technical or procedural validation could potentially reduce the risk.

## 6. Recommendations

**1. Improve network compatibility checks**

Where reliable destination information is available, validate the selected network against the receiving service's supported deposit networks. Where automated validation is not feasible, use a more explicit confirmation step before the withdrawal is submitted.

**2. Make the warning more specific**

Clearly explain that the selected network must match the receiving service's supported deposit network. A generic instruction to verify the network may not be sufficient for users unfamiliar with cross-chain transfers.

**3. Improve transaction status visibility**

Distinguish between source-chain confirmation, transfer processing and destination completion. The application should avoid presenting these stages as interchangeable.

**4. Establish a reconciliation process**

Define how to identify and review transfers that are confirmed on the source network but remain pending in the application. This could include ownership, investigation steps and escalation criteria.

**5. Standardize recovery information**

Create a support procedure specifying the information that should be provided to customers when a destination-side credit is not confirmed. This should include relevant transaction details and clear explanations of what the company can and cannot do.

**6. Clarify third-party dependencies**

Document the limits of the company's ability to intervene when the receiving service has no contractual relationship with the company and requires the account holder to submit a recovery request.

## 7. Operational Workflow and Escalation

A consistent response to similar incidents could follow this sequence:

1. **Verify the source transaction:** confirm whether the transaction was successfully recorded on the source blockchain.
2. **Review the transfer details:** identify the relevant destination information, network and transaction references.
3. **Check network compatibility:** compare the selected network with the receiving service's published requirements.
4. **Determine the application's role:** establish whether the company can provide additional information or take any action within its own systems.
5. **Prepare the evidence:** provide the customer with the relevant transaction details and memo, where applicable.
6. **Explain the recovery path:** direct the customer to the receiving service when the account holder must initiate the recovery request.
7. **Document the outcome:** keep the case open for internal tracking until the company's responsibilities have been completed, while distinguishing that status from the receiving service's recovery decision.

In this incident, the company did not contact the receiving service directly. The customer needed to demonstrate ownership of the destination account, and the company had no contractual relationship with that service. Its role was therefore limited to providing the transaction evidence needed for the customer's request.

This approach avoided implying that the company could guarantee or directly manage recovery.

## 8. Monitoring Indicators

The following indicators could help identify recurring issues and assess whether improvements are working:

- Number of transfers remaining pending after source-chain confirmation.
- Average time between source confirmation and application-level completion.
- Number of support tickets involving unsupported destination networks.
- Percentage of pending transfers with a documented investigation outcome.
- Number of incidents requiring customer-initiated recovery through a third party.

These indicators would help distinguish isolated customer mistakes from recurring interface, monitoring or third-party dependency issues.

## 9. Business Impact

The incident created uncertainty for the customer and required support investigation, transaction verification and recovery guidance.

Potential business impacts included:

- Increased support workload.
- Delays and uncertainty around access to funds.
- Customer dissatisfaction and reduced confidence in the withdrawal process.
- Reputational risk if customers perceived the application as having lost or mishandled their funds.
- Limited ability to resolve the issue directly because recovery depended on an external service.

The final recovery outcome was not confirmed, so the incident should not be described as a confirmed permanent loss of funds.

## 10. Key Takeaways

- A successful blockchain transaction does not necessarily mean that a cross-chain transfer has been completed.
- Warnings are useful, but they should not be the only preventive measure when compatibility can potentially be validated.
- Application statuses should reflect the actual stage of a transaction and provide enough information to support investigation.
- Third-party dependencies should be considered when defining customer support responsibilities and recovery procedures.
- Operational investigations should distinguish confirmed facts from plausible explanations and unverified outcomes.

**Professional relevance:** This case demonstrates experience in transaction investigation, operational risk analysis, control effectiveness assessment, incident handling and third-party dependency management.

---

*Confidentiality note: This case study has been anonymized for portfolio purposes. Customer identifiers, wallet addresses, transaction hashes, internal reference numbers and provider-specific operational details have been excluded. It should be published only if permitted by applicable workplace confidentiality requirements.*

