# COMP3041 Professional Ethics – Part 2 Report

**System Reviewed:** Courtsite (`https://www.courtsite.my`)

**Module:** COMP3041 Professional Ethics, Autumn 2026/2027

**Module Convenor:** Dr. Nabil El Ioini

**Group:** Group N

**Submission Date:** 10 December 2026

**Group Members:**

* Chu Yao Ang (20609983)
* Sean Jiet Lun Chew (20505065)
* Ihfaz Hussain Chowdhury (20703088)
* Dhiren Harindu Purasinghe (20604846)
* Shuen Xian Tan (20612945)

## 1. Introduction

**Courtsite** (`https://www.courtsite.my`), operated by Courtsite Web Solutions Sdn. Bhd. (2024b), is a Malaysian web-based software-as-a-service (SaaS) reservation and payment platform. Operating as a multi-sided business-to-business-to-consumer (B2B2C) marketplace, it connects recreational players with independent local sports venues—"Partner Centres"—to browse real-time availability, reserve courts, and pay online (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 2, 5).

The platform serves two primary audiences. On the consumer side, it targets players and team organisers aged 18 and over seeking a faster alternative to manual phone or walk-in bookings (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 3). On the commercial side, it serves independent badminton, pickleball, and futsal halls that rely on its infrastructure to manage scheduling and upfront cashless payments (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 2, 5).

Within the wider technology landscape, Courtsite shows how niche vertical SaaS platforms act as digital gatekeepers to physical community spaces. Although no prior academic studies audit Courtsite itself, its intermediary model mirrors widely researched platforms such as Uber and Airbnb, which capture transaction value while positioning themselves as neutral conduits to deflect safety and service liability (Filatova-Bilous, 2021). Comparing Courtsite with Playtomic—an international sports-booking platform that supports venue-configured in-app cancellations and refunds (Playtomic, 2026a, 2026b)—shows that less restrictive payment arrangements are technically feasible, even allowing for differences in business models.

Building on our Part 1 proposal and new first-hand empirical tests, this report expands our four initial concerns into five distinct issues by separating bundled consent from third-party data handling and adding unilateral policy changes and digital exclusion. It maps direct and indirect stakeholders, evaluates each issue against the ACM/IEEE-CS Software Engineering Code of Ethics (Association for Computing Machinery [ACM], 1999), applies Kantian Deontology and Rule Utilitarianism where the Code reaches its limits, reflects on conflicting insights, and proposes practical recommendations.

## 2. Involved Stakeholders

Courtsite's design and policies affect people who use the platform directly and others who never create an account. For each group, we identify the relevant practices and supporting evidence.

### 2.1 Direct Users

Players and organisers aged 18 and over register accounts to book and pay for courts upfront (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 2–3). Four practices affect them directly:

* **Data required to book (Issue 1):** Although Privacy Policy Clause 5 calls providing data "optional", checkout requires an account (Figure 3.2), and signing up accepts both policies—including marketing—with no separate opt-out (Figure 3.3; Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 3, 5–6).
* **Financial risk (Issue 3):** Confirmed bookings are final, as stated at checkout (Figure 3.7). The sole refund exception—a "technical glitch"—is undefined and sits beside a disclaimer for internet delays (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12), leaving users with no clear refund route when a payment fails.
* **Safety risk (Issue 4):** Users select venues from Courtsite's listings yet "bear all risk" for facility defects and waive injury claims against Courtsite (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 11, 13).
* **Terms changes and termination (Issue 5):** Users are bound by amendments effective on posting and can lose account access without notice or compensation, even while holding paid bookings (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 21).

### 2.2 Operating Company

Courtsite Web Solutions Sdn. Bhd. benefits from its intermediary framing, which limits refunds, support duties, and facility warranties (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 6, 10–11, 13). However, its August 2024 Privacy Policy still uses the legacy term "data user" and predates Malaysia's Personal Data Protection (Amendment) Act 2024, which introduced data controller and processor duties alongside mandatory breach notification (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 1, 4).

### 2.3 Developers and Technical Staff

Engineers build the sign-up flow that bundles consent (Figure 3.3), the static terms pages, and the payment workflow. Because management sets the underlying commercial rules, the SE Code mainly directs engineers to identify and report ethical concerns (ACM, 1999, Clauses 1.02, 2.07, 3.12). Developers also hold the transaction logs needed to determine whether a failed FPX or e-wallet payment qualifies as a "technical glitch" (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12).

### 2.4 Partner Centres and Their Staff

Venues gain from upfront payment, which curbs no-shows, yet Clauses 1, 5, 6, and 13 route complaints, warranties, and rescheduling requests directly to them (Courtsite Web Solutions Sdn. Bhd., 2024b). Venues set their own rescheduling rules (Figure 3.9), and front-desk staff must field payment complaints they cannot inspect. Because Courtsite disclaims safety oversight (Clauses 11, 13), venue owners and maintenance staff carry full responsibility for court hazards. Privacy Policy Clause 3 also transfers user contact details to venues for "customer management procedures" (Courtsite Web Solutions Sdn. Bhd., 2024a), placing data-protection duties on small halls without dedicated IT staff.

### 2.5 Indirect Stakeholders

Three non-user groups are affected without ever registering:

