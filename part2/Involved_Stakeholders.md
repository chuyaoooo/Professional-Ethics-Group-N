## 2. Involved Stakeholders

Because Courtsite mediates commercial transactions and physical facility access across independent sports venues, its software architecture and legal policies affect both active platform users and indirect non-users. Identifying every stakeholder group clarifies how the system redistributes privacy exposure, financial risk, and physical safety accountability.

### 2.1 Direct Users (Recreational Athletes and Team Organizers)

Direct users are individuals aged 18 and above who create accounts to browse courts and pay booking fees upfront (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 2–3). Five practices identified in our investigation directly impact them:

* **Data-Gated Access and Pre-Consent Tracking:** While Privacy Policy Clause 5 labels data disclosure "optional," our comparative no-data walkthrough confirmed that logged-out visitors cannot complete a booking without submitting personal details and accepting bundled commercial processing, including direct marketing (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 3, 5–6). Browser developer-tool logs further show third-party telemetry executing before users interact with any consent prompt.
* **Asymmetric Financial Harm and Missing Dispute Controls:** Bookings are immediately "confirmed and final" and non-refundable except for user-faultless "technical glitches," yet Clause 12 disclaims internet and communication delays (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12). Dashboard inspection confirms no self-service cancellation or dispute workflow exists, exposing users to unrecovered losses during payment timeouts or emergencies.
* **Uncompensated Safety Risk:** Despite relying on Courtsite's venue listings to select safe playing environments, users must bear "all risk" for facility defects and waive all claims against Courtsite for physical injury or property loss (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 11, 13).
* **Silent Policy Changes and Account Forfeiture:** Users are bound automatically to unannounced terms amendments upon continued use and face arbitrary account termination without notice or compensation, even while holding paid bookings (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 21).

### 2.2 Operating Company (Courtsite Web Solutions Sdn. Bhd.)

As platform owner, Courtsite benefits financially from an intermediary shield that minimizes support staffing, refund outlays, and physical safety warranties (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 6, 10–11, 13). However, these same practices create long-term legal and reputational exposure. Maintaining an August 2024 Privacy Policy that still classifies the company as a "data user" while transferring data across borders exposes Courtsite to compliance gaps under Malaysia's *Personal Data Protection (Amendment) Act 2024* (Act A1727), which reclassified organizations as "data controllers," introduced direct processor security duties, and mandated breach notifications (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 1, 4). Furthermore, documented user frustration over rigid refunds and venue-quality mismatches erodes repeat marketplace trust.

### 2.3 Software Developers and Technical Staff

Courtsite's engineering team builds and maintains the single-page web application, payment-gateway integrations, analytics instrumentation, and legal-policy templates. Developers face acute professional tension when implementing business-driven dark patterns—such as bundled clickwrap sign-up flows, silent static terms pages lacking version changelogs, and rigid checkout state machines without automated payment-timeout rollbacks (ACM, 1999, Clauses 1.02, 3.12). Because Clause 5 restricts refunds strictly to proven "technical glitches," developers also sit at the center of diagnostic accountability whenever asynchronous FPX or e-wallet callbacks fail (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12).

### 2.4 Business Partners, Venue Owners, and Operational Staff

Independent Partner Centres, their front-desk receptionists, and facility maintenance workers experience mixed impacts:

* **Revenue Stability vs. Dispute Offloading:** Upfront non-refundable payments curb last-minute no-shows, stabilizing cash flow. Conversely, Clauses 1, 5, 6, and 13 force Partner Centres to absorb 100% of customer complaints, facility warranties, and rescheduling negotiations directly (Courtsite Web Solutions Sdn. Bhd., 2024b). Front-desk staff may also face customer complaints arising from payment problems or refund restrictions. Where staff have limited visibility over platform-controlled transactions, resolving these disputes may require additional coordination with Courtsite, increasing their operational burden.
* **Safety Accountability and Data Custodianship:** Because Courtsite disclaims physical safety oversight (Clauses 11, 13), venue owners and maintenance workers carry sole operational and legal exposure for court hazards such as slippery flooring, faded lines, or faulty lighting. Simultaneously, Privacy Policy Clause 3 transmits user contact records to Partner Centres for "customer management procedures" (Courtsite Web Solutions Sdn. Bhd., 2024a), placing PDPA data-security duties onto small sports halls that rarely employ dedicated IT security staff.

### 2.5 Indirect Stakeholders (Non-Users Affected by the System)

