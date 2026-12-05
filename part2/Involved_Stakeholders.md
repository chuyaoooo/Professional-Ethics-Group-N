## 2. Involved Stakeholders

Courtsite's design and policies affect people who use it and some who never do. For each group, we identify the practices from Part 1 that affect them and the evidence.

### 2.1 Direct Users

Players and organisers aged 18 and over create accounts to book and pay for courts upfront (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 2–3). Four practices affect them:

* **Data required to book (Issue 1):** although Privacy Policy Clause 5 calls personal data "optional", checkout requires an account (Figure A1), and signing up accepts both policies, including marketing, with no separate choice (Figure A2; Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 3, 5–6).
* **Financial risk (Issue 3):** bookings are final once confirmed, as checkout states (Figure A6). The only refund exception, a "technical glitch", is undefined and sits beside a disclaimer for internet delays (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12), so a user whose payment fails has no clear route to a refund.
* **Safety risk (Issue 4):** users choose venues from Courtsite's listings but "bear all risk" for facility defects and waive claims for injury (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 11, 13).
* **Terms changes and termination (Issue 5):** users are bound by amendments they may never see and can lose their account without notice or compensation, even with paid bookings (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 21).

### 2.2 Operating Company

Courtsite Web Solutions Sdn. Bhd. benefits from its intermediary position, since its Terms limit refunds, support obligations and safety warranties (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 6, 10–11, 13). However, its August 2024 Privacy Policy still uses the old term "data user" and predates the 2024 amendments to Malaysia's data protection law (Act A1727), which introduced data controller and processor duties and mandatory breach notification (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 1, 4).

### 2.3 Developers and Technical Staff

Engineers build the features at the centre of our issues: the sign-up flow that bundles consent (Figure A2), the terms pages and the payment flow. Management sets the policies behind them, so the SE Code mainly asks engineers to identify and report concerns (ACM, 1999, Clauses 1.02, 2.07, 3.12). Engineers also hold the payment logs needed to decide whether a failed FPX or e-wallet payment counts as a "technical glitch" (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12).

### 2.4 Partner Centres and Their Staff

Venues gain from upfront payment, which reduces no-shows, but Clauses 1, 5, 6 and 13 send complaints and rescheduling requests to them (Courtsite Web Solutions Sdn. Bhd., 2024b). Each venue sets its own refund and rescheduling rules (Figure A7), and front-desk staff may field complaints about payments they cannot see. Because Courtsite disclaims safety oversight (Clauses 11, 13), venue owners and maintenance staff carry responsibility for court hazards. Privacy Policy Clause 3 also passes users' contact details to venues for "customer management procedures" (Courtsite Web Solutions Sdn. Bhd., 2024a), placing data-protection duties on small halls that may have no dedicated IT staff.

### 2.5 Indirect Stakeholders

Three groups are affected without ever creating an account:

* **Teammates, accompanying players and minors:** organisers may book for groups that include under-18s, who cannot register (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 3). Courtsite assumes "without independent verification" that these people consented to their data being processed (Courtsite Web Solutions Sdn. Bhd., 2024a, Clause 1), and Clause 13 excludes liability for injury to "any person for whom you have made the Booking for" (Courtsite Web Solutions Sdn. Bhd., 2024b). Such a waiver may not be enforceable against people who never agreed to it; the concern is whether they receive any privacy notice or safety information at all.
* **Digitally excluded residents:** where a venue relies on Courtsite, booking needs an online account (Figure A1) and online payment, which can shut out older, unbanked or less digitally confident players.
* **Insurers and regulators:** Courtsite's disclaimers blur who is responsible when a player is injured or a venue mishandles data, complicating insurance claims and the work of Malaysia's Personal Data Protection Commissioner (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 10, 13; Act A1727).

### 2.6 Summary of Stakeholder Impacts

**Table 2.1: Stakeholders, affecting practices and evidence**

| Stakeholder | Category | Practices affecting them | Main effect | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Direct users** | Primary | Account required to book; bundled consent; no-refund checkout; injury waiver; silent terms changes | Little real choice over data; losses when payments fail; injury risk without recourse; sudden termination | Figures A1, A2, A6; Privacy Policy Cl. 3, 5–6; ToS Cl. 1, 5, 11–13, 21 |
| **Courtsite Web Solutions Sdn. Bhd.** | Primary | Intermediary disclaimers; cross-border transfers; August 2024 privacy notice | Short-term protection from liability against regulatory and trust risk | ToS Cl. 1, 10–11, 13; Privacy Policy Cl. 1, 4; Act A1727 |
| **Developers** | Primary | Sign-up flow; terms pages; payment flow | Tension between employer decisions and SE Code duties; deciding what counts as a "glitch" | Figure A2; ToS Cl. 5, 12; SE Code 1.02, 2.07, 3.12 |
| **Partner Centres and staff** | Primary (partners and workers) | Upfront payment; complaints sent to venues; shared customer data; safety responsibility | Fewer no-shows, but complaint handling, safety liability and data-protection duties | Figure A7; ToS Cl. 1, 5, 6, 11, 13; Privacy Policy Cl. 3 |
| **Teammates and minors** | Indirect | Assumed consent; injury waiver for people booked for; 18+ account rule | Data processed and injury claims waived without their agreement | Privacy Policy Cl. 1; ToS Cl. 3, 13 |
| **Digitally excluded residents** | Indirect | Account and online payment required | Harder access to local courts | Figure A1 |
| **Insurers and regulators** | Indirect | Disclaimers; indemnity; third-party data sharing | Unclear accountability after injuries or data breaches | ToS Cl. 10, 13; Privacy Policy Cl. 4; Act A1727 |

## References

Association for Computing Machinery. (1999). *Software engineering code of ethics and professional practice (Version 5.2)*. https://www.acm.org/code-of-ethics/software-engineering-code

Courtsite Web Solutions Sdn. Bhd. (2024a, August). *Privacy policy: Personal data protection notification and consent for users*. Courtsite. https://www.courtsite.my/terms/privacy

Courtsite Web Solutions Sdn. Bhd. (2024b, August). *Terms of use*. Courtsite. https://www.courtsite.my/terms/service

Personal Data Protection (Amendment) Act 2024 (Malaysia), Act A1727.