* **Teammates, accompanying players, and minors:** Organisers frequently book for groups including under-18s, who cannot create accounts (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 3). Courtsite assumes "without independent verification" that third parties consented to data processing (Courtsite Web Solutions Sdn. Bhd., 2024a, Clause 1), and Clause 13 excludes injury liability for "any person for whom you have made the Booking for" (Courtsite Web Solutions Sdn. Bhd., 2024b). Even if unenforceable against non-signatories, these clauses bypass privacy notice and safety disclosure entirely.
* **Digitally excluded residents:** Where venues rely on Courtsite, mandatory online accounts (Figure 3.2) and cashless payment exclude older, unbanked, or less digitally confident players.
* **Insurers and regulators:** Broad disclaimers and multi-party data sharing obscure accountability after physical injuries or data breaches, complicating insurance claims and enforcement by Malaysia's Personal Data Protection Commissioner (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 10, 13; Personal Data Protection (Amendment) Act 2024).

### 2.6 Summary of Stakeholder Impacts

**Table 2.1: Stakeholders, affecting practices, and evidence**

| Stakeholder | Category | Practices affecting them | Main effect | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Direct users** | Primary | Account required to book; bundled consent; no-refund checkout; injury waiver; silent terms changes | Little real choice over data; losses when payments fail; injury risk without recourse; sudden termination | Figures 3.2, 3.3, 3.7; Privacy Policy Cl. 3, 5–6; ToS Cl. 1, 5, 11–13, 21 |
| **Courtsite Web Solutions Sdn. Bhd.** | Primary | Intermediary disclaimers; cross-border transfers; August 2024 privacy notice | Short-term protection from liability against regulatory and trust risk | ToS Cl. 1, 10–11, 13; Privacy Policy Cl. 1, 4; Personal Data Protection (Amendment) Act 2024 |
| **Developers** | Primary | Sign-up flow; terms pages; payment flow | Tension between employer decisions and SE Code duties; deciding what counts as a "glitch" | Figure 3.3; ToS Cl. 5, 12; SE Code 1.02, 2.07, 3.12 |
| **Partner Centres and staff** | Primary (partners and workers) | Upfront payment; complaints sent to venues; shared customer data; safety responsibility | Fewer no-shows, but complaint handling, safety liability, and data-protection duties | Figure 3.9; ToS Cl. 1, 5, 6, 11, 13; Privacy Policy Cl. 3 |
| **Teammates and minors** | Indirect | Assumed consent; injury waiver for people booked for; 18+ account rule | Data processed and injury claims waived without their agreement | Privacy Policy Cl. 1; ToS Cl. 3, 13 |
| **Digitally excluded residents** | Indirect | Account and online payment required | Harder access to local courts | Figure 3.2 |
| **Insurers and regulators** | Indirect | Disclaimers; indemnity; third-party data sharing | Unclear accountability after injuries or data breaches | ToS Cl. 10, 13; Privacy Policy Cl. 4; Personal Data Protection (Amendment) Act 2024 |

## 3. Analysis of Ethical Issues Using the SE Code of Ethics

### 3.1 Method and Comparison Baseline

We audited `https://www.courtsite.my` between 29 November and 9 December 2026 in clean incognito sessions of a Chromium-based browser (version 158.0.8127.92), comparing logged-out and registered use, inspecting cookies and network traffic in DevTools, walking through registration and checkout, and auditing both legal policies clause by clause. Screenshots (Figures 3.1–3.10) appear inline where discussed. To assess whether Courtsite's rules are unavoidable industry norms, we benchmarked them against Playtomic's published help documentation (Table 3.1).

**Table 3.1: Courtsite compared with Playtomic**

| Dimension | Courtsite | Playtomic |
| :--- | :--- | :--- |
| **Cancellation and refunds** | No refund or cancellation once a booking is confirmed, stated at checkout (Figure 3.7); rescheduling set by each venue (Figures 3.7, 3.9); refunds only for a "technical glitch" (ToS Cl. 5) | Users can cancel in the app within each club's cancellation window and are refunded to their payment method or club wallet (Playtomic, 2026a, 2026b) |
| **Venue information and support** | Venue policies and amenities on each venue page (Figure 3.9); email and WhatsApp support (Figure 3.10); all facility warranties and injury liability disclaimed (ToS Cl. 11, 13) | Venue policies shown before booking; Customer Care escalation forms (Playtomic, 2026a) |

### 3.2 Issue 1: Bundled Consent and Undisclosed Telemetry

* **Claim:** Courtsite **diverges from** Clauses **1.06** (avoid deception in public statements) and **3.12** (respect the privacy of those affected) by calling personal data "optional" while conditioning booking access on bundled processing, including marketing, and loading undisclosed third-party telemetry on initial visits (ACM, 1999).
* **Evidence:** Privacy Policy Clause 5 calls supplying personal data "optional", yet warns that refusing Clause 3 purposes—which bundle payments with "direct marketing", "benchmarking", and "statistical purposes"—"will" stop service delivery, while Clause 6 applies the same penalty if users later limit processing (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 3, 5, 6). Our empirical comparison (Table 3.2) confirmed that logged-out visitors can browse venues (Figure 3.1) but hit a login gate at checkout (Figure 3.2). Clicking "Sign Up" accepts both policies without a checkbox or marketing opt-out (Figure 3.3), and profile setup mandates a name and phone number (Figure 3.4), resolving the three questions left open in Part 1.

**Table 3.2: Logged-out versus registered use**

