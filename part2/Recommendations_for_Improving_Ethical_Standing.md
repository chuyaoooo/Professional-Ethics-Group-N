## 6. Recommendations for Improving Ethical Standing

Following Section 5.2, each recommendation treats deontological duties as fixed limits and uses rule-utilitarian reasoning to set the details inside them. Table 6.1 links each one to the issue it addresses, the SE Code clauses it restores and the theory that justifies it.

**Table 6.1: Recommendations linked to issues, SE Code clauses and ethical theories**

| # | Recommendation | Issue | SE Code | Ethical grounding |
| :--- | :--- | :--- | :--- | :--- |
| R1 | Separate consent at sign-up: an unticked, optional marketing checkbox, and analytics loaded only after consent is given | 1 | 1.06, 3.12 | Deontology: consent must be a real choice, not a condition of booking |
| R2 | Define "technical glitch" in Clause 5 and reconcile it with Clause 12; automatically refund any payment taken without a confirmed booking | 3 | 1.03, 1.06 | Deontology: a promised remedy must be one users can actually use |
| R3 | Cancellation tiers set by each venue (e.g. full refund more than 24 hours ahead, credit at 6–24 hours, final under 6 hours), shown on the payment screen before paying, plus an in-app dispute button | 3 | 1.02, 1.03 | Rule utilitarianism: keeps no-show protection for venues while removing the zero-recourse harm to users |
| R4 | A hazard-report button on each booking, with unresolved reports shown on the venue page and sent to the venue | 4 | 1.04 | Both theories agree; applies cooperative responsibility (Helberger et al., 2018) to the platform, venues and users |
| R5 | Remove the injury waiver for people the user books for; let organisers add teammates by headcount or by an invite link that carries its own privacy notice | 2, 4 | 1.03, 3.12, 3.13 | Deontology: non-users cannot consent to terms they never see |
| R6 | Versioned terms with a public changelog; 30 days' email and in-app notice before material changes; re-acceptance for changes that reduce user rights; refunds for prepaid bookings when an account is closed for reasons other than fraud; user notices accepted by email | 5 | 1.06 | Deontology: users must consent to the terms that actually bind them. Rule utilitarianism: protects long-term trust in the platform |
| R7 | Review and update Courtsite's Privacy Policy to reflect the Personal Data Protection (Amendment) Act 2024 and applicable regulatory guidance. Provide clearer information on overseas data transfers, recipient categories and retention practices, and assess whether Courtsite meets the requirements for appointing a Data Protection Officer | 2 | 3.12, 3.13 | Deontology: transparency is a precondition of informed consent |
| R8 | LAllow participating Partner Centres to record reservations made through alternative channels, including walk-in and telephone bookings, within the same scheduling system. Where venues choose to accept cash payments, these bookings could also be recorded to prevent scheduling conflicts and support users who cannot access online payment methods | 5 | 1.07 | Rule utilitarianism: keeps access for the users the online flow excludes |

### 6.1 Priorities and Trade-offs

R1 and the policy-disclosure components of R6 are likely to be less complex than changes involving payment processing or venue coordination. However, implementation costs cannot be determined without access to Courtsite's technical architecture. R2, particularly automated reconciliation of failed payment transactions, may require substantial integration with existing payment systems. Recommendations should therefore be prioritised according to ethical urgency, technical feasibility and stakeholder impact rather than assumed development cost alone. They also address the deontological failures, which our analysis found Courtsite cannot justify by cost savings. R3, R4 and R5 need more engineering and agreement from Partner Centres, who may resist anything that looks like weaker no-show protection. This is why R3 leaves cancellation windows to each venue rather than imposing one rule. R7 is a step Courtsite will need to take under the 2024 amendments in any case (Personal Data Protection (Amendment) Act 2024). R8 is the hardest to justify commercially, since Courtsite may not earn fees on walk-in bookings, but it is the only recommendation that reaches the digitally excluded residents identified in Section 2.5.

None of these recommendations requires Courtsite to own or inspect venues, or to give up upfront payment. They ask it to match its responsibility to the control it already has over consent, payments and venue listings. That mismatch is the common thread in all five issues identified in Section 3.

### 6.2 Implementation Priorities and Evaluation Measures

R1 and the policy-disclosure components of R6 are likely to be less complex than changes involving payment processing or venue coordination. However, implementation costs cannot be determined without access to Courtsite's technical architecture. R2, particularly automated reconciliation of failed payment transactions, may require substantial integration with existing payment systems. Recommendations should therefore be prioritised according to ethical urgency, technical feasibility and stakeholder impact rather than assumed development cost alone.

Table 6.2: Implementation Priorities and Proposed Evaluation Measures

**Table 6.2: Implementation Priorities and Proposed Evaluation Measures**

| Recommendation | Priority | Proposed Evaluation Measure |
| :--- | :--- | :--- |
| R1: Separate consent | High | Users can register without accepting optional marketing; analytics respect consent preferences. |
| R2: Payment reconciliation | High | Unconfirmed payments can be identified and eligible refunds processed. |
| R3: Cancellation tiers | Medium | Venue-specific cancellation conditions are visible before payment. |
| R4: Hazard reporting | Medium | Users can submit safety reports and track their status. |
| R5: Non-user privacy | Medium | Booking can proceed without unnecessary teammate information. |
| R6: Policy notifications | High | Material changes have dated notices, version histories and documented acceptance where appropriate. |
| R7: Privacy compliance | High | Privacy notice is reviewed and DPO applicability is documented. |
| R8: Alternative booking access | Longer-term | Participating venues can synchronise reservations made outside the online checkout. |

These evaluation measures would allow Courtsite to assess ethical improvements through observable outcomes rather than relying solely on revised policy statements. Implementing transparent consent choices, accessible dispute mechanisms and clearer safety information would also demonstrate how professional ethical responsibilities can be translated into practical system requirements. The broader objective is not to remove every commercial restriction, but to ensure that the platform's responsibilities remain proportionate to the control it exercises over users' booking experiences.

## References

Association for Computing Machinery. (1999). *Software engineering code of ethics and professional practice (Version 5.2)*. https://www.acm.org/code-of-ethics/software-engineering-code

Courtsite Web Solutions Sdn. Bhd. (2024a, August). *Privacy policy: Personal data protection notification and consent for users*. Courtsite. https://www.courtsite.my/terms/privacy

Courtsite Web Solutions Sdn. Bhd. (2024b, August). *Terms of use*. Courtsite. https://www.courtsite.my/terms/service

Helberger, N., Pierson, J., & Poell, T. (2018). Governing online platforms: From contested to cooperative responsibility. *The Information Society*, *34*(1), 1–14. https://doi.org/10.1080/01972243.2017.1391913

Personal Data Protection (Amendment) Act 2024 (Malaysia), Act A1727.
