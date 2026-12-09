# Case Study 05 — Recipient Data Requests: Privacy Protection Under Customer Pressure

**Category:** Fintech Operations / Privacy / Operational Risk  
**Environment:** Non-custodial payments application  
**Case type:** Composite case based on recurring operational patterns. Details have been generalized to protect customers and business partners.

## 1. Case Overview

Users of a non-custodial payments application occasionally sent funds to the wrong recipient, either by entering an incorrect wallet address or selecting the wrong account identifier.

After realizing the mistake, some users contacted customer support requesting the recipient's personal or contact information so they could approach the recipient directly and ask for the funds to be returned.

This created a conflict between the user's immediate objective — recovering the funds — and the application's responsibility to protect the personal information of other users.

The application could not reverse the transaction or freeze the recipient's funds. Its available assistance was therefore limited to controlled coordination, subject to applicable internal policies.

## 2. Investigation and Analysis

The request could not be treated as a routine customer support inquiry.

Providing one user's personal or contact information to another user would create an unauthorized disclosure risk. It could also expose the recipient to unwanted contact, harassment, or further social engineering.

The assessment focused on three questions:

- Could the requesting user be given access to information belonging to another customer?
- Was there a way to assist with the recovery request without disclosing personal information?
- What limitations needed to be communicated to avoid creating unrealistic expectations about recovering the funds?

The key distinction was between helping a customer communicate a recovery request and giving that customer access to another user's private information.

## 3. Key Findings

The appropriate response was to refuse the request for the recipient's personal or contact details.

The support team explained that sharing such information would create a privacy and security risk, regardless of the requesting user's intentions.

An alternative was offered: where internal policy allowed, support could attempt to contact the recipient on the sender's behalf and relay the recovery request without disclosing the recipient's information.

The case also highlighted a structural limitation. Because the application was non-custodial, it could not reverse a confirmed transaction or compel the recipient to return the funds.

The available support action could facilitate communication, but could not guarantee recovery.

## 4. Root Cause and Contributing Factors

**Primary risk:** A customer request to recover funds could lead to unauthorized disclosure of another user's personal information if support prioritized the recovery request over confidentiality requirements.

Contributing factors included:

- The sender had a legitimate concern about losing funds, which could create pressure on support agents to find an immediate solution.
- The recipient's personal information was not available for disclosure to other users.
- The non-custodial architecture prevented the application from directly reversing or freezing the transaction.
- The available recovery option depended on the recipient's willingness to cooperate.
- Support needed to balance customer assistance with privacy and security obligations.

The incident reflected a recurring tension between customer expectations and the limits imposed by both data protection requirements and the application's architecture.

## 5. Control Observations

**Primary control:** Support refused to disclose the recipient's personal or contact information to the requesting user.

This prevented an unauthorized transfer of personal data between customers.

**Compensating action:** Where policy allowed, support could contact the recipient directly and relay the sender's request without revealing the recipient's details.

The approach had several limitations:

- **No guaranteed recovery:** The recipient was not obligated to return the funds.
- **No direct intervention:** The application could not reverse the transaction or control the recipient's wallet.
- **Policy dependency:** Any outreach had to remain within approved internal procedures.
- **Customer dissatisfaction:** The sender might remain dissatisfied because the application could not provide the requested information or guarantee a refund.

The refusal to disclose information was therefore an important privacy safeguard, while controlled outreach provided a limited way to assist without compromising confidentiality.

## 6. Recommendations

The following improvements could make the process more consistent:

1. **Document the disclosure rule:** Provide support agents with clear guidance explaining why one user's personal information cannot be shared with another user.
2. **Standardize customer communication:** Prepare response templates explaining the privacy limitation and the available assistance.
3. **Define controlled outreach procedures:** Establish when support may contact a recipient, what information can be relayed, and how the interaction should be documented.
4. **Clarify escalation criteria:** Define when unusual or potentially abusive requests should be escalated for further review.
5. **Set realistic recovery expectations:** Explain that outreach does not guarantee that funds will be returned.
6. **Train support staff:** Ensure agents can handle customer pressure without disclosing information or making commitments outside their authority.

## 7. Operational Workflow and Escalation

A consistent process could follow these steps:

1. **Receive the request:** Record the customer's report of an incorrect transfer and their request for recipient information.
2. **Review the request:** Confirm what information is being requested and identify whether it includes another user's personal or contact details.
3. **Apply the privacy control:** Refuse to disclose the recipient's personal information.
4. **Explain the limitation:** Communicate that the application cannot reverse the confirmed transaction or compel the recipient to return the funds.
5. **Offer controlled assistance:** Where internal policy permits, offer to contact the recipient and relay the recovery request.
6. **Document the outcome:** Record the request, the decision not to disclose information, any outreach performed, and the final status.
7. **Escalate when appropriate:** Refer cases involving threats, harassment, suspected abuse, or unusual circumstances to the relevant team.

The process should distinguish between the decision to protect personal information and the separate question of whether any recovery assistance is possible.

## 8. Monitoring Indicators

The process could be monitored through the following indicators:

- Number of requests for recipient personal or contact information.
- Percentage of requests handled according to the applicable disclosure policy.
- Number of cases in which controlled outreach was offered.
- Number of successful contacts with recipients.
- Number of complaints or escalations following refusal to disclose information.
- Number of cases involving repeated or potentially abusive requests.

These indicators could help identify recurring customer expectations, training needs, and weaknesses in the support process.

## 9. Business Impact

Protecting recipient information reduced the risk of unauthorized disclosure and helped preserve customer confidentiality.

However, the approach could create dissatisfaction among users who had lost funds and expected the application to provide a direct recovery solution.

The controlled outreach option helped balance these competing concerns, but it could not eliminate the underlying financial loss or guarantee a positive outcome.

The case demonstrated that good customer support does not mean fulfilling every request. It means providing assistance within appropriate privacy, security, and operational boundaries.

## 10. Key Takeaways

- A customer's request to recover funds does not justify disclosing another user's personal information.
- Privacy controls must remain consistent even when support agents face pressure to provide an immediate solution.
- Controlled communication can offer limited assistance without transferring personal information between users.
- Non-custodial architecture creates recovery limitations that should be communicated clearly.
- Documenting both the request and the decision helps promote consistent handling and provides a record of the operational response.

---

*This case study is based on operational experience and retrospective analysis. It is not a formal audit or compliance assessment. Recommendations describe potential improvements and do not imply that they have been implemented.*