| Stage | Logged out | Registered | Gap observed |
| :--- | :--- | :--- | :--- |
| **Browsing venues** | Venue details, photos and slots load without personal data (Figure 3.1) | Same, plus booking history | No advertising cookies (e.g. `_ga`) were set—only Cloudflare's `cf_clearance` security cookie—but DevTools recorded third-party monitoring requests (`beacon.min.js` and Sentry telemetry) on first load with no notice (Figures 3.5–3.6) |
| **Checkout** | Blocked by a login prompt (Figure 3.2) | Proceeds to payment | "Optional" data is required for the platform's core purpose |
| **Registration** | Required fields block submission (Figure 3.4) | Name, email and phone required; clicking "Sign Up" accepts both policies (Figures 3.3–3.4) | No way to give booking data while declining marketing |

![Figure 3.1 – Venue loading before login](figures/A8_venue_loading.png)

**Figure 3.1.** Venue information accessible before login (captured in incognito mode).

![Figure 3.2 – Registration prompt](figures/A1_registration_prompt.png)

**Figure 3.2.** Registration requirement before booking (captured 3 December 2026).

![Figure 3.3 – Sign-up process](figures/A2_signup_policy.png)

**Figure 3.3.** Sign-up process linking account creation with agreement to platform policies without a separate consent checkbox or marketing opt-out (captured 3 December 2026).

![Figure 3.4 – Profile setup](figures/A3_profile_setup.png)

**Figure 3.4.** Profile completion requiring name and telephone number, while date of birth, gender, and postcode remain optional (captured 3 December 2026).

![Figure 3.5 – Cloudflare beacon script in DevTools](figures/A9_devtools_beacon.png)

**Figure 3.5.** Cloudflare Real User Monitoring script (`beacon.min.js`) loading with status 200 on initial logged-out visit (captured 9 December 2026).

![Figure 3.6 – Sentry telemetry requests in DevTools](figures/A10_devtools_sentry.png)

**Figure 3.6.** Seven Sentry `envelope` telemetry requests firing with status 200 during initial logged-out browsing without visitor disclosure (captured 9 December 2026).

* **Reasoning:** Because users cannot book a court without accepting marketing, calling data disclosure "optional" is misleading under Clause 1.06. Solove (2013) shows notice-and-consent breaks down under take-it-or-leave-it terms, and Obar and Oeldorf-Hirsch (2020) found 98% of participants missed invasive sharing clauses when clicking through sign-up agreements. HCI research treats bundled opt-ins as dark patterns that manufacture compliance rather than genuine choice (Gray et al., 2018; Nouwens et al., 2020), while silent telemetry to unnamed providers weakens transparency. Clause 3.12 requires separating optional marketing and disclosing external processors architecturally.
* **Counterpoint:** Courtsite **partially meets** these clauses by publishing a bilingual Privacy Policy, pledging not to "sell, rent or trade" data, and allowing logged-out browsing (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 4, 6; Figure 3.1). DevTools also confirmed initial browsing set only Cloudflare's `cf_clearance` security cookie rather than advertising cookies, and that `beacon.min.js` and Sentry (Figures 3.5–3.6) are performance and error-monitoring tools rather than ad trackers—though visitors are never informed of them. Similarly, "private" phone numbers on profile setup (Figure 3.4) only hide numbers from other users, as Clause 4 still permits sharing them with partners and vendors.

### 3.3 Issue 2: Third-Party Data and Over-Collection

* **Claim:** Courtsite **diverges from** Clauses **3.12** and **3.13** (use only accurate data obtained lawfully and ethically, and only as authorised) by claiming open-ended data categories and assuming consent for non-users (ACM, 1999).
* **Evidence:** Privacy Policy Clause 1 permits collecting "name, gender, date of birth, photographs or other images", booking records, and "any such information as we deem necessary or appropriate from time to time". For third-party details, Courtsite "shall assume, without independent verification, that you have obtained such individual's consent". Clause 4 allows cross-border transfers to overseas vendors, affiliates, and marketing partners without naming recipients, countries, or safeguards (Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 1, 4). Our walkthrough confirmed no verification prompt or privacy notice is sent to accompanying players.
* **Reasoning:** Clause 3.12 protects everyone affected by software, including non-registered teammates and minors. Shifting consent verification onto casual organisers through a legal assumption conflicts with Clause 3.13, because data is ingested without verifying authorisation. The catch-all category also undermines data minimisation and the Personal Data Protection (Amendment) Act 2024. Cross-border transfer—Issue 4 in our Part 1 proposal—is a common sector weakness: Guo and Chen (2026) audited 286 sports and health apps and found international transfers were the least transparently disclosed policy area.
* **Counterpoint:** In practice, Courtsite collects less than its policy claims: gender, date of birth, and postcode are optional during setup (Figure 3.4), so it **partially meets** Clause 3.12 on minimisation, and **partially meets** Clause 3.14 by inviting users to correct inaccurate data (Courtsite Web Solutions Sdn. Bhd., 2024a, Clause 2). Requiring every teammate to register would add friction, but headcount-only bookings or opt-in invite links would protect non-users smoothly.

### 3.4 Issue 3: Financial Risk Placed on Users