Three groups who never register accounts on Courtsite are materially affected by its architecture and legal clauses:

* **Invited Teammates, Accompanying Players, and Minors (<18):** Team organizers and parents regularly book courts for groups including minors barred from creating accounts (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 3). Privacy Policy Clause 1 states Courtsite will "assume, without independent verification," that consent was obtained for any third-party personal data disclosed (Courtsite Web Solutions Sdn. Bhd., 2024a, Clause 1), while Terms Clause 13 waives Courtsite's liability for injury or damage caused "to any person for whom you have made the Booking for" (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 13). These provisions raise ethical concerns for non-users who may be affected by bookings without directly reviewing the platform's terms. However, the presence of a liability disclaimer does not necessarily establish that it is legally enforceable against individuals who did not agree to it. The key concern is whether adequate privacy information and safety protections are provided to everyone affected by the booking.
* **Digitally Excluded Community Members:** As local sports complexes adopt Courtsite as their primary booking channel, older residents, low-digital-literacy individuals, and cash-reliant or unbanked players lose equitable access to neighborhood recreational facilities because our walkthrough confirmed checkout requires online registration and cashless digital payment.
* **Insurers and Regulatory Bodies:** When physical injuries occur at unsafe Partner Centres or personal data is mishandled downstream by small venues, ambiguity created by Courtsite's intermediary disclaimers complicates liability attribution for personal-accident insurers and Malaysia's Personal Data Protection Commissioner (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 10, 13; Personal Data Protection (Amendment) Act 2024).

### 2.6 Summary of Stakeholder Impacts

| Stakeholder Group | Category | Linked Courtsite Feature / Clause | Primary Ethical Effect | Supporting Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Direct Users** | Primary | Data-gated booking; bundled consent; non-refundable checkout; injury waivers; silent ToS changes | Loss of consent autonomy; asymmetric financial loss; uncompensated injury risk; sudden termination | Privacy Policy Cl. 1, 3, 5–6; ToS Cl. 1, 5, 11–13, 21; live no-data test & DevTools audit |
| **Courtsite Web Solutions Sdn. Bhd.** | Primary | Intermediary liability shield; cross-border data transfers; legacy August 2024 privacy notice | Short-term liability insulation vs. PDPA 2024 regulatory exposure and trust erosion | ToS Cl. 1, 10–11, 13; Privacy Policy Cl. 1, 4; Act A1727 comparison |
| **Software Developers** | Primary | Clickwrap UI; pre-consent analytics; static ToS page; non-reversible checkout workflow | Moral tension between employer directives and SE Code duties; payment-glitch diagnostic burden | Client-side DevTools inspection; booking dashboard walkthrough; ToS Cl. 5, 12 |
| **Partner Centres, Front-Desk & Maintenance Staff** | Primary (Partners / Workers) | Upfront payment collection; direct-complaint offloading; shared customer lists; sole safety warranty | Lower no-shows, but full exposure to payment conflict, facility-injury liability, and PDPA storage risk | ToS Cl. 1, 5, 6, 11, 13; Privacy Policy Cl. 3; customer reviews citing facility defects |
| **Invited Players & Minors (<18)** | Indirect | Unverified third-party data assumption; extended injury liability waivers; 18+ account bar | Personal data ingested and injury recourse waived without independent notice or consent | Privacy Policy Cl. 1 (para. 2); ToS Cl. 3, 13; booking walkthrough |
| **Digitally Excluded Residents** | Indirect | Mandatory account registration and cashless-only checkout | Exclusion of elderly, unbanked, or low-digital-literacy residents from digitized sports halls | Logged-out walkthrough confirming no offline or cash-on-arrival booking flow |
| **Insurers & Regulators** | Indirect | Broad indemnification, intermediary disclaimers, and third-party data sharing | Blurred accountability during injury claims and multi-party data breaches | ToS Cl. 10, 13; Privacy Policy Cl. 4; Act A1727 |

## Reference

Association for Computing Machinery. (1999). *Software engineering code of ethics and professional practice (Version 5.2)*. https://www.acm.org/code-of-ethics/software-engineering-code

Courtsite Web Solutions Sdn. Bhd. (2024a, August). *Privacy policy: Personal data protection notification and consent for users*. Courtsite. https://www.courtsite.my/terms/privacy

Courtsite Web Solutions Sdn. Bhd. (2024b, August). *Terms of use*. Courtsite. https://www.courtsite.my/terms/service

Personal Data Protection (Amendment) Act 2024 (Malaysia), Act A1727.
