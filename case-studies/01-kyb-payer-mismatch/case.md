# Case Study 01 — Payer–Account Holder Mismatch: KYB Verification and Operational Risk

**Category:** Fintech Operations / Compliance Operations / Operational Risk  
**Environment:** Non-custodial payments platform  
**Case type:** Composite case based on recurring operational patterns  
**Data:** Generalized; no customer-identifying information included

## 1. Case Overview

A non-custodial payments application relied on a regulated third-party partner (the *anchor*) to provide fiat on/off-ramp services and customer due diligence.

Users completed onboarding with the partner as individuals through a KYC process. However, a recurring operational issue involved users funding transactions from business bank accounts, such as accounts held by an LLC or another legal entity, despite having only an individual customer profile.

This created a discrepancy between the originating payer and the registered customer.

## 2. Investigation and Analysis

I examined the mismatch between the bank account holder and the registered customer, focusing on the nature and origin of the funds and the user's response to additional verification requests.

The main questions were:

- Did the funds originate from an account belonging to the registered customer?
- Was the originating account held by a business or another legal entity?
- Did the customer's existing onboarding profile reflect a business relationship?
- Could the transaction be adequately explained and supported by additional documentation?
- Was the customer willing to complete the appropriate business verification process?

An important distinction was necessary: a payer/customer mismatch is a risk indicator requiring further due diligence, not proof of money laundering or other wrongdoing.

Possible explanations included convenience, differences in personal and business financial arrangements, or a lack of understanding of the distinction between individual KYC and business KYB requirements.

## 3. Key Findings

- Some users funded transactions from business bank accounts while registered as individuals.
- The originating payer therefore did not match the customer of record.
- The existing individual verification did not establish the business relationship behind the funds.
- When asked to open a separate business account and complete KYB with the regulated partner, some users declined and requested an immediate refund instead.
- Refusal to complete additional verification, considered alongside the corporate origin of the funds, increased the need for further review.

The available information did not, by itself, establish that the activity was criminal or that money laundering had occurred.

## 4. Root Cause and Contributing Factors

The immediate issue was a mismatch between the legal entity originating the funds and the individual registered on the platform.

The broader operational weakness was that the distinction between personal and business funding was not sufficiently addressed before the deposit took place.

Several factors contributed:

- The onboarding process did not establish upfront whether users intended to fund transactions from personal or business accounts.
- Payer/customer mismatches were identified reactively, after deposits had already been initiated.
- Automated matching between the originating account holder and the registered customer was limited.
- Responsibility for handling refusals and deciding on the next steps was not always clearly defined between the application and its regulated partner.

## 5. Control Observations

The existing process relied heavily on identifying discrepancies after funds had entered the payment flow.

This created operational friction: users could complete individual onboarding and initiate a transaction before the platform identified that the source account belonged to a business.

The main control limitations were:

- **Onboarding:** No upfront declaration of whether the expected source of funds was personal or business.
- **Detection:** Limited automated comparison between payer and customer names.
- **Escalation:** Unclear ownership of decisions when a user declined KYB.
- **Case resolution:** The process required coordination with the regulated partner to determine whether funds should be returned, held, or reviewed further.

## 6. Recommendations

1. Ask users during onboarding whether they intend to fund transactions from personal or business bank accounts.
2. Route users intending to operate through a business account to the appropriate KYB process.
3. Clearly communicate that the originating bank account holder should match the registered customer.
4. Introduce automated payer-name versus customer-name matching for incoming deposits.
5. Establish alerts for repeated mismatches and business account origins associated with individual profiles.
6. Document a standard procedure for handling mismatches, including verification requests, deadlines, escalation, and resolution.
7. Define the respective responsibilities of the application and the regulated partner when additional verification is refused.

## 7. Escalation and Resolution Process

The operational workflow can be summarized as follows:

1. **Detection:** Identify a discrepancy between the originating payer and the registered customer.
2. **Verification request:** Explain the discrepancy and request that the user open a business account and complete KYB with the regulated partner.
3. **Assessment:** Review the user's response and any additional documentation.
4. **Escalation:** Refer unresolved or inconsistent cases to the regulated partner and the appropriate compliance function.
5. **Resolution:** Follow the partner's applicable procedures regarding refund, holding of funds, or further review.

Customer support should communicate the verification requirements and the status of the case without disclosing confidential regulatory reporting decisions.

## 8. Monitoring Indicators

The following indicators could help assess whether the process is working effectively:

- Percentage of deposits involving payer/customer name mismatches.
- Percentage of mismatches resolved through KYB completion.
- Percentage of users who decline additional verification.
- Average time between mismatch detection and case resolution.
- Number of cases escalated to the regulated partner over a given period.

These indicators would help identify recurring patterns, assess operational workload, and evaluate whether earlier verification reduces post-deposit friction.

## 9. Business Impact

Poorly managed payer/customer mismatches can create several operational and business consequences:

- Additional support workload and manual investigation.
- Delays in transaction resolution and refunds.
- Customer dissatisfaction when verification requirements are introduced after funds have been deposited.
- Increased exposure to compliance and reputational risks for both the application and its regulated partner.
- Inconsistent case handling when responsibilities are not clearly defined.

## 10. Key Takeaways

This case illustrates the importance of identifying the relationship between the registered customer and the actual originator of funds.

It also highlights why a mismatch should trigger further investigation rather than an automatic assumption of wrongdoing.

From an operational perspective, the timing of a control matters: identifying a problem after a deposit has occurred can create avoidable friction for customers and additional work for support and compliance teams.

Finally, effective escalation requires clearly defined responsibilities between the platform and its regulated partner, particularly when a customer declines additional verification.