* **Claim:** Courtsite **diverges from** Clauses **1.02** (moderate stakeholder interests with the public good) and **1.03** (software should not diminish quality of life), and **partially meets** Clause **1.06**, by placing nearly all financial risk on users while leaving its sole refund exception ambiguous (ACM, 1999).
* **Evidence:**
  1. **An unclear refund exception.** Terms Clause 5 bars refunds "except in circumstances where there is an occurrence of a technical glitch at no fault of the User", yet Clause 12 disclaims liability for "limitations, delays and other problems inherent in the use of Internet and electronic communications" (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 5, 12). Whether an unconfirmed payment counts as a "glitch" is undefined, and users lack backend logs to prove fault.
  2. **Intermediary framing.** Clauses 1 and 5 state Courtsite's role is "merely to link" users and that it "does not own, sell or resell" bookings, even though it runs checkout, collects upfront fees, and enforces the no-refund rule (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 5).
  3. **Few post-payment controls.** Checkout states there is "no refund or cancellation allowed after booking is confirmed" (Figure 3.7), while venue-set rescheduling policies required 48 hours' or three days' notice (Figures 3.7, 3.9). Post-booking, we found no self-service cancellation or payment-dispute button, and help pages state even the billing name on an invoice cannot be revised after payment (Figure 3.8). Playtomic, by contrast, allows in-app cancellation within club windows and issues automatic refunds (Playtomic, 2026a, 2026b).

![Figure 3.7 – Cancellation and refund restrictions disclosed before payment](figures/A6_cancellation_refund.png)

**Figure 3.7.** Cancellation and refund restrictions communicated before payment confirmation (captured 3 December 2026).

![Figure 3.8 – Inability to revise billing name after booking](figures/A5_billing_name.png)

**Figure 3.8.** Help documentation confirming users cannot revise the billing name after completing payment (captured 3 December 2026).

* **Reasoning:** Mathur et al. (2019) and Gray et al. (2018) classify *obstruction*—easy payment paired with difficult exit or dispute—as a dark pattern. Luguri and Strahilevitz (2021) show subtle dark patterns strongly sway consumer choices, with less-educated users most vulnerable to the Clause 5/12 gap. Leaving an unclear remedy with no dispute route harms user welfare (Clause 1.03) and favours platform cost avoidance over fairness (Clause 1.02) (Radin, 2013).
* **Counterpoint:** Courtsite **partially meets** Clause 1.06 because the no-refund rule appears clearly before payment rather than hidden in fine print (Figure 3.7). Upfront payment curbs no-shows, and Clause 13 caps claims at fees paid rather than excluding recovery entirely (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 13). Still, Playtomic proves venue revenue can be protected without leaving users stranded when payments fail.

### 3.5 Issue 4: The Gap Between Venue Promotion and Safety Responsibility

* **Claim:** Courtsite **diverges from** Clauses **1.03** and **1.04** (disclose actual or potential danger to users or the public) by curating venues for confident online booking while disclaiming all responsibility for physical safety (ACM, 1999).
* **Evidence:** Venue pages display photos, addresses, court counts, amenities, and house rules covering refunds, rescheduling, and theft, but no safety standards, inspection criteria, or known hazards (Figure 3.9). Terms Clause 11 disclaims all warranties over Partner Centre facilities and assigns "all risk" to users with "no recourse to Courtsite". Clause 13 waives liability for "any loss, damage or injury" to the user "or to any person for whom you have made the Booking for", and Clause 6 sends complaints to the venue (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 6, 11, 13). General email and WhatsApp support runs 9am–10pm (Figure 3.10), but no hazard-reporting workflow exists, and our legal enquiry went unanswered (Appendix A).

![Figure 3.9 – Venue-specific court policies and available safety information](figures/A7_venue_policies.png)

**Figure 3.9.** Venue-specific court policies and amenities displayed without safety standards, inspection criteria, or known hazards (captured 3 December 2026).

![Figure 3.10 – Customer support channels](figures/A4_customer_support.png)

**Figure 3.10.** Customer support channels offering email and daily WhatsApp live chat from 9:00 am to 10:00 pm, with no dedicated safety-hazard reporting form (captured 3 December 2026).

* **Reasoning:** This illustrates Nissenbaum's (1996) "many hands" problem, where split roles dissolve accountability; Clauses 6, 11, and 13 formalise that split by redirecting every safety claim to venues. Because Courtsite curates listings and collects payment upfront, users reasonably expect baseline safety diligence, and Filatova-Bilous (2021) argues controlling platforms should not escape duty of care once alerted to unsafe suppliers. Without hazard reporting, defects noticed by one group stay hidden from incoming players (undermining Clause 1.04), while waiving injury claims for non-signing teammates and minors (Clause 13) conflicts with Clause 1.03.
* **Counterpoint:** Courtsite neither owns nor inspects independent halls, and strict liability for sudden maintenance failures could make a small local SaaS unviable. It **partially meets** expectations by displaying venue policies, running general support, and keeping slot availability current (Courtsite Web Solutions Sdn. Bhd., 2024b, Clause 11; Figures 3.9–3.10). Under Helberger et al.'s (2018) cooperative responsibility framework, Courtsite need not guarantee every floor, but it should provide safety disclosures and hazard-reporting tools so venues and players can carry their share.

### 3.6 Issue 5: Unilateral Terms Changes, Termination and Digital Exclusion

* **Claim:** Courtsite **diverges from** Clauses **1.06** and **1.07** (consider economic disadvantage and factors limiting access) through silent terms changes, uncompensated termination, unequal notice rules, and cashless-only booking (ACM, 1999).
* **Evidence:** Terms Clause 1 permits amendments "at any time", effective on posting, treating continued use "whether or not reviewed by you" as agreement. Clause 21 allows account suspension or termination "at any time, without notice... for any reason" with no duty to compensate. Under Clause 14, Courtsite's emails count as received after one hour, whereas users must write by registered post (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 14, 21). Both policy pages displayed only "(Updated August 2024)" with no changelog or re-acceptance prompt, and checkout accepted cashless payments only.
* **Reasoning:** Because only one or two in 1,000 shoppers read standard contracts (Bakos et al., 2014), expecting players to re-check a legal URL before every booking turns agreement into a legal fiction (Radin, 2013). Unannounced edits also mean players who paid under earlier terms become silently bound by stricter rules simply by viewing an existing booking. Pairing silent amendments (Clause 1), uncompensated termination (Clause 21), and registered-post barriers (Clause 14) erodes procedural fairness (Clause 1.06), while cashless-only booking excludes older and unbanked residents (Clause 1.07).
* **Counterpoint:** Courtsite **partially meets** operational duties by reserving security maintenance windows under Clause 21 and enforcing an 18+ account threshold aligned with Malaysian contract law (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 3, 21), neither of which requires unannounced edits or forfeiting prepaid bookings.

