## 5. Critical Reflection

### 5.1 What the SE Code Showed Us, and Where It Stopped

The SE Code was most useful on implementation choices. Analytics cookies that load before consent, a sign-up form with no separate marketing opt-out, and a dashboard with no way to dispute a failed payment are all things engineers build and could build differently (ACM, 1999, Clauses 1.06, 3.12). It was least useful on the decisions that cause the most harm: the non-refundable rule, the injury waiver and the right to change the terms without notice. These are written by management and lawyers, and for them the Code mainly tells engineers to identify and report the concern (ACM, 1999, Clause 2.07). This changed how we see professional responsibility. We started by treating Courtsite's problems as engineering failures. We now see most of them as business decisions, where the engineer's duty is to raise the concern, propose a workable alternative and put it on record.

### 5.2 Where the Theories Conflicted

The two theories agreed on silent terms changes and the safety gap, but split on refunds. Rule utilitarianism accepted a non-refundable period because it protects venues from no-shows. Deontology rejected the current wording, because the "technical glitch" exception in Clause 5 promises a remedy that Clause 12 largely removes (Courtsite Web Solutions Sdn. Bhd., 2024b). We first read this as a choice between the theories. Working through it, we found they answer different questions. Deontology sets what Courtsite must never do: mislead users about their remedies, or keep payment for a booking that failed. Utilitarianism then sets the rules inside those limits, such as how long a cancellation window should be. Our recommendations in Section 6 follow this order.

### 5.3 How Our View Changed Since Part 1

Two findings made us more cautious than we were in Part 1. First, some wording we read as deceptive is legally required. Malaysia's Personal Data Protection Act 2010 (s. 7) obliges a privacy notice to state whether supplying data is voluntary or obligatory, and the consequence of not supplying it. Courtsite's "optional" clause follows that template. Bundling marketing with booking is still unfair, but we learned that legal compliance and honest communication are separate tests. Second, Nissenbaum's (1996) "many hands" problem describes the safety gap better than our Part 1 framing did: Courtsite, venue owners and users each control part of the risk. Following Helberger, Pierson and Poell (2018), the realistic goal is not to make Courtsite liable for every venue floor, but to give each party the information and tools to carry its share.

### 5.4 Limits of Our Analysis

Our evidence comes from outside the system: published policies, our own walkthrough and public reviews. We cannot see how often payments fail or how complaints are handled internally, and Courtsite did not reply to our enquiry (Appendix A). Our conclusions are therefore about Courtsite's design and wording, not about the intentions of the people who built it.

## References

Association for Computing Machinery. (1999). *Software engineering code of ethics and professional practice (Version 5.2)*. https://www.acm.org/code-of-ethics/software-engineering-code

Courtsite Web Solutions Sdn. Bhd. (2024b, August). *Terms of use*. Courtsite. https://www.courtsite.my/terms/service

Helberger, N., Pierson, J., & Poell, T. (2018). Governing online platforms: From contested to cooperative responsibility. *The Information Society*, *34*(1), 1–14. https://doi.org/10.1080/01972243.2017.1391913

Nissenbaum, H. (1996). Accountability in a computerized society. *Science and Engineering Ethics*, *2*(1), 25–42.

Personal Data Protection Act 2010 (Malaysia), Act 709.
