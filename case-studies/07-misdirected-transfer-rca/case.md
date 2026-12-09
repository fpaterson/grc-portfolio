# Case Study 07 — Misdirected Transfer: Incident Investigation and Root Cause Analysis

**Category:** Operational Risk / Incident Management  
**Environment:** Non-custodial fintech platform  
**Case type:** Composite case based on recurring operational patterns  
**Data:** Generalized; no customer-identifying information included

## 1. Case Overview

A customer reported that a cryptocurrency transfer had been sent to an incorrect external address. The customer provided a screenshot of the transaction and a blockchain explorer reference, claiming that the platform had sent the funds to a destination different from the one they had entered.

The incident raised several possible concerns, including transaction integrity, account compromise, phishing, product usability, and potential customer misunderstanding.

## 2. Investigation and Analysis

I examined the available transaction information, customer-provided evidence, and the relevant platform functionality.

The investigation focused on several possible explanations:

- **Transaction integrity:** Whether the platform had modified the destination address.
- **Customer error:** Whether the customer had selected a different transfer function than intended.
- **Account compromise:** Whether an unauthorized party had accessed the account or claimed the funds.
- **Fraud or phishing:** Whether suspicious activity could explain the reported discrepancy.

The investigation found no evidence that the platform had altered the transaction destination after signing. The transaction structure, account activity, and customer-provided evidence were consistent with the use of the platform's *Send by Link* feature rather than a conventional external withdrawal.

The address the customer intended to use had been entered in a description or memo field, not as the transaction destination.

## 3. Key Findings

- The transaction was consistent with the platform's intended *Send by Link* functionality.
- The funds were held within the platform's temporary recovery process, pending recipient claim or sender cancellation.
- No evidence supported unauthorized access or an external claim of the funds.
- The available evidence did not indicate transaction manipulation or a software defect.
- The customer appears to have misunderstood the distinction between sending funds by link and withdrawing to an external wallet.

## 4. Root Cause

The immediate cause was an incorrect selection and use of the transfer functionality.

However, the incident also exposed a usability weakness: the interface allowed a customer intending to withdraw to an external wallet to enter an address in a field that did not determine the transaction destination.

An explanatory message was already present in the interface, but it had not been sufficient to prevent the misunderstanding.

## 5. Control Observations

The existing explanatory text functioned as an informational control, but its effectiveness was limited.

The incident highlighted three areas for improvement:

- The distinction between *Send by Link* and external withdrawal was not sufficiently prominent.
- The interface did not provide a sufficiently explicit final confirmation of the actual transaction behavior.
- The investigation required technical knowledge of the transaction structure to explain the discrepancy to the customer.

This illustrates an important operational distinction: the existence of a control does not necessarily demonstrate that it is effective.

## 6. Recommendations

1. Improve the explanatory text displayed before initiating a *Send by Link* transaction.
2. Clearly state that funds are transferred immediately and remain in the temporary recovery process until claimed or cancelled.
3. Label the memo or description field so that customers do not mistake it for a destination-address field.
4. Introduce a confirmation step summarizing the actual transaction type and its consequences.
5. Review customer support procedures to ensure that transaction behavior is verified before communicating a definitive explanation.
6. Monitor similar incidents to determine whether the proposed interface changes reduce recurrence.

## 7. Business Impact

Although no evidence of a platform transaction defect or unauthorized transfer was identified, incidents of this kind can generate:

- Additional customer support workload.
- Customer dissatisfaction and loss of trust.
- Unnecessary fraud investigations and technical escalations.
- Reputational risk if customers believe the platform has mishandled their funds.

## 8. Key Takeaways

This case demonstrates the importance of distinguishing between the immediate cause of an incident and the broader operational conditions that may have contributed to it.

It also shows why incident investigations should separate verified evidence from assumptions, assess the effectiveness of existing controls, and avoid attributing an incident to fraud or a technical defect before the available evidence supports that conclusion.