### 3.7 Summary of SE Code Assessment

**Table 3.3: Summary of SE Code verdicts**

| Issue | Clauses | Verdict | Key finding |
| :--- | :--- | :--- | :--- |
| **1. Bundled consent** | 1.06, 3.12 | **Diverges**; partially meets (bilingual notice, no ad cookies on load, browsing without an account) | Checkout requires an account; sign-up accepts both policies with no marketing opt-out (Figures 3.1–3.4); undisclosed monitoring telemetry (`beacon.min.js`, Sentry) loaded on first visit (Figures 3.5–3.6) |
| **2. Third-party data** | 3.12, 3.13, 3.14 | **Diverges**; partially meets 3.12 (optional demographic fields) and 3.14 | Consent assumed for teammates and minors; policy permits broad data, but demographic fields are optional (Figure 3.4) |
| **3. Financial risk** | 1.02, 1.03, 1.06 | **Diverges** on 1.02 and 1.03; **partially meets** 1.06 | No-refund rule shown at checkout (Figure 3.7), but the "technical glitch" exception is unclear and there is no dispute route |
| **4. Safety gap** | 1.03, 1.04 | **Diverges**; partially meets (venue policies, support channels) | Venue pages show policies but no safety information (Figure 3.9); injury liability fully disclaimed; no hazard reporting |
| **5. Terms changes and exclusion** | 1.06, 1.07 | **Diverges**; partially meets (maintenance, 18+ rule) | No version history or change notice; uncompensated termination; one-hour email versus registered post; cashless only |

## 4. Application of Selected Ethical Theories

### 4.1 Why the SE Code Alone Is Insufficient

While the ACM/IEEE-CS SE Code identifies clear implementation flaws—such as bundled sign-up consent and undisclosed client telemetry (Clause 3.12)—it cannot resolve Courtsite's central structural dilemma: **balancing venue revenue protection and low-cost intermediation against asymmetric financial risk, unannounced contract changes, and the safety responsibility gap** (Courtsite Web Solutions Sdn. Bhd., 2024b, Clauses 1, 5, 6, 11–13, 21). The Code reaches its limits for three reasons:

1. **Clauses in Tension:** Principle 1 (Clauses 1.02–1.04) requires engineers to safeguard user welfare, disclose safety dangers, and moderate stakeholder interests with the public good (ACM, 1999). Yet Principle 2 (**Clause 2.09**) directs engineers not to promote interests adverse to their employer or client unless a higher ethical concern is clearly compromised (ACM, 1999). Because Partner Centres are paying clients whose margins rely on preventing no-shows—and Courtsite cannot physically inspect every hall daily—the Code provides no formula for weighing small-venue viability against user losses or facility-safety exposure.
2. **Governance Outside Engineering Control:** Blanket injury waivers (Clause 13), refund exclusions (Clause 5), and uncompensated termination clauses (Clause 21) are drafted by management and lawyers rather than developers. Although Clause 2.07 instructs engineers to report significant concerns (ACM, 1999), the Code cannot determine when legally valid risk-shifting terms become morally unacceptable.
3. **Empirical Limits of Codes:** McNamara et al. (2018) found that referencing the ACM Code produced no statistically significant change in developers' ethical decisions under organisational pressure. Resolving this dilemma therefore requires applying two normative frameworks—**Kantian Deontology** and **Rule Utilitarianism**—directly to our Courtsite evidence.

### 4.2 Kantian Deontological Analysis

Kant's **Formula of Humanity** requires treating rational persons always as ends in themselves and never merely as means, while the **Formula of Universal Law** tests whether an action's underlying maxim can consistently be universalised (Kant, 1785/1998). Applied to our empirical findings, Deontology rejects three core Courtsite practices:

* **Undermining Informed Autonomy:** Valid contractual duties presuppose transparent, mutual consent. Although checkout displays the no-refund rule plainly before payment (Figure 3.7), Courtsite undermines genuine autonomy by pairing an undefined "technical glitch" remedy (Clause 5) with a broad internet-delay exclusion (Clause 12), binding users to silent amendments "whether or not reviewed by you" (Clause 1), and denying booking access unless users accept marketing (Figures 3.2–3.3; Courtsite Web Solutions Sdn. Bhd., 2024a, Clauses 3, 5; 2024b, Clauses 1, 5, 12). Using dark patterns or retroactive policy changes treats players as revenue instruments rather than autonomous agents (Gray et al., 2018; Radin, 2013).
* **Unconsented Third-Party Waivers and Safety Disclaimers:** Disclaiming all facility warranties (Clause 11) and excluding injury liability for non-signing teammates and minors (Clause 13) while offering no safety disclosure or hazard-reporting channel (Figure 3.9) fails universalisation. If every booking intermediary collected payment while waiving third parties' safety recourse and providing no way to flag hazards, trust in mediated recreational spaces would break down (Nissenbaum, 1996).
* **Instrumentalising Front-Desk Staff:** Directing all post-booking disputes to venues (Clause 6) forces receptionists—who cannot view or reverse Courtsite's payment gateway—to absorb customer conflict purely to shield Courtsite's support costs.

Deontology therefore sets firm moral boundaries: silent terms edits, uncompensated termination (Clause 21), illusory refund remedies, and third-party injury waivers are **categorically impermissible**, regardless of commercial savings.

### 4.3 Utilitarian Analysis (Act vs. Rule Utilitarianism)

Utilitarianism assesses practices by their net well-being across *all* affected stakeholders (Mill, 1861/2001). Applying it to Courtsite exposes a sharp split between short-term **Act Utilitarianism** and long-term **Rule Utilitarianism**:

* **Short-Term Utility Gains:** Upfront digital payment and firm cancellation limits (Clause 5; Figure 3.7) curb last-minute no-shows, helping independent Malaysian venues maintain predictable revenue and affordable court access while keeping Courtsite's operating overhead low without physical venue inspections. Narrowly viewed, shifting cancellation risk onto individual users can appear efficient.
* **Long-Term Aggregate Disutility:** Evaluated as standing system rules, however, Courtsite's current design produces avoidable net harm:
  1. *Financial Loss and Support Friction:* Leaving the Clause 5/12 gap unresolved with no post-booking dispute tool (Figure 3.8) causes acute financial loss when payments fail and generates recurring conflict for venue staff (Clause 6).
  2. *Preventable Physical Harm:* Without hazard reporting or safety disclosures on venue pages (Figure 3.9), an unsafe floor or lighting defect encountered by one group stays invisible to incoming players—multiplying preventable injuries whose medical and human costs far exceed the modest engineering cost of adding cooperative safety tools (Helberger et al., 2018).
  3. *Erosion of Ecosystem Trust:* As documented in wider platform-liability research (Filatova-Bilous, 2021), persistent dark patterns and uncompensated termination (Clause 21) undermine long-term trust, pushing players and reputable venues back toward informal booking channels and forfeiting the convenience digital booking created.

Rule Utilitarianism therefore **accepts proportionate, venue-configured cancellation windows** (as seen in Playtomic, 2026a, 2026b) to deter no-shows, yet **condemns** zero-recourse failed payments, silent policy edits, uncompensated termination, and absent hazard reporting because their cumulative harms outweigh narrow cost savings.

### 4.4 Comparative Synthesis of Ethical Conclusions

**Table 4.1: Comparison of Kantian Deontology and Rule Utilitarianism**

| Core Courtsite Dilemma | Kantian Deontology Verdict | Rule Utilitarianism Verdict | Comparative Insight |
| :--- | :--- | :--- | :--- |
| **Silent Terms Changes (Cl. 1) & Uncompensated Termination (Cl. 21)** | **Strictly Impermissible:** Violates rational autonomy, contractual reciprocity, and universalisation. | **Impermissible:** Erodes platform trust and creates user insecurity for minimal administrative savings. | **Convergence:** Both theories require advance notice, version histories, and refunds on non-fraud termination. |
| **Safety Responsibility Gap (Cl. 11, 13 & No Hazard Reporting; Fig. 3.9)** | **Impermissible:** Waives injury recourse for non-signing teammates and minors without consent or disclosure. | **Impermissible:** Leaving hazards unreported causes preventable injuries whose harm outweighs lightweight reporting costs. | **Convergence:** Without owning venues, Courtsite should adopt cooperative safety reporting and remove third-party waivers. |
| **Non-Refundable Checkout & Ambiguous "Glitch" Rule (Cl. 5, 6, 12; Fig. 3.7)** | **Impermissible as Formulated:** Even with upfront checkout notice (Fig. 3.7), the Cl. 5/12 trap and absent dispute UI deny a promised remedy and instrumentalise venue staff. | **Conditionally Permissible (If Tiered):** Venue-set non-refundable windows protect local halls from no-shows, provided failed payments auto-refund and early cancellation tiers exist (Playtomic, 2026a, 2026b). | **Productive Divergence:** Deontology forbids misleading exceptions and unrefunded payment failures; Rule Utilitarianism guides proportionate cancellation windows inside those limits. |

## 5. Critical Reflection

### 5.1 What the SE Code Showed Us, and Where It Stopped

The SE Code was most useful on implementation choices. Undisclosed telemetry requests on first load, a sign-up form with no separate marketing opt-out, and a dashboard with no way to dispute a failed payment are all things engineers build and could build differently (ACM, 1999, Clauses 1.06, 3.12). It was least useful on the decisions that cause the most harm: the non-refundable rule, the injury waiver and the right to change the terms without notice. These are written by management and lawyers, and for them the Code mainly tells engineers to identify and report the concern (ACM, 1999, Clause 2.07). This changed how we see professional responsibility. We started by treating Courtsite's problems as engineering failures. We now see most of them as business decisions, where the engineer's duty is to raise the concern, propose a workable alternative and put it on record.

### 5.2 Where the Theories Conflicted

The two theories agreed on silent terms changes and the safety gap, but split on refunds. Rule utilitarianism accepted a non-refundable period because it protects venues from no-shows. Deontology rejected the current wording, because the "technical glitch" exception in Clause 5 promises a remedy that Clause 12 largely removes (Courtsite Web Solutions Sdn. Bhd., 2024b). We first read this as a choice between the theories. Working through it, we found they answer different questions. Deontology sets what Courtsite must never do: mislead users about their remedies, or keep payment for a booking that failed. Utilitarianism then sets the rules inside those limits, such as how long a cancellation window should be. Our recommendations in Section 6 follow this order.

### 5.3 How Our View Changed Since Part 1

Two findings made us more cautious than we were in Part 1. First, some wording we read as deceptive is legally required. Malaysia's Personal Data Protection Act 2010 (s. 7) obliges a privacy notice to state whether supplying data is voluntary or obligatory, and the consequence of not supplying it. Courtsite's "optional" clause follows that template. Bundling marketing with booking is still unfair, but we learned that legal compliance and honest communication are separate tests. Second, Nissenbaum's (1996) "many hands" problem describes the safety gap better than our Part 1 framing did: Courtsite, venue owners and users each control part of the risk. Following Helberger et al. (2018), the realistic goal is not to make Courtsite liable for every venue floor, but to give each party the information and tools to carry its share.

### 5.4 Limits of Our Analysis

Our evidence comes from outside the system: published policies, our own walkthrough, and Playtomic's published help pages. We cannot see how often payments fail or how complaints are handled internally, and Courtsite did not reply to our enquiry (Appendix A). Our conclusions are therefore about Courtsite's design and wording, not about the intentions of the people who built it.

## 6. Recommendations for Improving Ethical Standing

Following Section 5.2, each recommendation treats deontological duties as fixed limits and uses rule-utilitarian reasoning to set the details inside them. Table 6.1 links each one to the issue it addresses, the SE Code clauses it restores and the theory that justifies it.

**Table 6.1: Recommendations linked to issues, SE Code clauses and ethical theories**

| # | Recommendation | Issue | SE Code | Ethical grounding |
| :--- | :--- | :--- | :--- | :--- |
| R1 | Separate consent at sign-up: an unticked, optional marketing checkbox, and clear disclosure of third-party telemetry tools (such as Sentry and Cloudflare RUM) with opt-in controls before any non-essential analytics load | 1 | 1.06, 3.12 | Deontology: consent must be a real choice, not a condition of booking |
| R2 | Define "technical glitch" in Clause 5 and reconcile it with Clause 12; automatically refund any payment taken without a confirmed booking | 3 | 1.03, 1.06 | Deontology: a promised remedy must be one users can actually use |
| R3 | Cancellation tiers set by each venue (e.g. full refund more than 24 hours ahead, credit at 6–24 hours, final under 6 hours), shown on the payment screen before paying, plus an in-app dispute button | 3 | 1.02, 1.03 | Rule utilitarianism: keeps no-show protection for venues while removing the zero-recourse harm to users |
| R4 | A hazard-report button on each booking, with unresolved reports shown on the venue page and sent to the venue | 4 | 1.04 | Both theories agree; applies cooperative responsibility (Helberger et al., 2018) to the platform, venues and users |
| R5 | Remove the injury waiver for people the user books for; let organisers add teammates by headcount or by an invite link that carries its own privacy notice | 2, 4 | 1.03, 3.12, 3.13 | Deontology: non-users cannot consent to terms they never see |
| R6 | Versioned terms with a public changelog; 30 days' email and in-app notice before material changes; re-acceptance for changes that reduce user rights; refunds for prepaid bookings when an account is closed for reasons other than fraud; user notices accepted by email | 5 | 1.06 | Deontology: users must consent to the terms that actually bind them. Rule utilitarianism: protects long-term trust in the platform |
| R7 | Review and update Courtsite's Privacy Policy to reflect the Personal Data Protection (Amendment) Act 2024 and applicable regulatory guidance. Provide clearer information on overseas data transfers, recipient categories and retention practices, and assess whether Courtsite meets the requirements for appointing a Data Protection Officer | 2 | 3.12, 3.13 | Deontology: transparency is a precondition of informed consent |
| R8 | Allow participating Partner Centres to record reservations made through alternative channels, including walk-in and telephone bookings, within the same scheduling system. Where venues choose to accept cash payments, these bookings could also be recorded to prevent scheduling conflicts and support users who cannot access online payment methods | 5 | 1.07 | Rule utilitarianism: keeps access for the users the online flow excludes |

### 6.1 Priorities and Trade-offs

R1 and the policy-disclosure components of R6 are likely to be less complex than changes involving payment processing or venue coordination. However, implementation costs cannot be determined without access to Courtsite's technical architecture. R2, particularly automated reconciliation of failed payment transactions, may require substantial integration with existing payment systems. Recommendations should therefore be prioritised according to ethical urgency, technical feasibility and stakeholder impact rather than assumed development cost alone. They also address the deontological failures, which our analysis found Courtsite cannot justify by cost savings. R3, R4 and R5 need more engineering and agreement from Partner Centres, who may resist anything that looks like weaker no-show protection. This is why R3 leaves cancellation windows to each venue rather than imposing one rule. R7 is a step Courtsite will need to take under the 2024 amendments in any case (Personal Data Protection (Amendment) Act 2024). R8 is the hardest to justify commercially, since Courtsite may not earn fees on walk-in bookings, but it is the only recommendation that reaches the digitally excluded residents identified in Section 2.5.

None of these recommendations requires Courtsite to own or inspect venues, or to give up upfront payment. They ask it to match its responsibility to the control it already has over consent, payments and venue listings. That mismatch is the common thread in all five issues identified in Section 3.

### 6.2 Implementation Priorities and Evaluation Measures

**Table 6.2: Implementation priorities and proposed evaluation measures**

| Recommendation | Priority | Proposed Evaluation Measure |
| :--- | :--- | :--- |
| R1: Separate consent | High | Users can register without accepting optional marketing; active telemetry providers are named and non-essential analytics require prior consent. |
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

Bakos, Y., Marotta-Wurgler, F., & Trossen, D. R. (2014). Does anyone read the fine print? Consumer attention to standard-form contracts. *The Journal of Legal Studies*, *43*(1), 1–35. https://doi.org/10.1086/674424

Courtsite Web Solutions Sdn. Bhd. (2024a, August). *Privacy policy: Personal data protection notification and consent for users*. Courtsite. https://www.courtsite.my/terms/privacy

Courtsite Web Solutions Sdn. Bhd. (2024b, August). *Terms of use*. Courtsite. https://www.courtsite.my/terms/service

Filatova-Bilous, N. (2021). Once again platform liability: On the edge of the 'Uber' and 'Airbnb' cases. *Internet Policy Review*, *10*(2), 1–26. https://doi.org/10.14763/2021.2.1559

Gray, C. M., Kou, Y., Battles, B., Hoggatt, J., & Toombs, A. L. (2018). The dark (patterns) side of UX design. In *Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems* (Paper 534, pp. 1–14). ACM. https://doi.org/10.1145/3173574.3174108

Guo, R., & Chen, F. (2026). Privacy policy compliance of mobile sports and health apps in China: Scale development, data analysis, and prospects for regulatory reform. *JMIR mHealth and uHealth*, *14*, e73651. https://doi.org/10.2196/73651

Helberger, N., Pierson, J., & Poell, T. (2018). Governing online platforms: From contested to cooperative responsibility. *The Information Society*, *34*(1), 1–14. https://doi.org/10.1080/01972243.2017.1391913

Kant, I. (1998). *Groundwork of the metaphysics of morals* (M. Gregor, Trans.). Cambridge University Press. (Original work published 1785)

Luguri, J., & Strahilevitz, L. J. (2021). Shining a light on dark patterns. *Journal of Legal Analysis*, *13*(1), 43–109. https://doi.org/10.1093/jla/laaa006

Mathur, A., Acar, G., Friedman, M. J., Lucherini, E., Mayer, J., Chetty, M., & Narayanan, A. (2019). Dark patterns at scale: Findings from a crawl of 11K shopping websites. *Proceedings of the ACM on Human-Computer Interaction*, *3*(CSCW), Article 81, 1–32. https://doi.org/10.1145/3359183

McNamara, A., Smith, J., & Murphy-Hill, E. (2018). Does ACM's code of ethics change ethical decision making in software development? In *Proceedings of the 2018 26th ACM Joint Meeting on European Software Engineering Conference and Symposium on the Foundations of Software Engineering* (pp. 729–733). ACM. https://doi.org/10.1145/3236024.3264833

Mill, J. S. (2001). *Utilitarianism* (G. Sher, Ed.; 2nd ed.). Hackett Publishing Company. (Original work published 1861)

Nissenbaum, H. (1996). Accountability in a computerized society. *Science and Engineering Ethics*, *2*(1), 25–42.

Nouwens, M., Liccardi, I., Veale, M., Karger, D., & Kagal, L. (2020). Dark patterns after the GDPR: Scraping consent pop-ups and demonstrating their influence. In *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems* (pp. 1–13). ACM. https://doi.org/10.1145/3313831.3376321

Obar, J. A., & Oeldorf-Hirsch, A. (2020). The biggest lie on the internet: Ignoring the privacy policies and terms of service policies of social networking services. *Information, Communication & Society*, *23*(1), 128–147.

Personal Data Protection Act 2010 (Malaysia), Act 709.

Personal Data Protection (Amendment) Act 2024 (Malaysia), Act A1727.

Playtomic. (2026a). *How to cancel a reservation*. Playtomic Help. https://playerhelp.playtomic.com/hc/en-gb/articles/19832121593873-How-to-cancel-a-reservation

Playtomic. (2026b). *Refunds and when you will receive your money*. Playtomic Help. https://playerhelp.playtomic.com/hc/en-gb/articles/19832175736593-Refunds-and-when-you-will-receive-your-money

Radin, M. J. (2013). *Boilerplate: The fine print, vanishing rights, and the rule of law*. Princeton University Press.

Solove, D. J. (2013). Privacy self-management and the consent dilemma. *Harvard Law Review*, *126*(7), 1880–1903.

## Appendices

### Appendix A – Correspondence with Courtsite Legal Team (20 October 2026)

This enquiry was first reported in our Part 1 proposal.

![Figure A.1 – Enquiry email sent to Courtsite's legal team on 20 October 2026](figures/B1_legal_enquiry.png)

**Figure A.1.** Enquiry email sent to Courtsite's legal team on 20 October 2026.

The enquiry asked six questions:

1. **Sign-up data:** Which details listed in the Privacy Policy are required to create an account, and which are optional.
2. **Retention:** How long account and booking records are kept, and what happens to them after a deletion request.
3. **Sharing and storage:** Which categories of third parties receive user data, and in which countries data is stored.
4. **Requests:** How long access, correction, or deletion requests normally take, and whether a Data Protection Officer or portability process exists.
5. **CCTV at automated centres:** Who operates it, how long footage is kept, and which notice covers it.
6. **Refunds:** What counts as a "technical glitch" under Clause 5 of the Terms of Use, and how a user can report one.

A reply was requested by 28 October 2026. No response had been received as of 9 December 2026.
